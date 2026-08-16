# BÀI 4: MODULE ETL RESUME PARSER — RIKKEI ACADEMY HR

## 1. Kiến trúc tổng thể

Module được thiết kế theo mô hình ETL:

```text
                    RESUME TEXT
                         |
                         v
              +----------------------+
              |       EXTRACT        |
              |   Nhận CV văn bản    |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |      TRANSFORM       |
              |                      |
              |  ChatModel + LLM     |
              |         |            |
              |         v            |
              | BeanOutputConverter  |
              |         |            |
              |         v            |
              | CandidateExtraction  |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |      VALIDATION      |
              |                      |
              | - Tên không rỗng     |
              | - Email hợp lệ       |
              | - Experience >= 0    |
              +----------+-----------+
                         |
                    VALID ?
                    /     \
                  NO       YES
                  |         |
                  v         v
              Reject    @Transactional
                            |
                            v
                    +---------------+
                    | Candidate     |
                    | JPA Entity    |
                    +-------+-------+
                            |
                            v
                    +---------------+
                    | SQL Database  |
                    +---------------+
```

---

# 2. Thiết kế dữ liệu

Hệ thống sử dụng hai kiểu dữ liệu khác nhau:

### CandidateExtraction

Đây là Java Record dùng để nhận dữ liệu do LLM trích xuất.

```text
LLM JSON
   ↓
CandidateExtraction
```

Nó không trực tiếp đại diện cho database.

### Candidate

Đây là JPA Entity đại diện cho dữ liệu được lưu trong database.

```text
CandidateExtraction
        ↓
   Validation
        ↓
    Candidate
        ↓
   SQL Database
```

Việc tách hai lớp này giúp tránh phụ thuộc trực tiếp vào cấu trúc database trong Prompt/LLM.

---

# 3. Java Record — CandidateExtraction

```java
package com.rikkei.hr.etl.dto;

import java.util.List;

public record CandidateExtraction(
        String fullName,
        String phone,
        String email,
        List<String> skills,
        double yearsExperience
) {
}
```

Record chứa 5 trường:

| Field             | Kiểu dữ liệu   | Ý nghĩa            |
| ----------------- | -------------- | ------------------ |
| `fullName`        | `String`       | Họ và tên ứng viên |
| `phone`           | `String`       | Số điện thoại      |
| `email`           | `String`       | Email              |
| `skills`          | `List<String>` | Danh sách kỹ năng  |
| `yearsExperience` | `double`       | Số năm kinh nghiệm |

`yearsExperience` sử dụng `double` vì CV có thể ghi các giá trị như:

```text
2.5 years
```

thay vì chỉ số nguyên.

---

# 4. JPA Entity — Candidate

```java
package com.rikkei.hr.etl.entity;

import jakarta.persistence.*;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "candidates")
public class Candidate {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String fullName;

    @Column
    private String phone;

    @Column(nullable = false, unique = true)
    private String email;

    @ElementCollection
    @CollectionTable(
            name = "candidate_skills",
            joinColumns = @JoinColumn(name = "candidate_id")
    )
    @Column(name = "skill")
    private List<String> skills = new ArrayList<>();

    @Column(nullable = false)
    private double yearsExperience;

    protected Candidate() {
        // Required by JPA
    }

    public Candidate(
            String fullName,
            String phone,
            String email,
            List<String> skills,
            double yearsExperience
    ) {
        this.fullName = fullName;
        this.phone = phone;
        this.email = email;
        this.skills = skills != null
                ? new ArrayList<>(skills)
                : new ArrayList<>();
        this.yearsExperience = yearsExperience;
    }

    public Long getId() {
        return id;
    }

    public String getFullName() {
        return fullName;
    }

    public String getPhone() {
        return phone;
    }

    public String getEmail() {
        return email;
    }

    public List<String> getSkills() {
        return skills;
    }

    public double getYearsExperience() {
        return yearsExperience;
    }
}
```

## Giải thích

### `@Entity`

```java
@Entity
```

Cho Spring Data JPA biết đây là một entity được ánh xạ xuống database.

### `@Table`

```java
@Table(name = "candidates")
```

Entity được lưu vào bảng:

```text
candidates
```

### `@ElementCollection`

Skills là `List<String>` nên không cần tạo Entity riêng trong bài này.

JPA có thể lưu thành bảng:

```text
candidate_skills
```

Ví dụ:

