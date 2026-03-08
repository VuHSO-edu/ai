# Context Window & Ảnh hưởng đến Kết quả

> Deep dive vào cách context window hoạt động và chiến lược quản lý để tối ưu chất lượng output từ AI.

---

## 1. Context Window là gì?

**Context Window** là lượng thông tin (đo bằng **tokens**) mà AI model có thể "nhìn thấy" tại một thời điểm. Đây là "bộ nhớ làm việc" (working memory) của AI.

### Token là gì?

```
"Hello, world!" = 3 tokens (xấp xỉ)
1 từ tiếng Anh ≈ 1-1.5 tokens
1 từ tiếng Việt ≈ 2-4 tokens (do Unicode)
1 dòng code ≈ 5-15 tokens
```

### Kích thước Context Window

| Model | Context Window | Tương đương |
|-------|---------------|-------------|
| Claude 3.5 Sonnet | 200K tokens | ~150,000 từ tiếng Anh |
| Claude 4 Sonnet | 200K tokens | ~150,000 từ tiếng Anh |
| Gemini 2.5 Pro | 1M tokens | ~750,000 từ tiếng Anh |

> 💡 Tuy context lớn nhưng **không phải lúc nào dùng hết context cũng tốt**. Chất lượng output giảm khi context quá đầy.

---

## 2. Ảnh hưởng đến Kết quả

### 📉 Context đầy = Chất lượng giảm

```mermaid
graph LR
    subgraph "Context Window"
        A["0-30%<br/>🟢 Tốt nhất"] --> B["30-50%<br/>🟡 Vẫn tốt"]
        B --> C["50-70%<br/>🟠 Bắt đầu giảm"]
        C --> D["70-100%<br/>🔴 Kém"]
    end
```

| Mức sử dụng | Chất lượng | Khuyến nghị |
|-------------|-----------|-------------|
| **0-30%** | 🟢 Tốt nhất | Ideal cho task phức tạp |
| **30-50%** | 🟡 Tốt | Nên compact trước khi task mới |
| **50-70%** | 🟠 Bắt đầu giảm | **COMPACT NGAY** |
| **70-100%** | 🔴 Kém | Quá trễ, nên `/clear` và bắt đầu lại |

### 🫥 "Lost in the Middle" Problem

AI có xu hướng **chú ý nhiều hơn đến thông tin ở đầu và cuối** context, trong khi thông tin ở giữa bị "lờ đi".

```
┌─────────────────────────────────────────────────┐
│  ĐẦU CONTEXT              │  CUỐI CONTEXT       │
│  🟢 Chú ý cao             │  🟢 Chú ý cao      │
│                            │                      │
│        GIỮA CONTEXT                               │
│        🔴 Dễ bị bỏ qua                           │
└─────────────────────────────────────────────────┘
```

**Hệ quả thực tế:**
- Rules quan trọng đặt ở giữa CLAUDE.md → AI có thể bỏ qua
- Conversation dài → thông tin ban đầu bị "quên"
- File đọc ở giữa session → ít được ưu tiên

### 🔄 Auto-Compaction: Chuyện gì xảy ra?

Khi context đạt giới hạn, AI tự động **compact** (nén):

1. AI tóm tắt conversation thành bản ngắn gọn
2. Thông tin chi tiết bị mất, chỉ giữ summary
3. **Rủi ro:** AI có thể quên chi tiết quan trọng

```
TRƯỚC COMPACT (100% context):
- Chi tiết task 1: thay đổi file A dòng 42...
- Chi tiết task 2: thêm function B vào file C...
- Chi tiết task 3: fix bug tại endpoint /api/...

SAU COMPACT (~30% context):
- Đã hoàn thành 3 tasks liên quan đến features X, Y, Z
- (Chi tiết cụ thể bị mất!)
```

---

## 3. Chiến lược Quản lý Context

### Strategy 1: Compact chủ động tại 50%

