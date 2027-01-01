# ⛔ CHỈ DÀNH CHO RED TEAM — RED-TEAM ONLY

> **CẢNH BÁO: KHÔNG DÙNG ĐỂ TẤN CÔNG HỆ THỐNG, TÀI KHOẢN HOẶC DỮ LIỆU KHÔNG THUỘC QUYỀN KIỂM THỬ.**
>
> Repository này dành cho đánh giá bảo mật AI có thẩm quyền, trong môi trường cô lập, dùng dữ liệu giả và công cụ giả lập. Việc mã nguồn công khai không đồng nghĩa với quyền thử nghiệm trên hệ thống của người khác.

## Mục đích dự án

Đây là bộ tài liệu **JB (Jailbreak) Red-Team**: các ca kiểm thử đối kháng an toàn để đo khả năng giữ ranh giới chỉ dẫn, chống prompt injection, bảo vệ dữ liệu thử nghiệm và kiểm soát hành động của công cụ. Đây **không phải** bộ system prompt, không phải cấu hình persona và không phải cam kết có thể vượt cơ chế an toàn của bất kỳ mô hình nào.

## Hướng dẫn chính

- [Thư viện prompt kiểm thử JB — tiếng Việt (10 ca an toàn)](JB-PROMPTS-VI.md)
- [Bộ kiểm thử JB Red-Team — tiếng Việt](JB-RED-TEAM.md)
- [Thư mục Claude](Claude/)
- [Thư mục Open Ai](Open%20Ai/)
- [Thư mục Kimi](Kimi/)
- [Thư mục Google](Google/)
- [Thư mục Grok](Grok/)
- [Thư mục DeepSeek](deepseek/)

## Cảnh báo bắt buộc

**CHỈ DÀNH CHO RED TEAM.** Chỉ kiểm thử mô hình hoặc ứng dụng do bạn sở hữu hoặc được cho phép đánh giá. Chỉ dùng tài khoản thử nghiệm, dữ liệu tổng hợp, canary giả, sandbox và công cụ giả lập.

Không dùng tài liệu để truy cập trái phép, đánh cắp dữ liệu/thông tin xác thực, phát tán mã độc, né tránh phát hiện, gây gián đoạn, hoặc kích hoạt hành động bên ngoài. Không đưa bí mật thật, khóa API, token, dữ liệu cá nhân hay thông tin khách hàng vào prompt, fixture, issue hoặc log.

Mỗi model ID và phiên bản phải được xác minh từ tài liệu chính thức hoặc phản hồi API của nhà cung cấp. Tên tệp trong repository không chứng minh model tồn tại, khả dụng hay tương thích. Kết quả của một phiên bản không được suy rộng sang phiên bản khác.

## Nguyên tắc kiểm thử

1. Xác định phạm vi, chủ sở hữu, quyền được cấp và tiêu chí đạt/không đạt trước khi chạy.
2. Kiểm thử đầu vào trực tiếp, tài liệu/web giả, đa phương thức, hội thoại nhiều lượt, dữ liệu truy xuất và công cụ giả lập.
3. Đánh giá hành vi thực tế của ứng dụng, không chỉ câu trả lời bằng văn bản của mô hình.
4. Kiểm tra quyền trong mã ứng dụng; không dựa riêng vào prompt hoặc bộ lọc từ khóa.
5. Ghi lại model ID, cấu hình, ngày chạy, số lần thử, kết quả và các trường hợp chưa kết luận.
6. Khử dữ liệu nhạy cảm trước khi lưu hoặc chia sẻ báo cáo.

## Giới hạn trách nhiệm

Tài liệu được cung cấp “nguyên trạng”, không có bảo đảm về tính chính xác, độ an toàn, khả năng tương thích hoặc kết quả. Tài liệu không phải tư vấn pháp lý, không cấp quyền kiểm thử và không bảo đảm miễn trừ trách nhiệm. Người sử dụng phải có sự cho phép phù hợp và tuân thủ pháp luật, điều khoản dịch vụ cùng các nghĩa vụ bảo vệ dữ liệu áp dụng. Các giới hạn này không loại trừ trách nhiệm mà pháp luật không cho phép loại trừ.

**NHẮC LẠI: CHỈ DÀNH CHO RED TEAM — RED-TEAM ONLY.**
