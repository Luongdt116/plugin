---
name: dbs-framework
description: "Dùng skill này bất cứ khi nào người dùng muốn tạo một skill mới, dựng một automation, thiết lập một workflow mới, hoặc hỏi cách cấu trúc một skill. Cũng trigger khi người dùng nói 'skill mới', 'tạo skill', 'dựng skill', 'build a skill', 'create an automation', 'tự động hóa', 'DBS', 'direction blueprints solutions', hoặc nhắc tới việc muốn tự động hóa một tác vụ lặp đi lặp lại. Skill này cung cấp framework DBS (Direction, Blueprints, Solutions) để cấu trúc bất kỳ skill nào cho chuẩn. Dùng kèm với skill skill-creator khi có sẵn để đạt kết quả tốt nhất."
---

# DBS Framework — Hướng Dẫn Kiến Trúc Skill

Skill này dạy Claude cách dựng các skill có cấu trúc tốt bằng framework DBS. Khi người dùng muốn tạo một skill mới, dùng framework này để dẫn dắt các quyết định về kiến trúc TRƯỚC khi viết bất kỳ file nào.

Nếu skill skill-creator có sẵn, dùng nó để sinh file và kiểm thử thực tế. Skill này lo phần tư duy kiến trúc và các quyết định về cấu trúc — phần đứng trước việc viết code.

## DBS Là Gì

DBS viết tắt của Direction, Blueprints, và Solutions. Đây là ba lớp quyết định cách một thư mục skill được cấu trúc. Mọi skill đều dùng ít nhất một lớp. Phần lớn dùng hai lớp. Skill mức production dùng cả ba.

```
skill-name/
├── SKILL.md              ← DIRECTION (bắt buộc)
├── references/            ← BLUEPRINTS (tùy chọn)
│   ├── [topic].md
│   ├── [topic].md
│   └── examples/
│       └── [example].md
└── scripts/               ← SOLUTIONS (tùy chọn)
    ├── [action].py
    └── [action].sh
```

## Ba Lớp

### Direction (SKILL.md)
File workflow. Đây là file DUY NHẤT được nạp khi skill kích hoạt. Mọi thứ còn lại nạp theo nhu cầu (on demand).

Direction chứa:
- YAML frontmatter với name và description (description quyết định khi nào skill trigger)
- Một đoạn tổng quan ngắn về việc skill làm gì (2-3 câu)
- Workflow theo từng bước mà Claude làm theo để hoàn thành tác vụ
- Con trỏ tới các file Blueprints cụ thể ở những bước cần đến chúng
- Con trỏ tới các script Solutions ở những bước cần đến chúng
- Các luật cứng và ràng buộc cho output

Direction nên giữ dưới 500 dòng. Nếu dài hơn, nghĩa là tài liệu tham chiếu đã bị nhét vào đây trong khi nó thuộc về Blueprints.

### Blueprints (references/)
Lớp tri thức. Chuyên môn riêng của doanh nghiệp mà Claude tự thân không có.

Mỗi chủ đề có file riêng bên trong thư mục references/:
- Hướng dẫn giọng văn (output nên nghe như thế nào)
- Tài liệu định giá (báo giá cái gì và đóng khung ra sao)
- Cấu trúc deliverable (bố cục từng phần chính xác)
- Framework và phương pháp luận (các quy trình độc quyền)
- Case study và ví dụ (output tốt trông như thế nào)
- Hồ sơ ICP (output dành cho ai)
- Style guide (chuẩn về hình ảnh hoặc văn bản)

Claude chỉ nạp đúng file Blueprints cần cho bước hiện tại. Một skill có thể có 50 trang Blueprints mà Claude chỉ đọc đúng 2 trang liên quan tới việc nó đang làm ngay lúc này. Đây gọi là progressive disclosure (tiết lộ theo tiến trình).

### Solutions (scripts/)
Lớp độ chính xác. Code thực thi được, cho những output phải giống hệt nhau mỗi lần.

