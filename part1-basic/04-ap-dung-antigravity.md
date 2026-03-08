# Áp dụng Workflow với Antigravity

> Hướng dẫn cụ thể cách áp dụng [workflow 4 bước](02-best-practices-workflow.md) với Antigravity (Gemini).

---

## 1. Thiết lập Môi trường

### Cấu trúc thư mục project

```
your-project/
├── AGENTS.md                    # Memory file — AI đọc đầu tiên
├── .agent/
│   ├── rules/                   # Rules theo chủ đề
│   │   ├── coding-standards.md
│   │   └── testing.md
│   └── workflows/               # Workflow definitions
│       ├── deploy.md
│       └── review.md
└── ...
```

### Viết AGENTS.md hiệu quả

> ⚠️ **Giữ ngắn gọn, có cấu trúc.** Tương tự CLAUDE.md, đây là file AI đọc đầu tiên.

```markdown
# AGENTS.md

## Project Overview
[Mô tả ngắn project: mục đích, tech stack chính]

## Tech Stack
- Frontend: [framework, language]
- Backend: [framework, language]
- Database: [loại]

## Project Structure
[Mô tả ngắn cấu trúc thư mục chính]

## Conventions
- [Quy convention code]
- [Test conventions]

## Commands
- `npm run dev` — start dev server
- `npm run test` — run all tests
```

### Tạo Workflow files

Workflow là các file `.md` trong `.agent/workflows/` — mỗi file định nghĩa một quy trình cụ thể.

```yaml
# .agent/workflows/deploy.md
---
description: How to deploy the application to production
---

1. Run tests: `npm run test`
2. Build: `npm run build`
// turbo
3. Deploy: `npm run deploy`
```

> 💡 Annotation `// turbo` cho phép AI auto-run command đó mà không cần hỏi. `// turbo-all` áp dụng cho tất cả steps.

---

## 2. Áp dụng Workflow 4 Bước

Antigravity có hệ thống **Task Boundary** mapping trực tiếp vào workflow 4 bước:

```mermaid
graph LR
    A["1️⃣ Brainstorm & Spec<br/><i>PLANNING mode</i>"] --> B["2️⃣ Plan<br/><i>PLANNING mode</i>"]
    B --> C{"Review Plan<br/><i>notify_user</i>"}
    C -->|"✅ Approved"| D["3️⃣ Implement<br/><i>EXECUTION mode</i>"]
    C -->|"🔄 Adjust"| B
    D --> E{"4️⃣ Verify<br/><i>VERIFICATION mode</i>"}
    E -->|"✅ Pass"| F["Done ✅"]
    E -->|"❌ Fail"| D
```

### Bước 1: Brainstorm & Spec — PLANNING mode

Khi bạn đưa yêu cầu, Antigravity tự động vào PLANNING mode:

- Nghiên cứu codebase (đọc file, tìm kiếm code)
- Hỏi rõ ràng nếu cần
- Phân tích giải pháp

> ⚠️ **Lưu ý:** Antigravity thường có xu hướng từ yêu cầu của bạn đưa ra plan trực tiếp thay vì tạo ra các spec file, nên bạn cần review kỹ trước khi tiến hành implement. Hoặc sử dụng command/workflow để tạo ra bộ spec trước với các tính năng lớn hoặc bắt đầu một project mới.

**Ví dụ prompt:**
```
Tôi muốn thêm tính năng export báo cáo PDF.
Phân tích module reports hiện tại và đề xuất cách implement.
Hỏi tôi nếu cần làm rõ yêu cầu.
```

---

### Bước 2: Plan — implementation_plan.md

Antigravity tạo **artifact** `implementation_plan.md` chứa:
- Mô tả vấn đề và giải pháp
- Danh sách files cần tạo/sửa/xóa
- Các bước thực hiện chi tiết
- Verification plan

**Ví dụ output:**
```markdown
# Export PDF Feature

## Proposed Changes

### PDF Service
#### [NEW] pdf-generator.ts
- Class PDFGenerator với method generateReport()
- Sử dụng pdfkit library

#### [MODIFY] reports-controller.ts  
- Thêm endpoint POST /reports/export-pdf

## Verification Plan
- Unit tests cho PDFGenerator
- Integration test cho API endpoint
```

---

### ⚖️ Review Plan — notify_user

Antigravity dùng `notify_user` để gửi plan cho bạn review:
- Bạn nhận được file `implementation_plan.md` để review
- **Approve** → AI tiến hành implement
- **Comment/Reject** → AI điều chỉnh plan

