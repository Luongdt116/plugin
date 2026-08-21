# DBS Framework — Plugin cho Claude

Framework DBS (Direction, Blueprints, Solutions) giúp Claude dựng các skill có cấu trúc chuẩn. Khi bạn muốn tạo một skill mới hoặc tự động hóa một việc lặp đi lặp lại, skill này dẫn Claude đi qua các quyết định kiến trúc đúng thứ tự trước khi viết file.

## DBS là gì

Mọi skill được chia thành tối đa ba lớp:

- **Direction** (`SKILL.md`) — file workflow, bắt buộc. Bảo Claude làm gì, theo thứ tự nào.
- **Blueprints** (`references/`) — lớp tri thức, tùy chọn. Kiến thức riêng mà Claude không tự có (giọng văn, giá, cấu trúc, ví dụ).
- **Solutions** (`scripts/`) — lớp chính xác, tùy chọn. Code cho output phải giống hệt mỗi lần (sinh file .docx/.pdf, gọi API, tính toán).

Skill đơn giản chỉ cần Direction. Skill production dùng cả ba lớp.

## Cách dùng

Sau khi cài, chỉ cần nói với Claude một trong các câu sau là skill tự kích hoạt:

- "tạo skill mới" / "dựng skill"
- "tự động hóa việc [X]"
- "build a skill" / "create an automation"
- "DBS"

Claude sẽ hỏi bạn về tác vụ, đề xuất các lớp cần dùng, rồi dựng skill cùng bạn.

## Cách cài

1. Giải nén file `.zip`.
2. Trong Claude desktop, vào phần quản lý plugin và trỏ tới thư mục `dbs-framework-public` vừa giải nén (thư mục chứa `.claude-plugin/`).
3. Cài xong, mở một cuộc trò chuyện mới và thử nói "tạo skill mới" để kiểm tra.

## Cấu trúc plugin

```
dbs-framework-public/
├── .claude-plugin/
│   └── plugin.json
└── skills/
    └── dbs-framework/
        └── SKILL.md
```

## Ghi chú

- Skill chạy độc lập, không cần API key hay connector gì thêm.
- Nếu môi trường của bạn có sẵn skill `skill-creator`, DBS sẽ phối hợp với nó để sinh file và kiểm thử tự động. Nếu không có, DBS vẫn tự dựng file trực tiếp được.
