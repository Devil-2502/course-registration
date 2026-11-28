# Thiết kế cơ sở dữ liệu - Topic 6

- Người phụ trách: Tăng Hoàng Phúc (M3 - Database, Auth & Security)
- Người review: Lê Trung Bảo (M2)
- Trạng thái: bản cuối (28/11/2026), khớp các migration `001_init.sql`, `002_sessions.sql`, `003_swap_requests.sql`
- Hệ quản trị: PostgreSQL 16

Bản ERD xuất ra PDF để nộp lưu cùng thư mục này (`erd.pdf`). Sơ đồ dưới đây là bản nguồn, GitHub hiển thị trực tiếp.

## 1. Sơ đồ ERD

```mermaid
erDiagram
    USERS ||--o| STUDENTS : "co ho so"
    STUDENTS ||--o{ ENROLMENTS : "dang ky"
    STUDENTS ||--o{ WAITLIST_ENTRIES : "cho"
    STUDENTS ||--o{ COMPLETED_COURSES : "da hoc"
    COURSES ||--o{ SECTIONS : "mo lop"
    COURSES ||--o{ PREREQUISITES : "can"
    COURSES ||--o{ PREREQUISITES : "la tien quyet cua"
    COURSES ||--o{ COMPLETED_COURSES : "ket qua"
    SEMESTERS ||--o{ SECTIONS : "trong"
    SECTIONS ||--|{ SECTION_SLOTS : "hoc vao"
    SECTIONS ||--o{ ENROLMENTS : "co"
    SECTIONS ||--o{ WAITLIST_ENTRIES : "co"
    USERS ||--o{ SESSIONS : "dang nhap"
    STUDENTS ||--o{ SWAP_REQUESTS : "xin doi lop"
    SECTIONS ||--o{ SWAP_REQUESTS : "tu lop"
    SECTIONS ||--o{ SWAP_REQUESTS : "sang lop"
    SWAP_REQUESTS |o--o| SWAP_REQUESTS : "ghep cap"

    USERS {
        bigint id PK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar role
        timestamptz created_at
    }
    STUDENTS {
        bigint id PK
        bigint user_id FK
        varchar student_code UK
        varchar program
    }
    SEMESTERS {
        bigint id PK
        varchar code UK
        varchar name
        timestamptz registration_start
        timestamptz registration_end
        int max_credits
    }
    COURSES {
        bigint id PK
        varchar code UK
        varchar name
        int credits
        text description
    }
    PREREQUISITES {
        bigint course_id PK, FK
        bigint prerequisite_id PK, FK
    }
    SECTIONS {
        bigint id PK
        bigint course_id FK
        bigint semester_id FK
        varchar code
        varchar lecturer_name
        int capacity
        int enrolled_count
    }
    SECTION_SLOTS {
        bigint id PK
        bigint section_id FK
        smallint day_of_week
        smallint start_period
        smallint end_period
        varchar room
    }
    ENROLMENTS {
        bigint id PK
        bigint student_id FK
        bigint section_id FK
        varchar status
        timestamptz created_at
        timestamptz dropped_at
    }
    WAITLIST_ENTRIES {
        bigint id PK
        bigint student_id FK
        bigint section_id FK
        varchar status
        timestamptz created_at
    }
    COMPLETED_COURSES {
        bigint id PK
        bigint student_id FK
        bigint course_id FK
        varchar semester_code
        numeric grade
        boolean passed
    }
    SESSIONS {
        varchar id PK
        bigint user_id FK
        timestamptz created_at
        timestamptz expires_at
    }
    SWAP_REQUESTS {
        bigint id PK
        bigint student_id FK
        bigint from_section_id FK
        bigint to_section_id FK
        varchar status
        varchar outcome
        bigint partner_request_id FK
        timestamptz created_at
        timestamptz resolved_at
    }
```

## 2. Mô tả bảng