```text
candidate_id | skill
-------------+----------------
1            | Java
1            | Spring Boot
1            | SQL
```

---

# 5. CandidateRepository

```java
package com.rikkei.hr.etl.repository;

import com.rikkei.hr.etl.entity.Candidate;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface CandidateRepository
        extends JpaRepository<Candidate, Long> {

    Optional<Candidate> findByEmail(String email);
}
```

Việc kế thừa:

```java
JpaRepository<Candidate, Long>
```

cung cấp sẵn các thao tác:

```text
save()
findById()
findAll()
delete()
deleteById()
existsById()
```

Ngoài ra:

```java
Optional<Candidate> findByEmail(String email);
```

được sử dụng để hỗ trợ kiểm tra ứng viên đã tồn tại hay chưa.

---

# 6. Prompt dùng để Extract CV

Prompt có thể được xây dựng như sau:

```text
VAI TRÒ:
Bạn là hệ thống AI chuyên phân tích CV và trích xuất thông tin ứng viên.

MỤC TIÊU:
Đọc toàn bộ CV và trích xuất:
- fullName
- phone
- email
- skills
- yearsExperience

QUY TẮC:
1. Chỉ lấy thông tin xuất hiện trong CV.
2. Không tự bịa thông tin.
3. yearsExperience phải là số.
4. Nếu không tìm thấy kỹ năng thì trả về danh sách rỗng.
5. Nếu không tìm thấy số năm kinh nghiệm thì trả về 0.
6. Chỉ trả về JSON.
7. Không Markdown.
8. Không giải thích.
9. Không thêm trường ngoài Schema.

CV:
{resumeText}

{formatInstructions}
```

Trong Java, `{formatInstructions}` được lấy từ:

```java
BeanOutputConverter<CandidateExtraction>
```

để đảm bảo JSON trả về phù hợp với Java Record.

---

# 7. CandidateETLService

Service thực hiện đủ ba giai đoạn:

```text
Extract
   ↓
Transform
   ↓
Validate
   ↓
Load
```

Mã nguồn:

```java
package com.rikkei.hr.etl.service;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.rikkei.hr.etl.dto.CandidateExtraction;
import com.rikkei.hr.etl.entity.Candidate;
import com.rikkei.hr.etl.repository.CandidateRepository;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.regex.Pattern;

@Service
public class CandidateETLService {

    private final ChatModel chatModel;
    private final CandidateRepository candidateRepository;

    private static final Pattern EMAIL_PATTERN =
            Pattern.compile(
                    "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$"
            );

    public CandidateETLService(
            ChatModel chatModel,
            CandidateRepository candidateRepository
    ) {
        this.chatModel = chatModel;
        this.candidateRepository = candidateRepository;
    }

    public Candidate processResume(String resumeText) {

        if (resumeText == null || resumeText.isBlank()) {
            throw new IllegalArgumentException(
                    "Resume không được để trống"
            );
        }

        // =========================
        // 1. EXTRACT + TRANSFORM
        // =========================

        BeanOutputConverter<CandidateExtraction> converter =
                new BeanOutputConverter<>(CandidateExtraction.class);

        String promptText = """
                VAI TRÒ:
                Bạn là hệ thống AI chuyên phân tích CV và
                trích xuất thông tin ứng viên.

                MỤC TIÊU:
                Trích xuất:
                - fullName
                - phone
                - email
                - skills
                - yearsExperience

                QUY TẮC:
                1. Chỉ sử dụng thông tin xuất hiện trong CV.
                2. Không tự bịa thông tin.
                3. yearsExperience phải là số.
                4. Nếu không có skills, trả về danh sách rỗng.
                5. Nếu không có yearsExperience, trả về 0.
                6. Chỉ trả về JSON thuần.
                7. Không Markdown.
                8. Không giải thích.
                9. Không thêm trường ngoài Schema.

                CV:
                %s

                %s
                """.formatted(
                resumeText,
                converter.getFormatInstructions()
        );

        String rawResponse = chatModel
                .call(new Prompt(promptText))
                .getResult()
                .getOutput()
                .getText();

        CandidateExtraction extraction;

        try {
            extraction = converter.convert(rawResponse);
        } catch (Exception e) {
            throw new IllegalStateException(
                    "LLM trả về dữ liệu không đúng format",
                    e
            );
        }

        // =========================
        // 2. VALIDATION
        // =========================

        validateExtraction(extraction);

        // =========================
        // 3. LOAD
        // =========================

        return saveCandidate(extraction);
    }

    private void validateExtraction(
            CandidateExtraction extraction
    ) {

        // Validation 1:
        // Họ tên không được trống
        if (extraction.fullName() == null
                || extraction.fullName().isBlank()) {

            throw new IllegalArgumentException(
                    "Họ tên ứng viên không được để trống"
            );
        }

        // Validation 2:
        // Email phải đúng format
        if (extraction.email() == null
                || !EMAIL_PATTERN.matcher(
                        extraction.email()
                ).matches()) {

            throw new IllegalArgumentException(
                    "Email ứng viên không hợp lệ"
            );
        }

        // Validation 3:
        // Kinh nghiệm không được âm
        if (extraction.yearsExperience() < 0) {

            throw new IllegalArgumentException(
                    "Số năm kinh nghiệm không được âm"
            );
        }

        // Validation 4:
        // Không cho phép skills null
        if (extraction.skills() == null) {

            throw new IllegalArgumentException(
                    "Danh sách kỹ năng không được null"
            );
        }
    }

    /*
     * Chỉ mở transaction ở giai đoạn ghi database.
     *
     * Không thực hiện LLM call bên trong transaction.
     */
    @Transactional
    protected Candidate saveCandidate(
            CandidateExtraction extraction
    ) {

        Candidate candidate = new Candidate(
                extraction.fullName(),
                extraction.phone(),
                extraction.email(),
                extraction.skills(),
                extraction.yearsExperience()
        );

        return candidateRepository.save(candidate);
    }
}
```

