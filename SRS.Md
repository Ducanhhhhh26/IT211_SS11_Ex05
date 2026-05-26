Bối cảnh & Nghiệp vụ

Bạn là kiến trúc sư phần mềm chính của một startup mới đang xây dựng hệ thống đặt lịch hẹn (Booking System) dưới dạng microservices. Hệ thống bao gồm nhiều dịch vụ như UserService (quản lý người dùng), BookingService (xử lý đặt lịch), NotificationService (gửi thông báo qua email/SMS). Mỗi dịch vụ có database riêng và giao tiếp qua API REST. Startup đang mở rộng nhanh chóng và cần một chiến lược kiểm thử toàn diện, bền vững để đảm bảo chất lượng và tốc độ phát triển.

Quy tắc nghiệp vụ

Tất cả các dịch vụ phải có mức độ kiểm thử cao (coverage objective 80% line, 70% branch).
Hệ thống phải có khả năng mở rộng và sửa đổi dễ dàng mà không phá vỡ các tính năng hiện có.
Quy trình CI/CD phải tự động hóa tối đa quá trình kiểm thử.
Vấn đề hiện tại

Với kiến trúc microservices và tốc độ phát triển nhanh, đội ngũ đang gặp khó khăn trong việc duy trì chất lượng code. Các lỗi thường xuyên xuất hiện khi các dịch vụ tích hợp với nhau, và việc kiểm thử thủ công đang trở thành nút thắt cổ chai.

Yêu cầu nộp bài

Phần 1 - Phân tích logic: Phân tích các thách thức kiểm thử cụ thể mà một kiến trúc microservices mang lại so với kiến trúc monolithic. Tại sao việc chỉ dựa vào Unit Test là chưa đủ để đảm bảo chất lượng trong trường hợp này?
Phần 2 - Thực thi: Bạn được yêu cầu thiết kế một chiến lược kiểm thử toàn diện cho hệ thống Booking microservices. Hãy trình bày chiến lược này dưới dạng một báo cáo bằng văn bản (không cần code), bao gồm các phần sau:
Mô hình kiểm thử: Đề xuất một mô hình kim tự tháp kiểm thử (Test Pyramid) phù hợp cho kiến trúc microservices của bạn, giải thích lý do lựa chọn và tỷ lệ ước tính của từng loại test (Unit, Integration, End-to-End).
Công cụ và kỹ thuật: Đề xuất các công cụ và kỹ thuật cụ thể cho từng tầng của kim tự tháp (ví dụ: JUnit 5, Mockito, AssertJ, Spring @DataJpaTest, @WebMvcTest, Testcontainers, REST Assured, Selenium/Cypress).
Chiến lược cho Testing Coverage: Đề xuất cách sử dụng JaCoCo để thiết lập Quality Gates (ngưỡng tối thiểu cho Line và Branch Coverage) cho từng microservice và giải thích tại sao cần áp dụng chúng.
Giải pháp kiểm thử cho các giao tiếp giữa các services: Trình bày cách bạn sẽ kiểm thử sự tương tác giữa các microservices (ví dụ: Integration tests sử dụng Testcontainers, Consumer-driven Contract Testing (CDC) với Pact, hoặc End-to-End tests).
Tích hợp vào CI/CD: Phác thảo cách các bài kiểm thử này sẽ được tích hợp vào quy trình CI/CD để đảm bảo phản hồi nhanh chóng và tự động hóa chất lượng.