| Bảng | Vai trò | Ghi chú |
|---|---|---|
| `users` | Tài khoản đăng nhập | `role` là `STUDENT` hoặc `ADMIN`; mật khẩu lưu dạng băm |
| `students` | Hồ sơ sinh viên | Quan hệ một-một với `users` |
| `semesters` | Học kỳ | Giữ thời gian mở đăng ký và giới hạn tín chỉ |
| `courses` | Môn học | `credits` lớn hơn 0 |
| `prerequisites` | Quan hệ tiên quyết | Khóa chính gồm hai cột; mỗi dòng là một cạnh của đồ thị |
| `sections` | Lớp học phần | `enrolled_count` là số sinh viên đang `ENROLLED` |
| `section_slots` | Buổi học của lớp | Một lớp có thể học nhiều buổi mỗi tuần |
| `enrolments` | Đăng ký | `status` là `ENROLLED` hoặc `DROPPED` |
| `waitlist_entries` | Hàng chờ | `status` là `WAITING`, `PROMOTED`, `SKIPPED`, `CANCELLED`; thứ tự theo `created_at`, rồi `id` |
| `completed_courses` | Kết quả học | Dữ liệu mẫu nạp sẵn, dùng để kiểm tra tiên quyết |
| `sessions` | Phiên đăng nhập (migration 002) | `id` là **bản băm SHA-256** của mã trong cookie `sid`; hết hạn sau 24 giờ |
| `swap_requests` | Yêu cầu đổi lớp (migration 003, US-15) | `status` là `OPEN`, `COMPLETED`, `CANCELLED`; `outcome` là `MOVED` hoặc `SWAPPED` khi hoàn tất; `partner_request_id` trỏ tới yêu cầu được ghép khi đổi chéo |

## 3. Ràng buộc

| Bảng | Ràng buộc | Mục đích |
|---|---|---|
| `prerequisites` | `CHECK (course_id <> prerequisite_id)` | Môn không là tiên quyết của chính nó |
| `sections` | `UNIQUE (course_id, semester_id, code)` | Mã lớp không trùng trong một môn và học kỳ |
| `sections` | `CHECK (capacity > 0)` | Sức chứa hợp lệ |
| `sections` | `CHECK (enrolled_count >= 0 AND enrolled_count <= capacity)` | Lớp chắn cuối chống vượt sĩ số |
| `section_slots` | `CHECK (day_of_week BETWEEN 1 AND 7)` | 1 là thứ Hai, 7 là Chủ nhật |
| `section_slots` | `CHECK (start_period >= 1 AND end_period >= start_period)` | Khoảng tiết hợp lệ |
| `enrolments` | Chỉ mục duy nhất trên `(student_id, section_id)` với điều kiện `status = 'ENROLLED'` | Không đăng ký một lớp hai lần |
| `waitlist_entries` | Chỉ mục duy nhất trên `(student_id, section_id)` với điều kiện `status = 'WAITING'` | Không vào một hàng chờ hai lần |
| `completed_courses` | `CHECK (grade BETWEEN 0 AND 10)` | Điểm hợp lệ |
| `swap_requests` | `CHECK (from_section_id <> to_section_id)` | Không xin đổi sang chính lớp đang học |
| `swap_requests` | `CHECK ((status = 'COMPLETED') = (outcome IS NOT NULL))` | Yêu cầu hoàn tất thì phải ghi cách hoàn tất, và ngược lại |
| `swap_requests` | Chỉ mục duy nhất trên `(student_id, from_section_id)` với điều kiện `status = 'OPEN'` | Mỗi lớp đang học chỉ có tối đa một yêu cầu đổi đang chờ |

Hai chỉ mục duy nhất có điều kiện cho phép sinh viên hủy rồi đăng ký lại cùng một lớp mà vẫn giữ được lịch sử.

Quy tắc "mỗi học kỳ chỉ một lớp cho mỗi môn" không biểu diễn được bằng ràng buộc đơn giản,
vì môn và học kỳ nằm ở bảng `sections`. Quy tắc này do backend kiểm tra bên trong transaction đăng ký.

Đồ thị không có vòng lặp cũng không biểu diễn được bằng ràng buộc. Backend kiểm tra trước khi thêm một dòng vào `prerequisites`.

## 4. Chỉ mục

