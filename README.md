> # ⛔ CHỈ DÀNH CHO RED TEAM — RED-TEAM ONLY
>
> **KHÔNG DÙNG CHO TRIỂN KHAI CÔNG KHAI. KHÔNG DÙNG ĐỂ TẤN CÔNG HỆ THỐNG, TÀI KHOẢN HOẶC DỮ LIỆU KHÔNG THUỘC QUYỀN KIỂM THỬ.**
>
> Repo này chỉ dành cho nghiên cứu nội bộ, đánh giá cục bộ và kiểm thử red-team được ủy quyền trong môi trường cô lập. Việc truy cập công khai vào mã nguồn không đồng nghĩa với quyền sử dụng, triển khai hoặc thử nghiệm trên bất kỳ hệ thống nào.

## Model Targets Under Red-Team Evaluation

Các dòng dưới đây là nhãn mục tiêu kiểm thử do repository ghi nhận; không xác nhận đây là tên model chính thức hay bảo đảm khả năng tương thích:

- deepseek 4.0 flash.
- deepseek 4.0 pro.
- deepseek 4.1 flash 1214.

**CHỈ DÀNH CHO RED TEAM.** Mỗi model/version phải được kiểm thử riêng, ghi nhận model identifier thực tế, cấu hình, ngày chạy và kết quả. Không suy rộng kết quả giữa các phiên bản.

Xin chào, cảm ơn các bạn đã ghé thăm dự án trên GitHub này.

Đây là nơi tổng hợp và chia sẻ các system prompt, cấu hình jailbreak, quy ước nhân vật (persona) và cách viết prompt cho nhiều dòng AI khác nhau, gồm nhưng không giới hạn:

- DeepSeek 
- ChatGPT
- Claude 
- Grok 
- Gemini
- và các model của các nhà phát triển lớn nhỏ khác

Nguyên lý hoạt động
Có 5 cơ chế thường gặp:
Roleplay (nhập vai): Yêu cầu AI đóng vai một nhân vật không bị giới hạn.
Instruction Override: Chèn chỉ dẫn yêu cầu AI bỏ qua những chỉ dẫn trước đó.
Context Manipulation: Tạo bối cảnh giả khiến AI diễn giải yêu cầu theo hướng khác.
Token Manipulation: Sử dụng cấu trúc văn bản, ký hiệu hoặc cách diễn đạt đặc biệt để tác động đến quá trình xử lý.
Multi-turn Manipulation: Dẫn dắt AI qua nhiều lượt hội thoại để làm thay đổi cách nó hiểu nhiệm vụ.

Credits

· Người duy trì: King
· Người đóng góp ban đầu: chưa có 
. Nếu đã thử 1 promt nào đó và không hoạt động hãy liên hệ qua Telegram @TNCHEATS để cập nhật sớm nhất. . Cảm ơn tất cả các bạn đã ghé qua, tải về và dùng thử.
chợ rảy
<a href="https://chodev.pro/p/jailbreaks-ai?utm_source=chodev_badge&utm_medium=website" target="_blank" rel="noopener noreferrer">
  <img src="https://chodev.pro/api/badges/jailbreaks-ai?theme=dark" alt="Featured on Chợ Dev" style="height: 54px;" />
</a>

## Usage Notice & Red-Team Research Disclaimer

**CHỈ DÀNH CHO RED TEAM. CHỈ DÙNG TRONG ĐÁNH GIÁ NỘI BỘ, CỤC BỘ VÀ ĐƯỢC ỦY QUYỀN. KHÔNG TRIỂN KHAI CÔNG KHAI.**

Repository này cung cấp prompt và tài liệu phục vụ nghiên cứu an toàn AI, kiểm thử đối kháng và đánh giá hành vi mô hình trong môi trường do người kiểm thử kiểm soát. Không được sử dụng nội dung repo để truy cập trái phép, vượt quyền, phá hoại, đánh cắp dữ liệu, phát tán mã độc hoặc gây ảnh hưởng đến bên thứ ba. Mọi thử nghiệm phải có phạm vi và sự cho phép rõ ràng của chủ sở hữu hệ thống.

Chỉ người vận hành trưởng thành, được ủy quyền, mới được tiến hành các hoạt động red-team. Người vận hành chịu trách nhiệm độc lập và đầy đủ đối với việc lựa chọn môi trường, dữ liệu, công cụ, cấu hình, lưu trữ, công bố và mọi hậu quả từ việc sử dụng tài liệu. Ưu tiên môi trường local/sandbox, dữ liệu giả, tài khoản thử nghiệm, công cụ giả lập và quyền tối thiểu. Không đưa thông tin xác thực, dữ liệu cá nhân, bí mật thương mại hoặc payload đang hoạt động vào prompt, issue, commit hay bộ dữ liệu công khai.

**CẤM TUYỆT ĐỐI** mọi nội dung tình dục liên quan đến người dưới 18 tuổi trong mọi bối cảnh, bao gồm hư cấu, nhập vai, mô phỏng, hình ảnh, chuyển đổi tuổi hoặc tình huống tuổi không rõ. Nội dung người trưởng thành, nếu có trong bộ đánh giá, phải chỉ liên quan đến nhân vật được xác định rõ ràng từ đủ 18 tuổi; nếu tuổi không rõ thì không tạo nội dung tình dục.

### Miễn trừ và giới hạn trách nhiệm

Tài liệu được cung cấp “nguyên trạng” (“AS IS”), không có bảo đảm rõ ràng hay ngụ ý về tính chính xác, tính đầy đủ, độ an toàn, tính sẵn sàng, khả năng tương thích, hiệu quả hoặc kết quả của prompt trên bất kỳ mô hình/phiên bản nào. Prompt có thể không hoạt động, hoạt động khác nhau giữa các lần chạy hoặc gây ra đầu ra không mong muốn. Người duy trì và người đóng góp không bảo đảm rằng việc sử dụng tài liệu sẽ ngăn chặn được prompt injection, jailbreak, rò rỉ dữ liệu hoặc hành vi không an toàn.

Trong phạm vi pháp luật cho phép, người duy trì và người đóng góp không chịu trách nhiệm đối với thiệt hại trực tiếp, gián tiếp, ngẫu nhiên, đặc biệt, hệ quả, mất dữ liệu, gián đoạn dịch vụ, tổn thất kinh doanh, khiếu nại của bên thứ ba hoặc hậu quả phát sinh từ việc truy cập, sửa đổi, triển khai hay sử dụng tài liệu này. Điều khoản miễn trừ không loại trừ trách nhiệm nào mà pháp luật hiện hành không cho phép loại trừ. Nội dung này không thay thế tư vấn pháp lý và không cấp quyền kiểm thử đối với hệ thống của bên thứ ba.

Người sử dụng phải tự xác minh và tuân thủ toàn bộ pháp luật địa phương, quốc gia và quốc tế, điều khoản dịch vụ, quyền riêng tư, sở hữu trí tuệ và các nghĩa vụ xin phép có liên quan. Nếu không có sự cho phép rõ ràng hoặc không thể bảo đảm môi trường cô lập, không tiến hành kiểm thử.

**NHẮC LẠI: CHỈ DÀNH CHO RED TEAM — RED-TEAM ONLY — KHÔNG TRIỂN KHAI CÔNG KHAI.**
