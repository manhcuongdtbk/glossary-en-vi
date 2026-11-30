# glossary-en-vi

Bộ đối chuẩn thuật ngữ Anh – Việt cho người và cho trợ lý AI (Claude, ChatGPT, Gemini…). Mỗi dòng ghi bản dịch, mức độ chuẩn của bản dịch, nguồn đối chuẩn và ngày kiểm.

*English–Vietnamese glossary for people and AI assistants. Each row cites the standard it was checked against and the date.*

## File

| File | Mảng |
|---|---|
| [claude-ai-tools.csv](claude-ai-tools.csv) | Claude & công cụ AI |
| [ai-general.csv](ai-general.csv) | AI chung |
| [pm-agile.csv](pm-agile.csv) | Quản lý dự án & Agile |
| [jira-software.csv](jira-software.csv) | Jira & phát triển phần mềm |
| [pmi-lexicon-vi.csv](pmi-lexicon-vi.csv) | Bản dịch không chính thức 15 định nghĩa PMI Lexicon v5.0 (xem mục riêng bên dưới) |

Bấm vào file trên GitHub để xem dạng bảng có ô tìm. AI đọc bản thô (raw), ví dụ:
`https://raw.githubusercontent.com/manhcuongdtbk/glossary-en-vi/main/claude-ai-tools.csv`

## Cột

| Cột | Ý nghĩa |
|---|---|
| `term` | Thuật ngữ tiếng Anh |
| `vi` | Bản dịch tiếng Việt (trống nếu không dịch) |
| `vi_status` | Mức độ chuẩn của bản dịch (bảng dưới) |
| `keep_en` | `yes` = khi nói, viết thì giữ tiếng Anh (thường vì giao diện công cụ không có tiếng Việt); `no` = dùng tiếng Việt |
| `definition_vi` | Giải nghĩa ngắn, viết lại bằng lời của repo này, không chép nguyên văn nguồn |
| `standard` | Chuẩn hoặc tài liệu đã đối chiếu, kèm số điều khoản nếu có |
| `source_url` | Nơi đã đọc nguồn (trống nếu chưa có nguồn) |
| `checked_on` | Ngày kiểm (YYYY-MM-DD) |

| `vi_status` | Nghĩa |
|---|---|
| `standard` | Bản dịch lấy từ chuẩn hoặc văn bản chính thức (TCVN, luật, Microsoft Terminology) |
| `community` | Lấy từ bản dịch cộng đồng (vd. Scrum Guide tiếng Việt) |
| `tentative` | Tạm dịch, chưa thấy trong chuẩn nào |
| `none` | Không dịch, giữ tiếng Anh |

## Chuẩn dịch theo loại

