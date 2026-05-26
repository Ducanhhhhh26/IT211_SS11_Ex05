# Báo cáo chiến lược kiểm thử hệ thống Booking Microservices

## Phần 1 - Phân tích logic

### 1) Thách thức kiểm thử của Microservices so với Monolithic

1. **Tăng số lượng điểm tích hợp**
Mỗi service có API riêng, database riêng, version riêng. Lỗi thường phát sinh ở giao tiếp giữa các service (request/response, timeout, retry, schema mismatch), không chỉ trong logic nội bộ từng service.

2. **Dữ liệu phân tán và nhất quán cuối cùng (eventual consistency)**
Không còn một transaction tập trung như monolith. Kiểm thử phải xác nhận trạng thái hệ thống sau chuỗi sự kiện bất đồng bộ, khó hơn nhiều so với assert trực tiếp trên một DB duy nhất.

3. **Độ trễ mạng và lỗi hạ tầng**
Trong monolith, gọi hàm in-process gần như tức thì. Trong microservices, phải xử lý latency, network partition, circuit breaker, message duplication, idempotency.

4. **Triển khai độc lập và drift phiên bản**
Service A và B có thể chạy khác version. Nếu không có contract test và integration test tốt, lỗi tương thích sẽ chỉ lộ ra ở môi trường staging/prod.

5. **Môi trường kiểm thử phức tạp**
Để chạy test “gần production”, cần dựng nhiều thành phần (DB, queue, service phụ thuộc). Chi phí setup và thời gian chạy test cao hơn monolith.

### 2) Vì sao chỉ dựa vào Unit Test là chưa đủ

Unit test chỉ chứng minh logic trong phạm vi một lớp/hàm chạy đúng với dependency đã mock. Trong microservices, phần rủi ro lớn nhất nằm ở:

- API contract thực tế giữa consumer-provider.
- Mapping dữ liệu qua network/serialization.
- Hành vi với DB thực, message broker thực.
- Luồng end-to-end qua nhiều service.

Vì vậy, unit test là cần thiết nhưng **không đủ** để bảo đảm chất lượng toàn hệ thống.

---

## Phần 2 - Chiến lược kiểm thử toàn diện cho Booking Microservices

## 1) Mô hình kiểm thử (Test Pyramid cho microservices)

Đề xuất tỉ lệ cho **mỗi microservice**:

- **Unit tests: 65%**
- **Integration tests: 25%**
- **End-to-End tests: 10%**

Lý do:

- Unit nhiều nhất để phản hồi nhanh, bắt lỗi logic sớm.
- Integration đủ dày để bao phủ API + DB + giao tiếp service.
- E2E giữ ở mức tinh gọn, chỉ bao phủ critical journeys để tránh chậm pipeline.

Ngoài ra, bổ sung một lớp “contract test” giữa unit và integration (thực tế nằm trong nhóm integration) để kiểm soát tương thích API.

## 2) Công cụ và kỹ thuật theo từng tầng

### A. Unit tests

- **JUnit 5**: framework test chính.
- **Mockito**: mock dependency, verify interaction.
- **AssertJ**: assertion rõ ràng, dễ đọc.
- Kỹ thuật: Arrange-Act-Assert, parameterized tests, edge-case tests.

### B. Slice/Integration tests trong từng service

- **Spring Boot Test slices**
  - `@WebMvcTest`: kiểm thử controller + validation + mapping request/response.
  - `@DataJpaTest`: kiểm thử repository/query.
- **Testcontainers**
  - Dùng PostgreSQL/MySQL container thật cho integration DB.
  - Dùng Kafka/RabbitMQ container nếu có messaging.
- **REST Assured** hoặc **MockMvc** cho API integration.

### C. Contract tests giữa services

- **Pact (Consumer-Driven Contract)**
  - Consumer định nghĩa kỳ vọng contract.
  - Provider verify contract trong pipeline riêng.
- Giảm rủi ro “consumer chạy được local nhưng fail khi gọi provider thật”.

### D. End-to-End tests

- **REST Assured** cho E2E API-level (khuyến nghị ưu tiên).
- **Cypress/Selenium** chỉ dùng cho số ít luồng UI quan trọng nếu có frontend.
- Bao phủ các luồng chính:
  - Đăng ký/đăng nhập user.
  - Tạo booking.
  - Trigger notification.
  - Kiểm tra trạng thái cuối cùng.

## 3) Chiến lược Testing Coverage với JaCoCo

Áp dụng cho từng microservice:

- **Line Coverage tối thiểu: 80%**
- **Branch Coverage tối thiểu: 70%**

Thiết lập **quality gate fail build** nếu không đạt ngưỡng.

Lý do cần quality gate:

- Ngăn PR làm giảm chất lượng kiểm thử.
- Tạo chuẩn đồng nhất giữa các service.
- Buộc đội ngũ bổ sung test cho nhánh logic quan trọng, không chỉ “chạy qua dòng lệnh”.

Lưu ý:

- Không chạy theo % một cách máy móc; ưu tiên coverage cho business-critical paths (booking workflow, payment/notification trigger, retry/timeout handling).

## 4) Giải pháp kiểm thử giao tiếp giữa các services

Chiến lược kết hợp 3 lớp:

1. **Integration tests với Testcontainers**
   - Dựng môi trường gần thật: DB + broker + service dependency giả lập.
   - Kiểm tra serialization, auth, timeout, retry, idempotency.

2. **Contract tests với Pact**
   - Chặn breaking change ở API contract ngay tại PR.
   - Mỗi service vừa là consumer vừa có thể là provider.

3. **E2E tests theo nghiệp vụ**
   - Xác minh luồng xuyên suốt UserService → BookingService → NotificationService.
   - Chỉ giữ bộ smoke/regression ngắn để không làm pipeline quá chậm.

## 5) Tích hợp vào CI/CD

Đề xuất pipeline:

1. **PR Pipeline (nhanh, bắt lỗi sớm)**
   - Build + unit tests.
   - Slice tests (`@WebMvcTest`, `@DataJpaTest`).
   - JaCoCo check gate (80/70).
   - Pact consumer tests + publish contract.

2. **Main branch pipeline (đầy đủ hơn)**
   - Tất cả bước PR.
   - Provider contract verification.
   - Integration tests với Testcontainers.
   - Smoke E2E API.

3. **Nightly/Pre-release pipeline**
   - Full regression E2E.
   - Test kịch bản lỗi: timeout, retry, circuit breaker, duplicate message.
   - Báo cáo xu hướng chất lượng (flaky tests, coverage drift, test duration).

Nguyên tắc vận hành:

- PR phải trả kết quả nhanh (mục tiêu dưới 10–15 phút).
- Test nặng chuyển sang main/nightly để cân bằng tốc độ và độ tin cậy.
- Flaky test phải được theo dõi và xử lý như bug.

---

## Kết luận

Đối với hệ thống Booking microservices, chiến lược hiệu quả là kết hợp:

- Unit test làm nền,
- Integration + contract test để bảo vệ biên giao tiếp,
- E2E tinh gọn cho luồng nghiệp vụ quan trọng,
- JaCoCo quality gates trong CI/CD để tự động hóa kiểm soát chất lượng.

Cách tiếp cận này đáp ứng mục tiêu coverage (80% line, 70% branch), giảm lỗi tích hợp và vẫn giữ tốc độ phát triển.