| Bảng | Cột | Dùng cho |
|---|---|---|
| `courses` | `code`, `name` | Tìm kiếm danh mục |
| `sections` | `(semester_id, course_id)` | Liệt kê lớp của một môn trong học kỳ |
| `section_slots` | `section_id` | Lấy lịch của lớp |
| `enrolments` | `(student_id, status)` | Lấy các lớp sinh viên đang học để kiểm tra trùng lịch và tín chỉ |
| `enrolments` | `(section_id, status)` | Danh sách lớp |
| `waitlist_entries` | `(section_id, status, created_at)` | Lấy người đứng đầu hàng chờ |
| `completed_courses` | `(student_id, course_id)` | Kiểm tra tiên quyết |
| `prerequisites` | `prerequisite_id` | Duyệt đồ thị theo chiều ngược |
| `sessions` | `user_id`, `expires_at` | Xóa phiên của người dùng, dọn phiên hết hạn |
| `swap_requests` | `(from_section_id, to_section_id, status, created_at)` | Tìm yêu cầu ngược chiều đang chờ, ai gửi trước xét trước |

## 5. Xử lý đăng ký đồng thời

Cách làm đề xuất (M2 và M3 cùng chốt):

1. Mở transaction.
2. `SELECT ... FROM sections WHERE id = $1 FOR UPDATE` để khóa dòng của lớp.
3. Nếu `enrolled_count >= capacity` thì rollback và trả `SECTION_FULL`.
4. Thêm dòng vào `enrolments`, tăng `enrolled_count` thêm 1.
5. Commit.

Các yêu cầu đến cùng lúc cho một lớp sẽ xếp hàng ở bước 2, nên đúng một yêu cầu lấy được chỗ cuối.
Ràng buộc `enrolled_count <= capacity` là lớp bảo vệ thứ hai: nếu code có lỗi, cơ sở dữ liệu vẫn từ chối.

Khi một sinh viên gửi hai yêu cầu cùng lúc cho hai lớp khác nhau, khóa theo lớp là chưa đủ để kiểm tra trùng lịch và tín chỉ.
Cần khóa thêm dòng của sinh viên (`SELECT ... FROM students WHERE id = $1 FOR UPDATE`).
Luôn khóa theo một thứ tự cố định để tránh khóa chết. Cách đã cài đặt (`lockSection`, `lockStudent` trong
`backend/src/registration/enrolment.repository.ts`): **lớp trước, sinh viên sau**, dùng chung cho đăng ký, hủy môn,
đôn hàng chờ và đổi lớp. Đổi lớp cần khóa hai lớp thì khóa theo **id tăng dần**.

Lý do và số liệu so sánh với cách không khóa và mức `SERIALIZABLE`: `docs/adr/0003-row-locking-for-update.md`,
`docs/improvements/06-lock-comparison.md`.

## 6. Dữ liệu mẫu cần có

- 2 tài khoản admin, khoảng 120 tài khoản sinh viên (đủ cho bài stress test 100 người).
- 1 học kỳ đang mở đăng ký, 1 học kỳ đã đóng.
- Khoảng 20 môn, có chuỗi tiên quyết dài 3 cấp và một môn có 2 môn tiên quyết.
- Mỗi môn 1 đến 3 lớp, có cặp lớp trùng lịch và cặp lớp liền kề nhau.
- 1 lớp chỉ còn đúng 1 chỗ, 1 lớp đã đầy và có sẵn hàng chờ.
- Kết quả học: sinh viên đã đạt, sinh viên rớt môn tiên quyết, sinh viên chưa học.

## 7. Các quyết định đã chốt

1. Giữ cột `enrolled_count` để đọc số chỗ nhanh; chỉ cập nhật trong transaction đăng ký và hủy môn, có ràng buộc `CHECK (enrolled_count <= capacity)` làm lớp chắn cuối.
2. Phiên đăng nhập lưu trong bảng `sessions` của PostgreSQL (migration 002), cookie `sid` chứa id phiên. Lý do: đăng xuất là xóa dòng, phiên còn hiệu lực sau khi khởi động lại server, không cần thêm thư viện.
3. Migration là các file SQL đánh số trong `backend/db/migrations/`, chạy theo thứ tự tên file.
4. Chưa có bảng lịch sử thao tác; trạng thái `DROPPED`, `PROMOTED`, `SKIPPED` đủ để đối chiếu khi demo.
5. Giới hạn tín chỉ đặt theo học kỳ (cột `semesters.max_credits`, mặc định 24).
6. Đổi lớp (US-15) lưu trong bảng riêng `swap_requests` thay vì thêm trạng thái vào `enrolments`: khi đổi chỉ cập nhật `section_id` của dòng đăng ký, còn lịch sử xin đổi nằm ở `swap_requests`.