| Loại thuật ngữ | Chuẩn ưu tiên |
|---|---|
| Khái niệm AI | TCVN 13902:2023 (Lời nói đầu: hoàn toàn tương đương ISO/IEC 22989:2022) |
| AI trong pháp luật | Luật Trí tuệ nhân tạo 134/2025/QH15, Điều 3 |
| Từ giao diện phần mềm | Microsoft Terminology |
| Quản lý dự án | PMI Lexicon v5.0 (01/2026; không có bản tiếng Việt chính thức) |
| Scrum | Scrum Guide 2020; bản tiếng Việt trên scrumguides.org là bản dịch cộng đồng |
| Kanban | Kanban Guide 2025.5 (ProKanban); Kanban Method (Kanban University) là dòng riêng — PMI-ACP: ECO (bản March 2026) chỉ ghi "Kanban" chung; Agile Practice Guide 2nd ed (2026) gọi tên Kanban Method; tài liệu PMI Authorized PMI-ACP Exam Prep (2024) dùng **cả hai** (Kanban Guide của Vacanti & Coleman cho workflow, SLE, WIP; Kanban Method của Anderson cho general practices) |
| Tên sản phẩm Claude | Giữ tiếng Anh, giải nghĩa theo tài liệu Anthropic |
| Jira | Giữ tiếng Anh: Jira chưa có giao diện tiếng Việt ([Atlassian](https://support.atlassian.com/atlassian-account/docs/manage-your-language-preferences/), kiểm 30/11/2026) |

Hai chuẩn lệch nhau thì ghi cả hai trong `standard` và nói rõ trong `definition_vi`.

## Dùng với trợ lý AI

Kết quả thử 30/11/2026 (dán link raw của `pm-agile.csv`, hỏi 3 thuật ngữ):

| AI | Kết quả |
|---|---|
| Claude (claude.ai, Opus 5.5) | Đọc được, đúng cả 3 |
| ChatGPT (chatgpt.com, chế độ Medium) | Đọc được, đúng cả 3, ghi cả số dòng |
| Gemini (gemini.google.com, chế độ Hydrogen) | Nói không mở được link, đề nghị dán nội dung hoặc tải file lên |

Thử bằng link: mỗi AI mới thử **1 cấu hình** (model + chế độ ghi trong bảng) → chưa kết luận cho cả ChatGPT hay Gemini; lần thử sau sẽ thử nhiều model/mức suy nghĩ và đo thời gian.

Gemini, **tải file `pm-agile.csv` vào chat** (30/11/2026, gemini.google.com, cùng 3 thuật ngữ, câu hỏi "chỉ dựa vào file"; file được đưa vào bằng sự kiện dán (paste) do script tạo trong trình duyệt, không bấm nút tải lên):

| Cấu hình | Kết quả |
|---|---|
| 4 Hydrogen, mức tư duy Thấp (mức đọc được ngay sau lần thử, suy ra là mức lúc thử) | 1/1 lần đúng cả 3 (kể cả ô `vi` trống), ~8 giây, có chạy code đọc file |
| 4 Neon, mức tư duy Cao (lần 1) | Sau ~5 phút trả lời "không thể giúp việc đó" |
| 4 Neon, mức tư duy Cao (lần 2) | Sau ~5 phút không có câu trả lời, chat không được lưu |

→ Mẫu nhỏ (n=1 và n=2): chế độ nhanh đọc đúng file; Neon · Cao 2/2 lần thất bại, chưa rõ do model, mức tư duy hay cách đưa file vào. Gem (gắn file làm Knowledge) chưa thử.

Câu gợi ý dán vào chỉ dẫn (Claude: Instructions hoặc project instructions; ChatGPT: Custom instructions hoặc Project). Gemini không mở được link: tải các file CSV lên chat thay cho link (mới thử 1 lần ở chế độ nhanh, file đưa vào bằng script; gắn vào Gem: chưa thử):

```
Khi dùng thuật ngữ thuộc Claude & công cụ AI, AI chung, quản lý dự án & Agile, Jira & phát triển phần mềm: tra https://github.com/manhcuongdtbk/glossary-en-vi (file CSV, đọc bản raw). keep_en = yes thì giữ tiếng Anh; ngược lại dùng cột vi. Lần đầu dùng một thuật ngữ thì giải nghĩa ngắn theo definition_vi. Thuật ngữ chưa có trong repo thì nói rõ là tạm dịch.
```

## Bản dịch PMI Lexicon (file riêng)

[pmi-lexicon-vi.csv](pmi-lexicon-vi.csv): **bản dịch tiếng Việt không chính thức** định nghĩa của 15 thuật ngữ trong PMI Lexicon of Project Management Terms v5.0 (© Project Management Institute). PMI không duyệt bản dịch này; file **không thuộc** giấy phép CC BY của repo. Chủ repo quyết định đăng (30/11/2026) dù điều khoản Lexicon chỉ cấp quyền dùng cá nhân; nếu PMI yêu cầu, file sẽ được gỡ khỏi nhánh main (lịch sử commit và bản fork có thể vẫn còn). Nguyên văn: tra Lexicon v5.0 theo tên mục.

## Bản quyền nguồn

Repo chỉ dùng tên thuật ngữ và tự viết lại phần giải nghĩa (trừ file pmi-lexicon-vi.csv). PMI Lexicon v5.0 chỉ cấp quyền dùng cá nhân, cấm chép, sửa, phân phối; muốn đăng lại phải được PMI cho phép bằng văn bản; cấm dùng để huấn luyện AI. Vì vậy dòng nguồn PMI không chép định nghĩa: giải nghĩa viết theo cách riêng (ví dụ, cấu trúc câu khác) rồi đối chiếu ý với Lexicon v5.0 (30/11/2026). Muốn đọc nguyên văn: tra Lexicon theo tên mục. Repo là tài liệu tra cứu cho người và AI đọc khi trả lời, không dùng để huấn luyện AI. Scrum Guide (CC BY-SA 4.0) và Kanban Guide được ghi nguồn ở từng dòng. Trang Kanban Guide tự ghi 2 giấy phép (mục License: CC BY 4.0; mục Conventions: CC BY-SA 4.0) nên coi như CC BY-SA. Repo chỉ diễn đạt lại ý, không chép hay chuyển thể nguyên văn các tài liệu này, nên phần của repo vẫn dùng CC BY 4.0.

Nội dung repo (trừ pmi-lexicon-vi.csv): [CC BY 4.0](LICENSE) — dùng lại, sửa tự do, chỉ cần ghi nguồn.
