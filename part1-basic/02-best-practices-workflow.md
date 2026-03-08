# Best Practices & Workflow Chung

> Workflow và best practices áp dụng cho **mọi AI coding tool** — không phụ thuộc vào Claude Code hay Antigravity.

---

## 1. Nguyên tắc Cốt lõi

| # | Nguyên tắc | Tại sao? |
|---|-----------|----------|
| 1 | **Brainstorm trước, code sau** | AI code tốt hơn khi hiểu rõ yêu cầu. Nhảy vào code ngay → kết quả kém |
| 2 | **Chia nhỏ task** | Mỗi subtask < 50% context window. Task lớn → AI mất focus |
| 3 | **Commit thường xuyên** | Hoàn thành 1 task → commit ngay. Dễ rollback nếu AI làm sai |
| 4 | **Compact tại 50%** | Đừng đợi auto-compact. Chủ động compact tại 50% context để giữ chất lượng |
| 5 | **TDD: RED → GREEN → REFACTOR** | Viết test trước → code cho pass → refactor. AI tuân thủ TDD tốt khi được yêu cầu |
| 6 | **Verify mọi output** | Đừng tin AI 100%. Luôn verify bằng test, script, hoặc screenshot |

---

## 2. Workflow 4 Bước

> [!TIP]
> **Không phải lúc nào cũng cần đủ 4 bước!** Tùy độ phức tạp, bạn có thể rút gọn workflow:
>
> | Độ phức tạp | Ví dụ | Flow |
> |-------------|-------|------|
> | 🟢 **Đơn giản** | Sửa typo, đổi tên biến, thêm comment | Implement → Verify |
> | 🟡 **Trung bình** | Thêm 1 endpoint, sửa bug có context rõ | Plan → Implement → Verify |
> | 🔴 **Phức tạp** | Refactor auth system, thiết kế feature mới | **Full 4 bước** |
>
> Các AI agent hiện đại (Antigravity) cũng tự động điều chỉnh: task đơn giản thì thực hiện trực tiếp, task phức tạp thì tạo plan chi tiết trước.

```mermaid
graph LR
    A["1️⃣ Brainstorm & Spec"] --> B["2️⃣ Plan"]
    B --> C{"Review Plan"}
    C -->|"✅ Approved"| D["3️⃣ Implement"]
    C -->|"🔄 Adjust"| B
    D --> E{"4️⃣ Verify"}
    E -->|"✅ Pass"| F["Done ✅"]
    E -->|"❌ Fail"| D
```

### Bước 1: Brainstorm & Spec

**Mục tiêu:** Hiểu rõ yêu cầu, khám phá giải pháp.

**Cách thực hiện:**
- Mô tả yêu cầu cho AI, **để AI hỏi lại** để làm rõ
- Cung cấp context: file liên quan, error log, screenshot
- Yêu cầu AI phân tích codebase trước khi bắt đầu
- Thảo luận về giải pháp thay thế

**Output:** Design document / Spec rõ ràng

**Ví dụ prompt:**
```
Tôi muốn thêm tính năng OAuth Google vào hệ thống auth hiện tại.
Hãy đọc /src/auth để hiểu cách chúng ta handle sessions.
Sau đó đề xuất cách implement và hỏi tôi nếu cần làm rõ gì.
```

---

### Bước 2: Plan

**Mục tiêu:** Chia nhỏ task, xác định file cần sửa, viết verification steps.

**Cách thực hiện:**
- Yêu cầu AI tạo plan chi tiết
- Mỗi task nhỏ: 2-5 phút, có file path cụ thể
- Mỗi task có verification step (cách kiểm tra thành công)
- Review plan trước khi implement

**Output:** Implementation plan với danh sách tasks

**Ví dụ prompt:**
```
Tạo plan implement OAuth Google. Chia thành các task nhỏ,
mỗi task ghi rõ:
1. File nào cần sửa/tạo
2. Thay đổi cụ thể gì
3. Cách verify task đó thành công
```

---

### ⚖️ Review Plan (checkpoint)

- **User/team review** plan trước khi implement
- Nếu plan chưa OK → điều chỉnh → quay lại Plan
- Phê duyệt → tiến hành Implement

> ⚠️ **Đừng bỏ qua bước này!** Plan review giúp phát hiện sớm hướng đi sai, tiết kiệm thời gian implement.