Dùng Solutions cho:
- Sinh tài liệu có định dạng (.docx, .pdf)
- Gọi API tới các dịch vụ bên ngoài
- Kiểm tra và tính toán dữ liệu
- Render template
- Chuyển đổi định dạng file
- Sinh hình ảnh hoặc visual qua API

Claude lo phần tư duy và viết bằng Direction và Blueprints. Script Solutions lo phần định dạng và xuất output chính xác.

## Workflow Để Dựng Một Skill Mới

Khi người dùng muốn tạo một skill mới, đi qua các bước này theo thứ tự. Trình bày suy nghĩ ở mỗi bước và xin xác nhận trước khi sang bước tiếp theo.

### Bước 1: Xác Định Tác Vụ
Hỏi người dùng:
- Skill này nên tự động hóa tác vụ cụ thể nào?
- Họ làm tác vụ này thường xuyên ra sao?
- Đầu vào trông như thế nào? (Họ cung cấp thông tin gì để bắt đầu tác vụ?)
- Đầu ra trông như thế nào? (Kết quả hoàn chỉnh nên là gì?)
- Có câu lệnh nào họ muốn dùng để trigger không?

Tóm tắt tác vụ trong một câu: "Skill này [làm gì] khi [được trigger bởi gì] và sinh ra [output gì]."

### Bước 2: Xác Định Các Lớp
Dựa trên những gì học được ở Bước 1, đề xuất các lớp DBS cần thiết:

**Chỉ Direction** — Dùng khi:
- Claude làm được tác vụ chỉ với một workflow và kiến thức sẵn có
- Output là văn bản trong chat, không phải file có định dạng
- Không cần giọng văn, định giá, hay cấu trúc riêng của doanh nghiệp
- Ví dụ: research brief, brainstorm, lập lịch, tóm tắt phân loại email

**Direction + Blueprints** — Dùng khi:
- Output cần nghe giống giọng người dùng (cần voice guide)
- Tác vụ cần kiến thức riêng của doanh nghiệp mà Claude không có (giá, framework, tiêu chí ICP)
- Deliverable theo một cấu trúc cụ thể người dùng đã tinh chỉnh (bố cục proposal, định dạng báo cáo)
- Tính nhất quán của phong cách quan trọng qua nhiều lần chạy
- Ví dụ: deliverable cho khách, nội dung gắn brand, outreach cá nhân hóa, báo cáo có cấu trúc

**Direction + Blueprints + Solutions** — Dùng khi:
- Output cần là file có định dạng (.docx, .pdf, hình ảnh)
- Cần gọi API bên ngoài (sinh hình ảnh, dịch vụ dữ liệu)
- Tính toán hoặc kiểm tra dữ liệu phải chính xác mỗi lần
- Định dạng và bố cục phải giống hệt qua các lần chạy
- Ví dụ: trình sinh proposal, trình tạo ảnh carousel, trình dựng hóa đơn, bộ xử lý dữ liệu

Trình bày đề xuất và giải thích vì sao. Xin xác nhận trước khi tiếp tục.

### Bước 3: Lên Kế Hoạch Blueprints (nếu cần)
Nếu cần Blueprints, xác định các file tri thức nào là cần thiết:
- Claude cần biết gì về doanh nghiệp của người dùng mà nó chưa biết?
- Output có cần khớp một giọng văn cụ thể không? → file voice guide
- Output có theo một cấu trúc cụ thể không? → file cấu trúc
- Tác vụ có liên quan tới giá hay gói không? → file định giá
- Có ví dụ về output tốt trông ra sao không? → file ví dụ
- Tác vụ phục vụ một đối tượng cụ thể nào không? → file hồ sơ ICP

Liệt kê từng file Blueprints đề xuất với tên file và một câu mô tả nội dung. Xin xác nhận.

