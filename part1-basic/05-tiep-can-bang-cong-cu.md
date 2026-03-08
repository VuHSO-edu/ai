# Tiếp cận bằng Công cụ (AI Tooling Strategy)

> Workflow 4 bước là định hướng tư duy, nhưng để đảm bảo tính thực thi và giảm thiểu sai sót, chúng ta cần **đóng gói quy trình thành các công cụ (Skills/Commands/Rules)**.

---

## 1. Tại sao cần tiếp cận bằng Công cụ?

Việc để nhân sự tự do "chat" với AI tiềm ẩn nhiều rủi ro: prompt thiếu thông tin, AI "mất trí nhớ" do file quá dài, hoặc AI tự động sửa code ngoài phạm vi.

Chiến lược tiếp cận bằng công cụ mang lại các lợi ích sau:
1. **Giảm phụ thuộc vào "Prompt Engineer":** Nhân sự đặc biệt là Junior không cần phải biết cách viết prompt hoàn hảo, việc sử dụng công cụ sẽ giúp họ đi đúng hướng.
2. **Sử dụng đúng theo workflow:** Bắt buộc AI và kỹ sư đi theo đúng workflow 4 bước, tránh việc AI tự động thay đổi code ngoài phạm vi.
3. **Cơ chế đánh giá:** Không phó mặc 100% cho AI hay con người. Áp dụng quy trình: `AI Review` ➔ `Human Review`.

Tiếp cận theo hướng xây dựng các công cụ (skill/command/rules/agents) theo hướng đơn lẻ tạm gọi là **AI Tooling Component(ATC)** dựa trên 4 bước trong workflow. Việc sử dụng và điều phối(orchestration) trong quá trình phát triển chưa thực hiện tự động mà nhân sự sẽ dựa trên workflow trên và thực hiện.

Sau đó sẽ ghép nối các ATC vào các luồng(pipeline) lớn hơn. Ví dụ:
/new-feature
```mermaid
flowchart  TD
    subgraph Spec ["Brainstorm / Spec"]
        A[brainstorming]
    end
    subgraph Plan ["Plan"]
        direction TB
        B[plan-generator]
        C[plan-reviewer]
        B-->C
    end
    subgraph Implement ["Implement"]
        direction LR
        D[test-generator]
        E[code-generator]
        D~~~E
    end
    subgraph Verify ["Verify"]
        direction LR
        F[code-reviewer]
        G[security-reviewer]
        H[spec-verifier]
        F~~~G~~~H
    end

    Spec --> Plan
    Plan --> Implement
    Implement --> Verify
```

---

## 2. Bộ Công cụ hỗ trợ Workflow 4 Bước

### Bước 1: Khởi tạo & Phân tích (Brainstorm & Spec)

Với quy trình phát triển không có AI, bước này thường do BA hoặc Tech Lead thực hiện. Với AI, chúng ta có thể tự động hóa phần lớn công việc này.
*Bắt buộc AI và kỹ sư làm rõ yêu cầu, phân tích bài toán trước khi động vào code.*

* **Công cụ:** Skill `/brainstorming` (áp dụng trong Claude Code / Antigravity).
* **Cơ chế hoạt động:** 
  * AI đóng vai trò như một kỹ sư có nhiều kinh nghiệm. Khi sử dụng skill này thay vì code ngay, AI sẽ thông qua trao đổi để làm rõ yêu cầu, ràng buộc, ngoại lệ (edge cases),... Việc này giúp giảm thiểu rủi ro AI hiểu sai yêu cầu cũng như giúp con người có cái nhìn toàn diện về bài toán.
* **Cơ chế Verify:**
  1. Sau khi AI đưa ra specs được yêu cầu AI Review lại specs (Optional).
  2. Sau khi AI review xong, con người sẽ đọc lại và chốt lại bản Spec cuối cùng trước khi chuyển sang Bước 2.

---

### Bước 2: Lập Kế hoạch (Plan)