---

### Bước 3: Implement

**Mục tiêu:** Code từng task theo plan.

**Cách thực hiện:**
- Implement **từng task một** theo thứ tự plan, hoặc song song nếu có thể.
- Viết test trước (TDD) nếu có thể
- Commit sau mỗi task hoàn thành
- Compact khi context đạt 50%

**Output:** Working code + tests

**Ví dụ prompt:**
```
Implement task 1 từ plan: Tạo OAuth callback handler.
Viết test trước, sau đó implement cho test pass.
Chạy test suite và fix nếu có lỗi.
```

---

### Bước 4: Verify

**Mục tiêu:** Kiểm tra kết quả, đảm bảo đúng spec.

**Cách thực hiện:**
- Chạy toàn bộ test suite
- Kiểm tra spec compliance (có đúng yêu cầu ban đầu?)
- Review code quality
- **Nếu fail → quay lại Implement** để sửa

**Output:** Verified result, ready to deploy

**Ví dụ prompt:**
```
Chạy toàn bộ test suite. Review lại code đã implement
so với spec ban đầu. Báo cáo kết quả.
```

---

## 3. Best Practices

### 🎯 Context Engineering

| Practice | Mô tả |
|----------|-------|
| **CLAUDE.md / AGENTS.md < 150 dòng** | Quá dài → AI bỏ qua phần quan trọng. Pruning ruthlessly! |
| **Dùng `@path`** | Reference file trực tiếp thay vì copy-paste nội dung |
| **Paste hình ảnh** | Drag & drop screenshot, error UI trực tiếp vào prompt |
| **Cung cấp URL** | Documentation, API reference — để AI đọc tự lấy thông tin |
| **Pipe data** | `cat error.log \| claude` — gửi file trực tiếp vào AI |

### 🔧 Quản lý Session

| Practice | Mô tả |
|----------|-------|
| **`/clear` giữa các task** | Task không liên quan? Clear context trước khi bắt đầu task mới |
| **`/compact <focus>`** | Nén context có chọn lọc: `/compact Focus on API changes` |
| **Course-correct sớm** | Sai hướng? Dùng `Esc` dừng ngay, `/rewind` quay lại checkpoint |
| **Dùng subagent cho investigation** | Nghiên cứu rộng? Dùng subagent để không ô nhiễm context chính |
| **Commit often** | Hoàn thành task → commit ngay → dễ rollback |

### 🏗️ Tổ chức Project

| Practice | Mô tả |
|----------|-------|
| **Skill thay vì agent chung** | Viết skill cụ thể (deploy, review) thay vì agent "biết tất cả" |
| **Feature-specific subagent** | Subagent cho từng feature, không phải agent chung chung |
| **Git worktrees** | Phát triển song song nhiều feature trên các worktree riêng |
| **Debug có hệ thống** | 4-phase: reproduce → isolate → fix → verify |

---

## 4. Anti-Patterns cần tránh

> Tham khảo: [Official Failure Patterns](https://code.claude.com/docs/en/best-practices#avoid-common-failure-patterns)

| ❌ Anti-Pattern | Vấn đề | ✅ Cách fix |
|----------------|---------|------------|
| **Kitchen Sink Session** | Nhiều task không liên quan trong 1 session → context đầy rác | `/clear` giữa các task |
| **Over-Correction Loop** | Sửa đi sửa lại, AI càng lúc càng rối | Sau 2 lần fail → `/clear` → viết prompt tốt hơn |
| **Over-Specified CLAUDE.md** | File quá dài → AI bỏ qua rules quan trọng | Prune xuống < 150 dòng, chuyển quy tắc sang hooks |
| **Trust-then-Verify Gap** | Code trông OK nhưng thiếu edge cases | Luôn verify bằng test, script, screenshot |
| **Infinite Exploration** | AI đọc hàng trăm file → context cạn kiệt | Scope investigation hẹp, hoặc dùng subagent |

---

## Tiếp theo

Chọn tool bạn đang sử dụng:
- 👉 [Áp dụng với Claude Code](03-ap-dung-claude-code.md)
- 👉 [Áp dụng với Antigravity](04-ap-dung-antigravity.md)
- 👉 [Sử dụng AI thông qua Công cụ (Tools & Skills)](05-tiep-can-bang-cong-cu.md)
