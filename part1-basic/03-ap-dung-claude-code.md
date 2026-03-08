# Áp dụng Workflow với Claude Code

> Hướng dẫn cụ thể cách áp dụng [workflow 4 bước](02-best-practices-workflow.md) với Claude Code.

---

## 1. Thiết lập Môi trường

### Cấu trúc thư mục project

```
your-project/
├── CLAUDE.md                    # Memory file — AI đọc đầu tiên
├── .claude/
│   ├── rules/                   # Rules theo chủ đề
│   │   ├── coding-standards.md
│   │   ├── frontend.md
│   │   └── testing.md
│   ├── skills/                  # Skills tái sử dụng
│   │   ├── deploy/
│   │   │   └── SKILL.md
│   │   └── code-review/
│   │       └── SKILL.md
│   └── settings.json            # Project settings
└── ...
```

### Viết CLAUDE.md hiệu quả

> ⚠️ **Giữ < 150 dòng.** Quá dài → AI bỏ qua phần quan trọng.

**Nội dung nên có:**

```markdown
# CLAUDE.md

## Project Overview
[Mô tả ngắn project: mục đích, tech stack chính]

## Tech Stack
- Frontend: [framework, language]
- Backend: [framework, language]
- Database: [loại]

## Project Structure
[Mô tả ngắn cấu trúc thư mục chính]

## Conventions
- [Quy convention code: naming, style]
- [Test conventions]

## Commands
- `npm run dev` — start dev server
- `npm run test` — run all tests
- `npm run build` — production build

## Important Notes
- [Lưu ý quan trọng AI cần biết]
```

### Cấu hình Permissions

```bash
# Mở cấu hình
/config

# Chọn chế độ permission phù hợp:
# - "ask" (mặc định) — hỏi trước mỗi action
# - "auto" — tự động approve (cẩn thận!)
```

---

## 2. Áp dụng Workflow 4 Bước

### Bước 1: Brainstorm & Spec — Dùng `/plan` mode

```bash
# Bật plan mode
/plan

# Hoặc dùng Ctrl+G để toggle
```

**Ví dụ prompt trong plan mode:**
```
Tôi muốn thêm tính năng export báo cáo PDF.
Read @src/reports để hiểu module reports hiện tại.
Read @src/templates để biết các template đang có.
Đề xuất cách implement và hỏi tôi nếu cần làm rõ.
```

**Tips:**
- Dùng `@path` để reference file — AI đọc file trước khi trả lời
- Paste screenshot trực tiếp nếu cần mô tả UI
- Để AI hỏi lại để làm rõ yêu cầu — **đừng viết prompt quá dài**

---

### Bước 2: Plan & Break Down

**Ví dụ prompt:**
```
Tạo plan chi tiết để implement export PDF.
Chia thành các task nhỏ (2-5 phút mỗi task).
Mỗi task ghi rõ:
1. File nào cần sửa/tạo
2. Thay đổi cụ thể
3. Cách verify thành công
```

**AI sẽ trả về plan dạng:**
```
Task 1: Cài đặt thư viện PDF
  - File: package.json
  - Action: npm install pdfkit
  - Verify: import thành công trong test file

Task 2: Tạo PDF generator service
  - File: src/services/pdf-generator.ts (NEW)
  - Action: class PDFGenerator với method generateReport()
  - Verify: unit test pass

...
```

---

### ⚖️ Review Plan

- Đọc kỹ plan AI tạo
- Điều chỉnh nếu cần: thêm/bớt task, thay đổi approach
- Xác nhận plan OK → tiến hành implement

```
Plan looks good. Proceed with implementation starting from Task 1.
```

---

### Bước 3: Implement

```
Implement Task 1: Cài đặt thư viện PDF.
Viết test trước, sau đó implement.
Chạy test và fix nếu lỗi.
Commit khi task pass.
```

**Quản lý context trong quá trình implement:**

```bash
# Kiểm tra context usage
/cost

# Compact khi đạt ~50%
/compact Focus on PDF export implementation

# Clear nếu chuyển sang task không liên quan
/clear
```

**Tips quan trọng:**
- Implement **từng task một**, không làm nhiều task cùng lúc
- **Commit ngay** sau mỗi task thành công
- Nếu task quá phức tạp, yêu cầu AI dùng subagent:

```
Use subagents to investigate how our template system works
before implementing the PDF template integration.
```

---

### Bước 4: Verify

```
Chạy full test suite: npm run test
Review lại toàn bộ changes so với spec ban đầu.
Kiểm tra edge cases.
```

**Nếu fail → quay lại Implement:**
```
Test XYZ fail. Fix the issue in src/services/pdf-generator.ts
and re-run tests.
```

---

## 3. Các Lệnh Hữu ích

### Session Management

| Lệnh | Chức năng | Khi nào dùng |
|-------|----------|-------------|
| `/plan` | Chuyển sang plan mode | Bắt đầu brainstorm/planning |
| `/compact` | Nén context | Context đạt ~50% |
| `/compact <focus>` | Nén có định hướng | Giữ lại thông tin quan trọng |
| `/clear` | Reset context hoàn toàn | Chuyển sang task mới |
| `/cost` | Xem context usage | Kiểm tra context còn bao nhiêu |

### Debugging

| Lệnh | Chức năng | Khi nào dùng |
|-------|----------|-------------|
| `/doctor` | Kiểm tra cấu hình | Setup ban đầu hoặc gặp lỗi |
| `Esc` | Dừng AI mid-action | AI đi sai hướng |
| `Esc + Esc` hoặc `/rewind` | Quay lại checkpoint | Undo changes |
| `--continue` | Resume conversation | Tiếp tục conversation trước |
| `--resume` | Chọn conversation cũ | Quay lại conversation cụ thể |

### Configuration

| Lệnh | Chức năng |
|-------|----------|
| `/config` | Mở settings |
| `/memory` | Quản lý CLAUDE.md |
| `/model` | Đổi model |
| `/rename` | Đổi tên conversation |

---

## 4. Tips & Tricks

### 🎤 Voice Prompting
- Sử dụng **Wispr Flow** cho voice prompting — nhanh hơn 10x so với gõ
- Đặc biệt hữu ích khi brainstorm

### 💻 Terminal
- Dùng **iTerm** thay vì IDE terminal — tránh crash khi session dài
- Sử dụng git worktrees cho phát triển song song:
```bash
# Tạo worktree cho feature mới
git worktree add ../feature-oauth feature/oauth
cd ../feature-oauth
claude  # Mở Claude Code trong worktree
```

### 🌐 Browser Automation
- Cài **Claude in Chrome** extension để AI thấy browser console
- Sử dụng MCP (Playwright, Chrome DevTools) cho browser testing

### 📊 Background Tasks
- Chạy server/log dưới background để AI theo dõi:
```
Run the dev server as a background process so you can see the logs
while implementing changes.
```

---

## Tiếp theo

- 👉 [Áp dụng với Antigravity](04-ap-dung-antigravity.md) — nếu bạn cũng dùng Antigravity
- 👉 [Context Window & Ảnh hưởng](../part2-advanced/01-context-window.md) — deep dive vào context management
