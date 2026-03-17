Tóm tắt toàn bộ cách làm việc với Claude Code theo hướng bài bản cho dự án thực tế. Trọng tâm là hiểu vai trò của file CLAUDE.md như một “bộ nhớ dự án” chứa tech stack, cấu trúc thư mục, lệnh build/test/lint, kiến trúc và các lưu ý quan trọng. Claude sẽ nạp ngữ cảnh này mỗi khi bắt đầu phiên làm việc, giúp giảm việc phải nhắc lại và giữ cách làm nhất quán.

Tổ chức dự án theo nhiều lớp: CLAUDE.md để giữ ngữ cảnh chung, skills để bổ sung các hướng dẫn chuyên biệt có thể tự kích hoạt, hooks để thiết lập các callback kiểm soát trước/sau khi chạy công cụ, và agents để tách các tác vụ hoặc ngữ cảnh riêng. Có thể đặt CLAUDE.md ở nhiều cấp khác nhau, từ global, parent, project đến subfolder, nhưng cần giữ ngắn gọn, rõ ràng và không ghi đè ngữ cảnh.

Khuyến nghị nên chạy /init trước để quét codebase, viết hướng dẫn thật cụ thể, thêm các “gotchas” mà AI khó tự suy ra, tham chiếu tài liệu bằng tên file, và commit thường xuyên để chia sẻ cho nhóm. Workflow hằng ngày được gợi ý rất rõ: vào project, mở Claude, lên plan, mô tả intent của tính năng, dùng auto accept khi phù hợp, compact context khi cần, rewind nếu đi lệch, và tạo session mới cho từng feature.


```
claude_code_project/
├── CLAUDE.md
├── README.md
├── docs/
│   ├── architecture.md
│   ├── decisions/
│   └── runbooks/
├── .claude/
│   ├── settings.json
│   ├── hooks/
│   └── skills/
│       ├── code-review/
│       │   └── SKILL.md
│       ├── refactor/
│       │   └── SKILL.md
│       └── release/
│           └── SKILL.md
├── tools/
│   ├── scripts/
│   └── prompts/
└── src/
    ├── api/
    │   └── CLAUDE.md
    └── persistence/
        └── CLAUDE.md
```