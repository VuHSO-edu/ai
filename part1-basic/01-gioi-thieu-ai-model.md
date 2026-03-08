# Giới thiệu AI Model & Các Khái niệm Quan trọng

> Hiểu nhanh về AI Model và các khái niệm cốt lõi khi làm việc với AI coding tools.

---

## 1. AI Model là gì?

**AI Model** (cụ thể là Large Language Model - LLM) là một mô hình ngôn ngữ lớn được huấn luyện trên lượng dữ liệu khổng lồ. Khi bạn sử dụng AI coding tools như Claude Code hay Antigravity, bạn đang tương tác với một LLM.

### Cách hoạt động ở mức high-level:

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Input (Bạn) │───▶│   AI Model   │───▶│    Output    │
│              │    │              │    │              │
│ • Prompt     │    │ • Phân tích  │    │ • Code       │
│ • Code       │    │ • Suy luận   │    │ • Giải thích │
│ • File       │    │ • Tạo sinh   │    │ • Plan       │
│ • Hình ảnh   │    │              │    │ • Lệnh       │
└──────────────┘    └──────────────┘    └──────────────┘
```

**Điểm quan trọng cần nhớ:**
- AI **không phải** search engine — nó suy luận và tạo sinh nội dung mới
- AI có **context window** (cửa sổ ghi nhớ) giới hạn — không thể nhớ vô hạn - ([Context Window](../part2-advanced/01-context-window.md))
- AI hoạt động tốt nhất khi được cung cấp **context rõ ràng và cụ thể**

---

## 2. Các Khái niệm Quan trọng

### 🪟 Context Window

**Lượng thông tin mà AI có thể "nhìn thấy"** tại một thời điểm, đo bằng tokens. Đây là "bộ nhớ làm việc" (working memory) của AI — khi context đầy, chất lượng output giảm đáng kể.

**Tại sao quan trọng:**
- Context **có giới hạn** — không thể nhồi vô hạn thông tin
- Context **đầy = chất lượng giảm** — AI bắt đầu "quên" và sai nhiều hơn
- Cần **quản lý chủ động** — compact, chia nhỏ task, clear giữa các task

> **Deep dive:** Xem chi tiết tại [Context Window & Ảnh hưởng đến Kết quả](../part2-advanced/01-context-window.md) — bao gồm chiến lược quản lý context, "Lost in the Middle" problem, và cách viết memory file hiệu quả.

---

### 🧠 Skills and Commands

Đây là **kiến thức và workflow on-demand** mà AI có thể load khi cần. Chúng gần giống nhau về mục đích (đều là workflow được định nghĩa sẵn để AI làm theo), nhưng khác nhau về cách gọi và lưu trữ.

**Skills:**
- Hoạt động giống như Rules, nhưng **bị giới hạn trong một số scopes và workflows cụ thể**.
- Được load **on-demand** — AI tự quyết định load skill nào phù hợp, không chiếm context liên tục.
- Dùng cho các quy trình dài, tái sử dụng (VD: deploy process, test-driven development, code reviews).
- **Lưu trữ:** `~/.claude/skills/` hoặc `.claude/skills/` trong project.

**Commands:**
- Là Skills nhưng được chạy thông qua **slash commands** (VD: `/plan`, `/compact`, `/refactor-clean`).
- Được dùng như "shorthand prompts" để trigger ngay một workflow định sẵn mà không cần AI tự quyết định load.
- **Lưu trữ:** `~/.claude/commands/`.

> **Khi nào dùng:** Khi có một quy trình làm việc/chuỗi hành động cần áp dụng lặp lại nhiều lần. Dùng **Skills** để AI tự động áp dụng (Auto-discovery) hoặc **Command** để ép AI thực hiện ngay lập tức (Manual invoke).

---

### ⚡ Hooks

**Script chạy tự động** (trigger-based automations) dựa trên các sự kiện cụ thể. Không giống như Skills do AI quyết định khi nào dùng, Hooks do hệ thống tự kích hoạt.

**Các loại Hooks phổ biến:**
- **PreToolUse** - Chạy trước khi một tool được sử dụng (dùng để validate, nhắc nhở). VD: nhắc nhở dùng `tmux` trước khi chạy lệnh `npm install` tốn thời gian.
- **PostToolUse** - Chạy sau khi dùng tool xong (dùng để format, feedback loops).
- **UserPromptSubmit** - Chạy khi user vừa gửi tin nhắn.

> **Khi nào dùng:** Khi có hành động PHẢI xảy ra tự động gắn liền với system events, không phụ thuộc vào phán đoán của AI.

---

### 🤖 Agent / Subagent

**Context thực thi độc lập** — AI "chia" việc cho các agents con có scope bị giới hạn. Chúng có thể chạy ngầm (background) hoặc chạy chính (foreground), giúp tiết kiệm context cho agent chính (Orchestrator).

```
┌─────────────────────────────────────────┐
│           Orchestrator (bạn chat)       │
│                                         │
│  ┌──────────┐  ┌──────────┐            │
│  │ Subagent │  │ Subagent │            │
│  │    A     │  │    B     │            │
│  │(research)│  │(implement)│           │
│  └──────────┘  └──────────┘            │
│                                         │
│  Mỗi subagent có context riêng biệt   │
│  → không chiếm context của orchestrator│
└─────────────────────────────────────────┘
```

**Đặc điểm:**
- **Isolated context** — subagent có context window hoàn toàn riêng biệt.
- Subagents hoạt động rất hiệu quả khi kết hợp với **Skills** — một subagent có thể được giao một công việc đặc thù bằng cách cung cấp cho nó một quyền và vài skills cụ thể.

> **Khi nào dùng:** Task phức tạp cần nghiên cứu rộng, multi-step pipeline mà không muốn làm nhiễu context của phiên đang chat (VD: investigate bug, review code, research codebase).

---

### 📏 Rules and Memory

Đây là "bộ nhớ dài hạn" và các "nguyên tắc cốt lõi" mà AI **LUÔN LUÔN PHẢI TUÂN THEO**.

**Memory (CLAUDE.md / AGENTS.md):**
- Là file gốc mô tả dự án (Overview, Tech Stack, Commands). AI sẽ đọc đầu tiên khi vào project.
- **Quan trọng:** Giữ file này **< 150 dòng**. Quá dài → AI sẽ bỏ qua phần quan trọng.

**Rules (`.claude/rules/*.md`):**
- Các file Markdown chứa best practices chuyên sâu hơn.
- Cấu trúc thư mục này giúp code base phân tách được các luật khác nhau (VD: `security.md`, `coding-style.md`, `testing.md`).
- Có tính **Path-scoping** — chỉ kích hoạt quy định dựa trên loại file hoặc thư mục đang mở (VD: rules cho `src/components/**`).

> **Khi nào dùng:** Mọi project đều nên có `CLAUDE.md`. Dùng Rules khi dự án lớn và có quy định riêng cho từ cụm chức năng. Giữ nội dung ngắn gọn.



### 🔌 MCP Servers (Model Context Protocol)

**Kết nối đến tool, database, API bên ngoài** — mở rộng khả năng của AI.

**Ví dụ:**
- Kết nối database để AI query trực tiếp
- Browser automation (Playwright)
- Tích hợp Jira, GitHub Issues
- Chrome DevTools để debug UI

> **Khi nào dùng:** Khi muốn AI tương tác với hệ thống bên ngoài (database, browser, API).

---

## 3. Bảng So sánh: Claude Code vs Antigravity

| Khái niệm | Claude Code | Antigravity (Gemini) |
|------------|-------------|---------------------|
| **Memory file** | `CLAUDE.md` | `AGENTS.md` |
| **Rules** | `.claude/rules/*.md` | `.agent/rules/` |
| **Skills** | `.claude/skills/`, `~/.claude/skills/` | `.agent/skills/` |
| **Slash Commands** | `.claude/commands/`, `~/.claude/commands/` | `.agent/workflows/` |
| **Subagent** | `.claude/agents/`, `~/.claude/agents/` | `.agent/agents/`, `~/.agent/agents/` |
| **Hooks** | `.claude/settings.json` | Chưa hỗ trợ trực tiếp |
| **MCP** | Hỗ trợ đầy đủ | Hỗ trợ đầy đủ |
| **Context management** | `/compact`, `/clear`, `/rewind` | Tự động compaction |
| **Build-in mode** | Plan mode (`/plan`) hoặc người dùng  | PLANNING → EXECUTION → VERIFICATION |

---

## Tiếp theo

👉 [Best Practices & Workflow chung](02-best-practices-workflow.md) — Tìm hiểu workflow 4 bước để làm việc hiệu quả với AI.