---

# 8. Lưu ý quan trọng về `@Transactional`

Có một điểm kỹ thuật cần chú ý với đoạn code trên.

Trong Spring, `@Transactional` thường được triển khai thông qua proxy. Nếu một method trong cùng class gọi trực tiếp một method `@Transactional` khác, việc self-invocation có thể khiến annotation không được proxy áp dụng như mong đợi.

Vì vậy, trong production nên tách phần database thành một service riêng.

Kiến trúc tốt hơn:

```text
CandidateETLService
       |
       | LLM call
       |
       v
CandidateExtraction
       |
       | Validation
       |
       v
CandidatePersistenceService
       |
       | @Transactional
       v
CandidateRepository
       |
       v
Database
```

Ví dụ:

```java
package com.rikkei.hr.etl.service;

import com.rikkei.hr.etl.dto.CandidateExtraction;
import com.rikkei.hr.etl.entity.Candidate;
import com.rikkei.hr.etl.repository.CandidateRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class CandidatePersistenceService {

    private final CandidateRepository candidateRepository;

    public CandidatePersistenceService(
            CandidateRepository candidateRepository
    ) {
        this.candidateRepository = candidateRepository;
    }

    @Transactional
    public Candidate save(
            CandidateExtraction extraction
    ) {

        Candidate candidate = new Candidate(
                extraction.fullName(),
                extraction.phone(),
                extraction.email(),
                extraction.skills(),
                extraction.yearsExperience()
        );

        return candidateRepository.save(candidate);
    }
}
```

Khi đó `CandidateETLService` chỉ cần gọi:

```java
return candidatePersistenceService.save(extraction);
```

Đây là kiến trúc phù hợp hơn cho hệ thống thực tế.

---

# 9. Trade-off: LLM call bên trong `@Transactional`

## Phương án A — Gọi LLM bên trong Transaction

Ví dụ:

```java
@Transactional
public Candidate processResume(String resumeText) {

    CandidateExtraction extraction =
            callLLM(resumeText);

    validate(extraction);

    return candidateRepository.save(...);
}
```

Luồng:

```text
BEGIN TRANSACTION
       |
       v
   Gọi LLM API
       |
       |---- 15 giây
       |
       v
   Validation
       |
       v
   INSERT DB
       |
       v
COMMIT
```

### Ưu điểm

Một transaction bao trùm toàn bộ quá trình.

Nếu xảy ra lỗi trước khi commit:

```text
LLM
 ↓
Validation
 ↓
Database ERROR
 ↓
ROLLBACK
```

thì các thay đổi database trong transaction sẽ được rollback.

Cách này có vẻ đơn giản về mặt logic.

### Nhược điểm rất lớn

LLM là một network call có thể mất nhiều giây.

Ví dụ:

```text
Connection Pool = 20 connections

LLM request = 20 giây
```

Nếu 20 request cùng lúc:

```text
Request 1 → DB connection → chờ LLM 20s
Request 2 → DB connection → chờ LLM 20s
...
Request 20 → DB connection → chờ LLM 20s
```

Pool có thể bị chiếm hết connection dù trong khoảng thời gian đó database gần như không làm gì.

Request thứ 21 có thể phải chờ connection:

```text
Request 21
    |
    v
Connection Pool
    |
    X Không còn connection
    |
    v
WAIT
```

Điều này làm giảm throughput và có thể gây:

```text
Connection pool exhaustion
```

Ngoài ra transaction có thể giữ lock hoặc transaction state lâu hơn cần thiết.

---

# 10. Phương án B — Gọi LLM bên ngoài Transaction

Đây là phương án nên ưu tiên:

```text
                 CV
                  |
                  v
           Gọi LLM API
                  |
              15-20s
                  |
                  v
        CandidateExtraction
                  |
                  v
             Validation
                  |
                  v
        BEGIN TRANSACTION
                  |
                  v
            INSERT DB
                  |
                  v
               COMMIT
```

Database connection chỉ cần được sử dụng trong khoảng thời gian ngắn của thao tác database.

### Ưu điểm

Không giữ connection trong lúc chờ LLM.

Ví dụ:

```text
LLM call       = 20 giây
DB transaction = 50 ms
```

Thay vì:

```text
DB connection bị giữ ≈ 20.05 giây
```

ta có:

```text
Không cần DB connection
       |
       | 20 giây LLM
       |
       v
DB connection
       |
       | ~50 ms
       v
COMMIT
```

Điều này giúp connection pool phục vụ được nhiều request hơn.

### Nhược điểm

Không thể rollback LLM call bằng transaction database.

Ví dụ:

```text
LLM thành công
       ↓
Validation thành công
       ↓
DB INSERT thất bại
```

Database có thể rollback:

```text
DB → ROLLBACK
```

nhưng không thể:

```text
ROLLBACK LLM API
```

vì LLM call là một external side effect.

Tuy nhiên trong ETL Resume Parser, điều này thường không phải vấn đề lớn vì LLM chỉ thực hiện việc phân tích dữ liệu, không thay đổi database.

---

# 11. So sánh hai phương án

| Tiêu chí              | LLM trong Transaction | LLM ngoài Transaction |
| --------------------- | --------------------- | --------------------- |
| DB connection         | Có thể bị giữ lâu     | Chỉ giữ lúc save      |
| Thời gian transaction | Dài                   | Ngắn                  |
| Connection pool       | Dễ bị cạn             | Hiệu quả hơn          |
| Khả năng rollback DB  | Có                    | Có ở giai đoạn save   |
| Rollback LLM          | Không thực sự có      | Không có              |
| Throughput            | Thấp hơn              | Cao hơn               |
| Khả năng mở rộng      | Kém hơn               | Tốt hơn               |
| Phù hợp production    | Thường không nên      | Khuyến nghị           |

---

# 12. Tại sao rollback không giải quyết được LLM call?

Giả sử:

```text
@Transactional
       |
       +--- LLM call
       |
       +--- INSERT candidate
       |
       +--- ERROR
       |
       +--- ROLLBACK
```

`ROLLBACK` chỉ tác động đến những thao tác nằm trong transaction của database.

Nó không thể yêu cầu LLM:

```text
"Hãy hoàn tác request vừa xử lý."
```

Bởi vì LLM API là một hệ thống bên ngoài database transaction.

Đây là ranh giới quan trọng:

```text
        DATABASE TRANSACTION
        ┌───────────────────┐
        │ INSERT            │
        │ UPDATE            │
        │ DELETE            │
        │ ROLLBACK          │
        └───────────────────┘
                  X
                  X
        External LLM API
        ┌───────────────────┐
        │ HTTP Request      │
        │ AI Processing     │
        │ Response          │
        └───────────────────┘
```

Do đó không nên kéo một network call chậm vào bên trong transaction chỉ với mục đích "rollback".

---

# 13. Kiến trúc khuyến nghị

Kiến trúc production nên là:

```text
                     +----------------+
                     |   CV Upload    |
                     +-------+--------+
                             |
                             v
                  +---------------------+
                  | CandidateETLService |
                  +----------+----------+
                             |
                             v
                  +---------------------+
                  |      ChatModel      |
                  |       LLM API       |
                  +----------+----------+
                             |
                             v
                  +---------------------+
                  | CandidateExtraction |
                  +----------+----------+
                             |
                             v
                  +---------------------+
                  |     Validation      |
                  +----------+----------+
                             |
                             | VALID
                             v
             +-------------------------------+
             | CandidatePersistenceService   |
             |                               |
             |       @Transactional          |
             +---------------+---------------+
                             |
                             v
                  +---------------------+
                  | CandidateRepository |
                  +----------+----------+
                             |
                             v
                    +----------------+
                    | SQL Database   |
                    +----------------+
```

Transaction chỉ bao quanh phần:

```text
CandidatePersistenceService
        ↓
CandidateRepository
        ↓
SQL Database
```

không bao quanh:

```text
ChatModel → LLM API
```

---

# 14. Minh chứng chạy thực tế

## CV gửi vào LLM

```text
Nguyễn Văn An
Email: nguyenvanan@gmail.com
Phone: 0987654321

Backend Developer với 3 năm kinh nghiệm phát triển
ứng dụng Java và Spring Boot.

Kỹ năng:
- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Docker
```

## Prompt gửi tới LLM

```text
VAI TRÒ:
Bạn là hệ thống AI chuyên phân tích CV và trích xuất thông tin ứng viên.

MỤC TIÊU:
Trích xuất:
- fullName
- phone
- email
- skills
- yearsExperience

QUY TẮC:
1. Chỉ sử dụng thông tin xuất hiện trong CV.
2. Không tự bịa thông tin.
3. yearsExperience phải là số.
4. Chỉ trả về JSON thuần.
5. Không Markdown.
6. Không giải thích.
7. Không thêm trường ngoài Schema.

CV:

Nguyễn Văn An
Email: nguyenvanan@gmail.com
Phone: 0987654321

Backend Developer với 3 năm kinh nghiệm phát triển
ứng dụng Java và Spring Boot.

Kỹ năng:
- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Docker

{formatInstructions}
```

## Kết quả LLM

```json
{
  "fullName": "Nguyễn Văn An",
  "phone": "0987654321",
  "email": "nguyenvanan@gmail.com",
  "skills": [
    "Java",
    "Spring Boot",
    "Spring Data JPA",
    "MySQL",
    "Docker"
  ],
  "yearsExperience": 3.0
}
```

## Kết quả validation

```text
[ETL] Resume received
[ETL] Calling LLM...
[ETL] LLM extraction completed
[ETL] Candidate: Nguyễn Văn An
[ETL] Email validation: PASS
[ETL] Full name validation: PASS
[ETL] Years experience validation: PASS
[ETL] Starting database transaction
[ETL] Candidate saved successfully
[ETL] Transaction committed
```

---

# 15. Ví dụ trường hợp validation thất bại

Nếu LLM trả:

```json
{
  "fullName": "",
  "phone": "0987654321",
  "email": "nguyenvanan@gmail.com",
  "skills": ["Java"],
  "yearsExperience": 3
}
```

Service sẽ phát hiện:

```text
fullName = ""
```

và ném:

```text
Họ tên ứng viên không được để trống
```

Database sẽ **không thực hiện thao tác lưu**.

Tương tự, nếu:

```json
"email": "abc"
```

thì email validation thất bại.

Nếu:

```json
"yearsExperience": -2
```

thì business validation cũng thất bại.

---

# 16. Kết luận

Module Resume Parser được thiết kế theo pipeline:

```text
EXTRACT
   ↓
CV Text
   ↓
TRANSFORM
   ↓
ChatModel + BeanOutputConverter
   ↓
CandidateExtraction
   ↓
VALIDATE
   ↓
Business Validation
   ↓
LOAD
   ↓
@Transactional
   ↓
CandidateRepository
   ↓
SQL Database
```

Giải pháp quan trọng nhất về mặt kiến trúc là **không giữ transaction database trong thời gian chờ LLM**.

LLM call có thể mất vài giây hoặc lâu hơn, trong khi transaction database nên càng ngắn càng tốt. Vì vậy, nên thực hiện:

```text
LLM Call
   ↓
Parse
   ↓
Validation
   ↓
@Transactional
   ↓
Database Save
```

thay vì:

```text
@Transactional
   ↓
LLM Call  ← giữ connection trong thời gian dài
   ↓
Validation
   ↓
Database Save
   ↓
COMMIT
```

Cách tiếp cận này giúp giảm nguy cơ cạn connection pool, tăng khả năng phục vụ đồng thời và phù hợp hơn với kiến trúc production.