ĐĐể làm việc hiệu quả với AI, chúng ta cần chia nhỏ task. Việc chia nhỏ task giúp AI tập trung vào từng phần cụ thể của bài toán, việc này giúp:
`
````
**Tối ưu hóa Context Window* Tránh việc vượt quá giới hạn bộ nhớ của AI khi phải xử lý quá nhiều file cùng lúc.
**Giảm nhiễu thông tin:* AI tập trung hoàn toàn vào logic của task hiện tại, không bị xao nhãng bởi các phần code không liên quan.
**Kiểm thử dễ dàng** việc chia nhỏ task còn giúp chúng ta dễ dàng kiểm tra và đánh giá kết quả.
````

* **Công cụ:** Skill `/writing-plans`
* **Cơ chế hoạt động:** 
  * Tiếp nhận bản Spec từ Bước 1. Output duy nhất của tool này là sinh ra một file Markdown (vd: `implementation_plan.md`) 
* **Cơ chế Verify (Review Plan):**
  1. Nhân sự đọc plan xem có đi lạc hướng kiến trúc dự án không.
  2. AI phân tích chéo kiểm tra dự báo rủi ro (lỗi dependency vòng, conflict file).
  3. Leader / Dev chốt (Approve) file plan.

---

### Bước 3: Thực thi (Implement)

Ở bước này, nhân sự được khuyến khích tự viết các script/rules/skills cho riêng mình (ví dụ: automation refactor, auto-test component) để trực tiếp thấy "pain points" và hiệu năng của AI.

Ví dụ:
- /seq-generator: Skill từ codebase tạo ra seq diagrams.
- /state-generator: Hiểu được luồng dữ liệu đi qua các trạng thái nào.
- /springboot-unittest-generator: Tạo unitest
- security-rules: Các rules bắt buộc phải tuân thủ như không ghi logs dữ liệu nhạy cảm, hardcode giá trị nhạy cảm trong code ...
- /security-scan: Skill tìm lỗi bảo mật trong phần thay đổi

Mô tả:
* **Công cụ mẫu:** Skill `/execute-plan`.
* **Cơ chế hoạt động:** 
  * Đọc `plan.md`. AI nhận chỉ thị thực hiện các task theo yêu cầu. Execute plan có thể sử dụng các công cụ khác để đi theo TDD, DDD hoặc phương án khác mà nhóm yêu thích và thấy phù hợp.
* **Cơ chế Verify(Review Code):**
  1. AI sinh ra Unit Test ban đầu để đảm bảo Test Fail (Đỏ) ứng với logic chưa có.
  2. AI Generate Code xong tự gọi lệnh chạy lại Unit Test. Nếu Fail, AI phải tự đọc Log tự sửa (AI Self-Review).
  3. Nếu Unit Test Pass (Xanh), AI dừng lại. 
  4. Nhân sự phải vào đọc và kiểm tra lại trước khi push và tạo merge.

---

### Bước 4: Kiểm tra (Verify)
*Đánh giá lại tính đúng đắn của ứng dụng sau một chuỗi rất nhiều thay đổi nhỏ lẻ từ Bước 3.*

* **Why:** AI có thể làm rất tốt từng task nhỏ (Bước 3), nhưng khi ghép lại với nhau có thể không đúng với yêu cầu ban đầu.
* **Cơ chế Verify:**
  * Chạy System Tests, Integration Tests, End-to-End Tests, và CI/CD Linter Pipeline.
  * *Chỉ khi hệ thống thực sự Pass 100%, vòng lặp Workflow mới chính thức kết thúc.*

---

### 📚 Bước Phụ Trợ (Tùy chọn): Tổng kết & Tài liệu hóa (Walkthrough)

Sau khi thực hiện xong các bước trên chúng ta đã hoàn thành một sản phẩm/tính năng. Việc tổng kết lại cách làm, các kiến thức là vô cùng quan trọng để lưu trữ kiến thức và giúp nhân sự có thể hiểu và nâng cao chuyên môn.
Luồng này cần hướng tới việc tự động chạy sau khi hoàn thành công việc. Ví dụ: Claude code hooks khi Session End, Antigravity thì đã tự động sinh ra Walkthough

* **Công cụ:** Skill `/generate-walkthrough`
* **Tại sao cần:** 
  * Giúp nhân sự có "giáo trình sống": Nhìn vào file walkthrough để học hỏi tư duy "Tại sao task này lại code như vậy?".
* **Cơ chế hoạt động:**
  * Khi kết thúc phiên (Yêu cầu nhân sự phải tách biệt các phiên chat khi làm việc với các công việc/tasks khác nhau)
  * Kích hoạt Tool đọc lại toàn bộ các thay đổi, chat session để tạo ra file tổng hợp.

---

## 🎯 Tổng kết

1. **Đồng bộ hóa công cụ:** Dù sử dụng Cursor, GitHub Copilot hay Claude Code, hãy cấu hình các **Slash Commands/Skills** tương ứng với 4 bước workflow để tạo tính nhất quán.
2. **Tech Lead:** Tập trung tối ưu hóa các công cụ ở **Bước 1 (Spec)** và **Bước 2 (Plan)**. Kiểm soát chặt chẽ đầu vào là cách tốt nhất để đảm bảo chất lượng đầu ra của AI.
3. **Developer:** Tuân thủ tuyệt đối kế hoạch ở Bước 1 & 2, đồng thời chủ động **sáng tạo các công cụ hỗ trợ** ở Bước 3 để tăng tốc độ thực thi cá nhân. 
4. **Human in the loop:** Công cụ AI là trợ thủ, nhưng con người là người chịu trách nhiệm cuối cùng cho chất lượng sản phẩm. (Tiến tới Human on the loop - con người giám sát và Human out of the loop - AI tiến hành tự động hoàn toàn các công việc)