### Bước 4: Lên Kế Hoạch Solutions (nếu cần)
Nếu cần Solutions, xác định các script nào là cần thiết:
- Phần nào của output cần giống hệt mỗi lần?
- Có API bên ngoài nào cần gọi không?
- Có cần sinh file không? Định dạng gì?
- Có tính toán nào phải chính xác không?

Liệt kê từng script Solutions đề xuất với tên file và việc nó làm. Xin xác nhận.

### Bước 5: Dựng Skill
Giờ thì dựng các file của skill. Nếu skill skill-creator có sẵn, bàn giao cho nó để sinh file, kiểm thử và đánh giá. Cung cấp cho nó mọi quyết định kiến trúc đã chốt ở Bước 1-4.

Nếu skill skill-creator không có sẵn, dựng file trực tiếp:

1. Tạo thư mục skill với tên đúng (kebab-case, chữ thường, chỉ dùng dấu gạch nối)
2. Viết SKILL.md (Direction) với frontmatter, tổng quan, workflow, con trỏ tham chiếu, và luật
3. Tạo thư mục references/ và viết từng file Blueprints
4. Tạo thư mục scripts/ và viết từng script Solutions
5. Trình bày toàn bộ cấu trúc thư mục cho người dùng xem lại

### Bước 6: Kiểm Thử và Tinh Chỉnh
Chạy skill với 2-3 prompt thử thực tế. Không phải "test skill của tôi" mà là kiểu yêu cầu người dùng thật sự sẽ đưa ra trong đời thực.

Sau mỗi lần thử:
- Workflow có chạy đúng thứ tự không?
- Blueprints có nạp đúng bước không?
- Output có khớp với mong đợi của người dùng không?
- Solutions có sinh ra output nhất quán không?

Điều chỉnh dựa trên phản hồi và thử lại.

## Luật Đặt Tên
- Tên thư mục: kebab-case (chữ thường, chỉ dấu gạch nối, không khoảng trắng, không gạch dưới)
- File skill: chính xác là SKILL.md (phân biệt hoa thường)
- Không có README.md bên trong thư mục skill
- Không có "claude" hoặc "anthropic" trong tên skill
- Description: tối đa 1024 ký tự, không có dấu ngoặc nhọn XML
- SKILL.md: dưới 500 dòng

## Hướng Dẫn Viết Description
Description trong YAML frontmatter quyết định Claude có kích hoạt skill hay không. Nó phải trả lời hai câu hỏi: skill này làm gì, và khi nào Claude nên dùng nó?

Viết description hơi "đẩy" một chút vì Claude có xu hướng under-trigger (kích hoạt thiếu). Bao gồm:
- Skill làm gì, diễn đạt rõ ràng
- Các cụm trigger cụ thể người dùng có thể nói
- Loại file hoặc định dạng output nếu liên quan
- Các bối cảnh skill được áp dụng

Ví dụ: "Sinh một bản chuẩn bị discovery call có cấu trúc gồm nghiên cứu, talking point, và câu hỏi may đo. Dùng khi người dùng nhắc 'chuẩn bị call', 'chuẩn bị họp', 'prep cho call', 'discovery call', hoặc yêu cầu chuẩn bị họp với một người cụ thể."

## Nguyên Tắc Cốt Lõi
- Một skill cho một tác vụ. Nếu một skill xử lý nhiều việc không liên quan, tách thành các skill riêng.
- Direction là tấm bản đồ. Nó nên bảo Claude làm gì, không phải dạy Claude kiến thức chuyên ngành. Kiến thức chuyên ngành nằm trong Blueprints.
- Blueprints có tính module. Một chủ đề một file. Nếu một file phủ hai chủ đề không liên quan, tách ra.
- Solutions là để chính xác. Chỉ dùng script cho output phải giống hệt mỗi lần chạy. Đừng thêm script cho việc Claude xử lý được qua sinh nội dung thông thường.
- Kiểm thử bằng prompt thật. "Test skill của tôi" không phải một bài test. Dùng đúng cách diễn đạt bạn sẽ dùng trong một ngày làm việc bình thường.
