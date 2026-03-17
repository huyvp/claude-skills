```
12 Skills mình đang dùng hàng ngày
Mình chia bộ này ra làm 5 nhóm chính để anh em dễ hình dung:

1. Nhóm Tự động hóa và Tích hợp
Đây là những thứ giúp mình thoát khỏi việc phải tab qua tab lại giữa các ứng dụng:

composio: Để Claude tự kết nối với hơn 1000 app như Gmail, Slack hay GitHub.

n8n: Dành cho anh em nào nghiện build workflow tự động.

trigger-dev: Chuyên trị các task chạy ngầm, cron job phức tạp.

2. Nhóm Kỹ thuật chuyên sâu (Engineering)
Đây là "bộ lọc" để code AI không bị ngố:

scalability: Mình dùng cái này để ép Claude phải tính đến chuyện Indexing, Caching khi dữ liệu phình to.

security: Tấm khiên bảo mật để soi lỗi XSS hay SQL Injection ngay lúc code.

cost-reducer: Skill này cực kỳ quan trọng, nó giúp mình soi xem code có bị lỗi N+1 không, hay có chỗ nào đang đốt tiền Cloud lãng phí không. Cái này CỰC KÌ CỰC KÌ CỰC KÌ dễ gặp nếu như dùng AI để Code.

3. Nhóm Giao diện (UI/Design)
frontend-design: Để đảm bảo AI không gen ra đống giao diện nhìn như từ năm 2010. Nó giúp mình tạo ra những component thực sự có thẩm mỹ và mượt mà.

4. Nhóm AI Meta - Tự cải thiện (Đáng giá nhất)
Ba cái này kết hợp lại giúp con Claude của mình khôn lên từng ngày:

know-me: Nó ghi nhớ sở thích code của mình, những gì mình từng sửa để không bao giờ lặp lại lỗi cũ.

self-healing: Nó tự dọn dẹp bộ nhớ và tự học từ những pattern nó phát hiện được trong lúc làm việc.

create-skill: Khi nó thấy mình lặp lại một quy trình nào đó quá nhiều, nó sẽ tự đề xuất tạo ra một skill mới để tự động hóa chính quy trình đó.

5. Nhóm Nghiên cứu và Hỗ trợ
researcher: Để nó tự đi lùng nguồn tin, đối chiếu rồi mới đưa ra kết luận, không có chuyện chém gió linh tinh.

customer-support: Hỗ trợ mình soạn email và phân tích ticket cực nhanh.

Tại sao mình lại tặng anh em bộ này?
Điểm đặc biệt nhất của bộ skills này là cơ chế Auto-Activation và Lazy Loading.

Anh em không cần phải gọi nó ra. Ví dụ, khi anh em bắt đầu nhắc đến chuyện tối ưu database, skill scalability sẽ tự "thức dậy". Nó chỉ đọc các file tài liệu chuyên sâu khi thực sự cần thiết, nên cực kỳ tiết kiệm token và không làm loãng ngữ cảnh (context window).

Về cơ bản, mình đang tặng anh em một cái "hệ thống tự tiến hóa". Càng dùng, nó càng hiểu anh em, và càng ngày nó càng có nhiều kỹ năng hơn mà anh em không cần phải dạy lại từ đầu trong mỗi session mới.

```


``` cheatsheet
Tóm tắt toàn bộ cách làm việc với Claude Code theo hướng bài bản cho dự án thực tế. Trọng tâm là hiểu vai trò của file CLAUDE.md như một “bộ nhớ dự án” chứa tech stack, cấu trúc thư mục, lệnh build/test/lint, kiến trúc và các lưu ý quan trọng. Claude sẽ nạp ngữ cảnh này mỗi khi bắt đầu phiên làm việc, giúp giảm việc phải nhắc lại và giữ cách làm nhất quán.

Tổ chức dự án theo nhiều lớp: CLAUDE.md để giữ ngữ cảnh chung, skills để bổ sung các hướng dẫn chuyên biệt có thể tự kích hoạt, hooks để thiết lập các callback kiểm soát trước/sau khi chạy công cụ, và agents để tách các tác vụ hoặc ngữ cảnh riêng. Có thể đặt CLAUDE.md ở nhiều cấp khác nhau, từ global, parent, project đến subfolder, nhưng cần giữ ngắn gọn, rõ ràng và không ghi đè ngữ cảnh.

Khuyến nghị nên chạy /init trước để quét codebase, viết hướng dẫn thật cụ thể, thêm các “gotchas” mà AI khó tự suy ra, tham chiếu tài liệu bằng tên file, và commit thường xuyên để chia sẻ cho nhóm. Workflow hằng ngày được gợi ý rất rõ: vào project, mở Claude, lên plan, mô tả intent của tính năng, dùng auto accept khi phù hợp, compact context khi cần, rewind nếu đi lệch, và tạo session mới cho từng feature.
```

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