> 💡 Bạn có thể comment trực tiếp lên implementation_plan.md để feedback cụ thể.

---

### Bước 3: Implement — EXECUTION mode

Sau khi plan được approve, Antigravity chuyển sang EXECUTION mode:

- Tạo `task.md` — checklist theo dõi tiến độ
- Code từng task theo plan
- Commit sau mỗi task
- Tự quản lý context (compact khi cần)

**Task.md ví dụ:**
```markdown
## Tasks
- [x] Install pdfkit dependency
- [x] Create PDFGenerator service
- [/] Add export endpoint to controller  ← đang làm
- [ ] Write integration tests
- [ ] Update API documentation
```

---

### Bước 4: Verify — VERIFICATION mode

Antigravity chuyển sang VERIFICATION mode:
- Chạy test suite
- Review code so với spec
- Tạo `walkthrough.md` — tổng kết thay đổi

**Nếu verify fail → tự quay lại EXECUTION** để sửa.

**Walkthrough.md ví dụ:**
```markdown
# Walkthrough: Export PDF Feature

## Changes Made
- Created PDFGenerator service (src/services/pdf-generator.ts)
- Added export endpoint (src/controllers/reports.ts)
- Added 5 unit tests, 2 integration tests

## Test Results
- All 7 tests passing ✅
- Coverage: 94%
```

---

## 3. Các Tính năng Đặc biệt

### 📋 Artifact System

| Artifact | Giai đoạn | Mục đích |
|----------|----------|---------|
| `implementation_plan.md` | Planning | Plan chi tiết, user review |
| `task.md` | Execution | Checklist theo dõi tiến độ |
| `walkthrough.md` | Verification | Tổng kết kết quả |

### 🌐 Browser Subagent

Antigravity có thể mở browser để:
- Test UI trực tiếp
- Chụp screenshot
- Kiểm tra responsive design
- Record video test flows

### 🧠 Knowledge Items (KI)

**Persistent context qua các conversation:**
- AI tự tổng hợp kiến thức từ conversation cũ
- Kiến thức được lưu vào Knowledge Items
- Conversation mới → AI tham khảo KI để không lặp lại research

### 🔄 Workflow Files

Tạo workflow cho quy trình lặp lại (`.agent/workflows/`):

```yaml
# .agent/workflows/feature.md
---
description: Standard feature development workflow
---

1. Create feature branch from main
// turbo
2. Run existing tests to ensure clean baseline
3. Implement feature following TDD
4. Run full test suite
// turbo
5. Create PR with description
```

---

## 4. Tips & Tricks

### 📝 Comment trên Artifacts
- Comment trực tiếp lên `implementation_plan.md` để feedback
- Highlight text cụ thể + comment → AI hiểu chính xác cần sửa gì

### ⚡ Turbo Annotation
- `// turbo` trước một step → auto-run command đó
- `// turbo-all` trong workflow → auto-run TẤT CẢ commands

### 🔍 Knowledge Discovery
- AI tự tìm kiếm conversation history khi cần context
- Nhắc AI tham khảo conversation trước: `"Refer to our previous discussion about..."`

### 🎯 Prompt Tips
- Mô tả **kết quả mong muốn** thay vì chi tiết cách làm
- Cung cấp **ví dụ cụ thể** khi có thể
- Dùng **file reference** thay vì paste code

---

## So sánh nhanh: Claude Code vs Antigravity

| Workflow step | Claude Code | Antigravity |
|---------------|-------------|-------------|
| Brainstorm | `/plan` mode + `@path` | PLANNING mode, auto-research |
| Plan | AI tạo plan trong chat | `implementation_plan.md` artifact |
| Review | Đọc plan trong chat, approve | Comment trên artifact file |
| Implement | Code trực tiếp, `/compact` manual | EXECUTION mode, `task.md` tracking |
| Verify | Chạy test trong terminal | VERIFICATION mode, `walkthrough.md` |
| Context mgmt | `/clear`, `/compact`, `/rewind` | Auto-managed, Knowledge Items |

---

## Tiếp theo

- 👉 [Context Window & Ảnh hưởng](../part2-advanced/01-context-window.md) — hiểu sâu về context window
- 👉 [Cơ chế load Skill, Rules, Agent](../part2-advanced/02-skill-rules-agent-loading.md) — tối ưu hóa cấu hình project
