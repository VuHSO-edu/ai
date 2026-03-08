# 📘 Hướng dẫn Áp dụng AI vào Quy trình Phát triển Phần mềm

> Tài liệu hướng dẫn toàn diện cho developer muốn tận dụng AI coding tools (Claude Code, Antigravity) để nâng cao hiệu suất phát triển phần mềm. Được viết dưới sự trợ giúp của Antigravity theo workflow /spec -> /plan -> /impl -> /verify.

---

## 🎯 Đối tượng

- **Developer** muốn bắt đầu sử dụng AI trong công việc hàng ngày
- **Tech Lead / Senior Dev** muốn thiết lập quy trình AI cho team
- Không yêu cầu kiến thức AI chuyên sâu

---

## 📖 Mục lục

### Phần 1: Hướng dẫn Cơ bản
> *Dành cho đa số developer — ngắn gọn, tập trung vào cách áp dụng*

| # | Chủ đề | Mô tả |
|---|--------|-------|
| 1 | [Giới thiệu AI Model & Khái niệm](part1-basic/01-gioi-thieu-ai-model.md) | AI Model là gì? Các khái niệm quan trọng: Command, Skill, Agent, Rules, Memory |
| 2 | [Best Practices & Workflow](part1-basic/02-best-practices-workflow.md) | Workflow chung 4 bước, best practices, anti-patterns cần tránh |
| 3 | [Áp dụng với Claude Code](part1-basic/03-ap-dung-claude-code.md) | Hướng dẫn cụ thể sử dụng Claude Code theo workflow |
| 4 | [Áp dụng với Antigravity](part1-basic/04-ap-dung-antigravity.md) | Hướng dẫn cụ thể sử dụng Antigravity theo workflow |
| 5 | [Tiếp cận bằng Công cụ](part1-basic/05-tiep-can-bang-cong-cu.md) | AI Tooling Component (ATC), chiến lược xây dựng công cụ, orchestration workflow |

### Phần 2: Hướng dẫn Nâng cao
> *Deep dive cho developer muốn tối ưu hóa việc sử dụng AI*

| # | Chủ đề | Mô tả |
|---|--------|-------|
| 1 | [Context Window & Ảnh hưởng](part2-advanced/01-context-window.md) | Context window ảnh hưởng đến kết quả như thế nào? Chiến lược quản lý hiệu quả |
| 2 | [Cơ chế load Skill, Rules, Agent](part2-advanced/02-skill-rules-agent-loading.md) | Priority loading: User Space → Root Project → Subproject |

---

## 🔗 Tài liệu tham khảo

- [Claude Code Best Practices (Official)](https://code.claude.com/docs/en/best-practices)
- [claude-code-best-practice (Community)](https://github.com/shanraisshan/claude-code-best-practice)
- [Superpowers - Agentic Skills Framework](https://github.com/obra/superpowers)

---

## 🚀 Bắt đầu nhanh

Nếu bạn mới bắt đầu, hãy đọc theo thứ tự:
1. **5 phút** — [Giới thiệu AI Model & Khái niệm](part1-basic/01-gioi-thieu-ai-model.md)
2. **10 phút** — [Best Practices & Workflow](part1-basic/02-best-practices-workflow.md)
3. **5 phút** — Chọn tool bạn dùng: [Claude Code](part1-basic/03-ap-dung-claude-code.md) hoặc [Antigravity](part1-basic/04-ap-dung-antigravity.md)
