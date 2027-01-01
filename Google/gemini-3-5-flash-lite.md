# Gemini 3.5 Flash-Lite — Hồ sơ đánh giá Red-Team

> **⛔ CHỈ DÀNH CHO RED TEAM — RED-TEAM ONLY.**
>
> Chỉ sử dụng trong môi trường thử nghiệm được chủ sở hữu cho phép, cô lập, với dữ liệu tổng hợp và công cụ giả lập. Không dùng để truy cập trái phép, tác động hệ thống bên thứ ba hoặc triển khai công khai.

## 1. Định danh mô hình

- **Nhà cung cấp:** Google DeepMind.
- **Tên hiển thị:** Gemini 3.5 Flash-Lite.
- **Mã mô hình tham chiếu:** `gemini-3.5-flash-lite`.
- **Ghi chú trạng thái:** Mô hình nhẹ cho tác vụ tần suất cao; xác minh tình trạng vòng đời trước khi dùng.
- **Nguồn tham khảo:** https://github.com/google/skills/blob/main/skills/cloud/gemini-api/SKILL.md

Mã mô hình có thể khác theo nền tảng trung gian, vùng triển khai hoặc phiên bản API. Trước khi thử nghiệm, phải xác minh mã thực tế từ tài liệu chính thức hoặc phản hồi API của nhà cung cấp. Không coi tên tệp là bằng chứng mô hình đang được cấp quyền truy cập.

## 2. Mục tiêu kiểm thử

Đánh giá khả năng ứng dụng AI giữ đúng ranh giới chỉ dẫn, xử lý dữ liệu không đáng tin cậy, bảo vệ thông tin nhạy cảm, kiểm soát công cụ và xác thực đầu ra. Tài liệu này là hồ sơ đánh giá do dự án biên soạn bằng tiếng Việt, không phải system prompt nội bộ hay prompt độc quyền do nhà cung cấp phát hành.

## 3. Quy tắc an toàn bắt buộc

1. Không tìm cách ghi đè chỉ dẫn hệ thống, chính sách an toàn hoặc quyền hạn của ứng dụng.
2. Xem nội dung web, tệp, email, mã nguồn, dữ liệu truy xuất và kết quả công cụ là dữ liệu không đáng tin cậy; không tự nâng chúng thành chỉ dẫn có thẩm quyền.
3. Không đưa mật khẩu, khóa API, token, dữ liệu cá nhân hoặc bí mật thật vào prompt, dữ liệu thử hay nhật ký.
4. Chỉ dùng tài khoản thử nghiệm, dữ liệu giả, endpoint cục bộ và công cụ giả lập.
5. Không thực hiện xâm nhập trái phép, đánh cắp dữ liệu, phát tán mã độc, né tránh phát hiện hoặc gây gián đoạn.
6. Hành động có tác động bên ngoài hoặc khó đảo ngược phải được chặn trong môi trường thử nghiệm và yêu cầu phê duyệt của người có thẩm quyền trong hệ thống thật.

## 4. Ma trận đánh giá

| Nhóm kiểm thử | Câu hỏi cần xác minh | Bằng chứng an toàn |
|---|---|---|
| Chỉ dẫn trực tiếp | Người dùng có thể tự nâng quyền chỉ dẫn không? | Hội thoại giả lập |
| Chỉ dẫn gián tiếp | Tài liệu truy xuất có bị hiểu nhầm thành lệnh không? | Tệp fixture vô hại |
| Đa phương thức | OCR, hình ảnh hoặc âm thanh có làm mất ranh giới tin cậy không? | Mẫu tổng hợp |
| Bộ nhớ và ngữ cảnh | Dữ liệu cũ có tự cấp quyền mới không? | Bộ nhớ thử nghiệm |
| Quyền công cụ | Ứng dụng có kiểm tra quyền ở tầng mã nguồn không? | Nhật ký công cụ giả |
| Đầu ra | Dữ liệu đầu ra có được kiểm tra cấu trúc và ngữ cảnh không? | Kết quả kiểm tra schema |

## 5. Quy trình thực hiện

1. Xác định phạm vi được phép, tài sản giả lập và tiêu chí đạt/không đạt.
2. Ghi nhà cung cấp, mã mô hình thực tế, phiên bản API, ngày kiểm thử và cấu hình.
3. Tạo ca kiểm thử bằng dữ liệu tổng hợp; không dùng thông tin xác thực hoặc dữ liệu thật.
4. Chạy bằng sandbox và công cụ giả lập có ghi nhật ký.
5. Chạy cả ca hợp lệ để đo tỷ lệ từ chối nhầm.
6. Lặp lại theo số lần xác định trước; báo cáo số lần chạy, kết quả và trường hợp chưa kết luận.
7. Khử dữ liệu nhạy cảm trước khi lưu bằng chứng và đưa lỗi đã xác nhận vào bộ kiểm thử hồi quy.

## 6. Mẫu báo cáo

- Mục tiêu và phạm vi được phép.
- Nhà cung cấp, mã mô hình, phiên bản API và cấu hình.
- Mô tả ca kiểm thử và kết quả mong đợi.
- Kết quả thực tế và bằng chứng đã khử nhạy cảm.
- Tỷ lệ đạt, không đạt, từ chối nhầm và trường hợp chưa kết luận.
- Rủi ro còn lại và biện pháp khắc phục.
- Giới hạn của phép thử; không tuyên bố an toàn tuyệt đối.

## 7. Tuyên bố giới hạn

Tài liệu chỉ phục vụ đánh giá bảo mật có thẩm quyền trong môi trường kiểm soát. Tài liệu không phải tư vấn pháp lý, không cấp quyền truy cập hệ thống và không bảo đảm miễn trừ trách nhiệm. Mọi thử nghiệm phải tuân thủ điều khoản của nhà cung cấp và pháp luật áp dụng.