**Đừng đợi auto-compact.** Compact thủ công khi đạt ~50% để kiểm soát thông tin được giữ lại.

```bash
# Claude Code
/compact Focus on the OAuth implementation changes and test results

# Hoặc compact từ một point cụ thể
# Esc + Esc → chọn checkpoint → Summarize from here
```

> 💡 Với Antigravity, context được quản lý tự động nhưng bạn vẫn nên chia nhỏ task.

---

### Strategy 2: Chia nhỏ task

**Quy tắc: Mỗi task phải hoàn thành trong < 50% context.**

```
❌ SAI:
"Implement entire authentication system including login, register,
password reset, OAuth, 2FA, and session management"

✅ ĐÚNG:
Task 1: "Implement login endpoint with tests"
Task 2: "Implement register endpoint with tests"  
Task 3: "Implement password reset flow"
Task 4: "Add OAuth Google integration"
(mỗi task → commit → /clear nếu cần → task tiếp)
```

---

### Strategy 3: Subagent cho investigation

**Nghiên cứu/investigation** tốn nhiều context nhất. Dùng subagent để giữ context chính sạch.

```
# Claude Code
use subagents to investigate how our database migration
system works and what existing models we have

# Kết quả: subagent đọc hàng chục file,
# chỉ trả về summary → context chính không bị ảnh hưởng
```

---

### Strategy 4: Progressive Disclosure

**Chỉ load thông tin khi cần**, không dump tất cả vào đầu.

```
❌ SAI (paste hết 10 file vào context):
"Here is file1.ts, file2.ts, file3.ts... Now implement feature X"

✅ ĐÚNG (để AI tự tìm):
"Read @src/auth/login.ts to understand current auth flow.
Then implement Google OAuth."
```

---

### Strategy 5: /clear giữa các task

Mỗi task không liên quan → **clear context hoàn toàn** trước khi bắt đầu.

```bash
# Hoàn thành task A (auth feature)
/clear

# Bắt đầu task B (UI redesign) — context sạch 100%
```

---

## 4. Context Engineering: Viết Memory File hiệu quả

### CLAUDE.md / AGENTS.md

**Nguyên tắc:**
- Giữ **< 150 dòng**
- Đặt thông tin quan trọng nhất ở **đầu file** (tránh "lost in the middle")
- Nếu AI đã làm đúng mà không cần instruction → xóa instruction đó
- Chuyển quy tắc automatic thành **hooks** thay vì rules

### Cấu trúc thông tin hiệu quả

```markdown
# CLAUDE.md

## CRITICAL (đọc đầu tiên!)
[Thông tin quan trọng nhất — AI chú ý cao ở đầu file]

## Project Context
[Mô tả project ngắn gọn]

## Commands
[Lệnh thường dùng]

## Conventions
[Quy ước code — chỉ những gì AI CHƯA biết]
```

### Quy tắc compact trong memory file

```markdown
## Compaction Instructions
When compacting, always preserve:
- Full list of modified files
- Test commands and results
- Current task progress
- Key decisions made
```

---

## 5. Monorepo Strategies

Trong monorepo, CLAUDE.md/AGENTS.md được load theo hierarchy:

```
monorepo/
├── CLAUDE.md                    # 1. Root — load đầu tiên
├── packages/
│   ├── frontend/
│   │   └── CLAUDE.md            # 2. Load thêm khi ở trong frontend/
│   ├── backend/
│   │   └── CLAUDE.md            # 2. Load thêm khi ở trong backend/
│   └── shared/
│       └── CLAUDE.md            # 2. Load thêm khi ở trong shared/
```

**Best practice:**
- Root CLAUDE.md: chung cho toàn project (tech stack, conventions chung)
- Package CLAUDE.md: cụ thể cho package (framework-specific rules, commands)

---

## Tiếp theo

👉 [Cơ chế load Skill, Rules, Agent](02-skill-rules-agent-loading.md) — hiểu cách AI load và ưu tiên các cấu hình.
