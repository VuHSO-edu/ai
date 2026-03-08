# Cơ chế Load Skill, Rules, Agent & Priority

> Deep dive vào cách AI coding tools load và ưu tiên Skills, Rules, Agents từ các cấp level khác nhau.

---

## 1. Hierarchy & Priority

AI coding tools load cấu hình theo **thứ tự ưu tiên** từ User Space → Root Project → Subproject. Cấu hình ở level thấp hơn **override** level cao hơn.

```mermaid
graph TB
    A["🔴 1. User Space (Highest Priority)<br/>~/.claude/ hoặc ~/.agent/<br/>Settings & rules cá nhân"] --> B["🟡 2. Root Project<br/>/project/.claude/ hoặc /project/.agent/<br/>CLAUDE.md, AGENTS.md, rules, skills"]
    B --> C["🟢 3. Subproject / Subdirectory<br/>/project/packages/api/.claude/<br/>Rules & skills cụ thể cho subproject"]
    
    style A fill:#ff6b6b,color:#fff
    style B fill:#ffd93d,color:#333
    style C fill:#6bcb77,color:#fff
```

### Ví dụ thực tế

```
~/.claude/                          # 1. User Space
├── settings.json                   # Settings cá nhân (model preference, etc.)
└── CLAUDE.md                       # Rules cá nhân (coding style)

/project/                           # 2. Root Project
├── CLAUDE.md                       # Project-level memory
├── .claude/
│   ├── rules/
│   │   ├── general.md              # Coding standards chung
│   │   └── api-design.md           # API design rules
│   └── skills/
│       └── deploy/SKILL.md         # Deploy workflow
│
├── packages/frontend/              # 3. Subproject
│   ├── CLAUDE.md                   # Frontend-specific context
│   └── .claude/
│       └── rules/
│           └── react-patterns.md   # React-specific rules
│
└── packages/backend/               # 3. Subproject
    ├── CLAUDE.md                   # Backend-specific context
    └── .claude/
        └── rules/
            └── api-patterns.md     # Backend-specific rules
```

### Merge Strategy

| Level | Khi xung đột | Ví dụ |
|-------|-------------|-------|
| User Space | **Override tất cả** | User thích tabs → override project dùng spaces |
| Root Project | Override subproject | Project coding standard |
| Subproject | Thấp nhất, bị override | Package-specific conventions |

> ⚠️ **Lưu ý:** Trong thực tế, User Space settings ít khi xung đột với project settings. Thường dùng để set personal preferences (model, editor, theme).

---

## 2. Cơ chế Load Skills

### Skill là gì trong context loading?

Skill là **kiến thức & workflow on-demand** — AI chỉ load khi cần, không chiếm sẵn context.

```mermaid
sequenceDiagram
    participant User
    participant AI as AI Agent
    participant Skills as Skills Library
    
    User->>AI: "Deploy to production"
    AI->>Skills: Tìm skill liên quan
    Skills-->>AI: Found: deploy/SKILL.md
    AI->>AI: Load SKILL.md vào context
    AI->>User: Thực hiện theo skill
    Note over AI: Sau khi xong,<br/>skill content rời context<br/>khi compact
```

### Cấu trúc Skill

```
.claude/skills/deploy/
├── SKILL.md              # Hướng dẫn chính (BẮT BUỘC)
│                          # Có frontmatter: name, description
├── scripts/
│   └── deploy.sh          # Script hỗ trợ
├── examples/
│   └── deploy-config.yaml # Ví dụ cấu hình
└── resources/
    └── checklist.md        # Tài liệu bổ sung
```

**SKILL.md format:**
```yaml
---
name: deploy
description: Deploy application to production environment
---

# Deploy Workflow

1. Run all tests
2. Build production bundle
3. Check environment variables
4. Deploy to staging
5. Verify staging
6. Deploy to production
7. Verify production
8. Tag release
```

### Auto-Discovery vs Manual Invoke

| Cách load | Mô tả | Ví dụ |
|-----------|-------|-------|
| **Auto-discovery** | AI tự tìm skill phù hợp dựa trên task | User nói "deploy" → AI tự tìm deploy skill |
| **Manual invoke** | User gọi trực tiếp | `/deploy` hoặc "use the deploy skill" |

### Path-Scoping

Skills có thể **chỉ áp dụng cho file/thư mục cụ thể** qua frontmatter:

```yaml
---
name: react-component
description: React component creation standards
globs:
  - "src/components/**"
  - "src/pages/**"
---

# React Component Standards
- Use functional components
- Use TypeScript
- Export default at bottom
```

> 💡 Skill này chỉ tự động trigger khi AI đang làm việc trong `src/components/` hoặc `src/pages/`.

---

## 3. Cơ chế Load Rules

### Rules vs Skills

| | Rules | Skills |
|---|-------|--------|
| **Khi load** | Luôn luôn (trong scope) | Chỉ khi cần |
| **Mục đích** | Quy tắc phải tuân theo | Workflow & kiến thức |
| **Format** | .md files nhỏ | SKILL.md + supporting files |
| **Context cost** | Luôn chiếm context | On-demand |

### Cấu trúc Rules

```
.claude/rules/
├── coding-standards.md     # Luôn áp dụng
├── frontend.md             # Chỉ khi làm frontend (có path-scoping)
├── backend.md              # Chỉ khi làm backend
└── testing.md              # Chỉ khi viết test
```

### Path-Scoping với Frontmatter

```yaml
# .claude/rules/frontend.md
---
globs:
  - "src/components/**"
  - "src/pages/**"
  - "*.tsx"
  - "*.jsx"
---

# Frontend Rules
- Sử dụng React functional components
- TypeScript strict mode
- Không dùng any
- CSS Modules cho styling
```

```yaml
# .claude/rules/backend.md
---
globs:
  - "src/api/**"
  - "src/services/**"
  - "*.controller.ts"
---

# Backend Rules
- RESTful API design
- Input validation với Zod
- Error handling middleware
- Logging mọi endpoint
```

### Merge Rules từ nhiều level

```mermaid
graph TB
    A["~/.claude/rules/personal.md<br/><i>Tabs, không semicolons</i>"] --> D["Merged Rules<br/>(applied to AI)"]
    B["/project/.claude/rules/general.md<br/><i>2-space indent, có semicolons</i>"] --> D
    C["/project/packages/api/.claude/rules/api.md<br/><i>RESTful conventions</i>"] --> D
    
    D --> E["Kết quả: User Space wins<br/>→ Tabs + không semicolons + RESTful"]
```

**Khi xung đột:**
- **User Space rule** override project rule
- **Project rule** override subproject rule
- Rules **không xung đột** được merge (tất cả đều áp dụng)

---

## 4. Cơ chế Load Agent / Subagent

### Agent Memory Layers

AI agent nhận memory từ nhiều nguồn, load theo thứ tự:

```
1. System Prompt (built-in)
   ↓
2. User Space Memory (~/.claude/CLAUDE.md)
   ↓
3. Root Project Memory (/project/CLAUDE.md hoặc AGENTS.md)
   ↓
4. Subproject Memory (/project/packages/api/CLAUDE.md)
   ↓
5. Rules (auto-loaded dựa trên file đang edit)
   ↓
6. Skills (on-demand khi cần)
   ↓
7. Conversation Context (prompt hiện tại + history)
```

### Subagent: Isolated Context

**Subagent có context riêng biệt**, không chia sẻ context với main agent.

```mermaid
graph TB
    subgraph Main["Main Agent Context"]
        M1["System Prompt"]
        M2["CLAUDE.md / AGENTS.md"]
        M3["Rules"]
        M4["Conversation History"]
    end
    
    subgraph Sub["Subagent Context (isolated)"]
        S1["System Prompt"]
        S2["CLAUDE.md / AGENTS.md"]
        S3["Task-specific instructions"]
        S4["Own file reads & actions"]
    end
    
    Main -->|"Giao task"| Sub
    Sub -->|"Chỉ trả summary"| Main
```

**Subagent vẫn load:**
- ✅ System prompt
- ✅ CLAUDE.md / AGENTS.md  
- ✅ Rules (trong scope)
- ❌ Conversation history của main agent
- ❌ Previous research của main agent

### Khi nào dùng gì?

> Tham khảo: [Claude Skills, Commands, Agents: toward a unified mission](https://dongliang.medium.com/claude-skills-commands-agents-toward-a-unified-mission-29b87e385729) & [Command + Skill + Subagent Architecture](https://github.com/shanraisshan/claude-code-best-practice?tab=readme-ov-file#command--skill--subagent-architecture)

#### Ba tầng kiến trúc: Interface → Logic → Capabilities

Command, Agent, và Skill không phải 3 thứ rời rạc — chúng tạo thành một **kiến trúc 3 tầng thống nhất**:

```mermaid
graph TB
    subgraph "🎯 Interface Layer"
        CMD["Command / Slash Command<br/><i>Entry point — user trigger</i>"]
    end
    
    subgraph "🧠 Logic Layer"
        AGT["Agent / Subagent<br/><i>Orchestration — suy luận & điều phối</i>"]
    end
    
    subgraph "⚙️ Capability Layer"
        SK1["Skill A<br/><i>Domain knowledge</i>"]
        SK2["Skill B<br/><i>Workflow steps</i>"]
        SK3["Skill C<br/><i>Tool integration</i>"]
    end
    
    CMD --> AGT
    AGT --> SK1
    AGT --> SK2
    AGT --> SK3
    
    style CMD fill:#4ecdc4,color:#fff
    style AGT fill:#ff6b6b,color:#fff
    style SK1 fill:#ffd93d,color:#333
    style SK2 fill:#ffd93d,color:#333
    style SK3 fill:#ffd93d,color:#333
```

| Tầng | Vai trò | Ví dụ |
|------|---------|-------|
| **Command** (Interface) | Điểm vào — user trigger một workflow | `/deploy`, `/review`, `/weather` |
| **Agent** (Logic) | Bộ não — phân tích intent, điều phối, quyết định | Orchestrator agent, QA agent |
| **Skill** (Capabilities) | Khả năng — kiến thức & tool cụ thể | `weather-fetcher`, `code-reviewer`, `deploy-script` |

#### Quyết định sử dụng

```mermaid
flowchart TD
    A["Task cần thực hiện"] --> B{"Cần lặp lại<br/>nhiều lần?"}
    B -->|"Có"| C{"Chỉ 1 hành động<br/>đơn giản?"}
    C -->|"Có"| CMD["✅ Command<br/><i>Entry point nhanh</i>"]
    C -->|"Không, nhiều bước"| SKILL["✅ Skill<br/><i>Workflow có cấu trúc</i>"]
    B -->|"Không"| D{"Cần research rộng<br/>hoặc multi-step reasoning?"}
    D -->|"Có"| SUB["✅ Subagent<br/><i>Isolated context</i>"]
    D -->|"Không"| PROMPT["✅ Prompt trực tiếp"]
    
    SKILL --> E{"Workflow phức tạp,<br/>nhiều skill?"}
    E -->|"Có"| ORCH["✅ Orchestrator Pattern<br/><i>Command + Agent + Skills</i>"]
    
    style CMD fill:#4ecdc4,color:#fff
    style SKILL fill:#ffd93d,color:#333
    style SUB fill:#ff6b6b,color:#fff
    style PROMPT fill:#95e1d3,color:#333
    style ORCH fill:#f38181,color:#fff
```

| Tình huống | Chọn | Lý do | Context cost |
|-----------|------|-------|-------------|
| Run tests, format code | **Command** | Hành động đơn, lặp lại | 🟢 Thấp |
| Deploy process (8 bước) | **Skill** | Workflow cụ thể, tái sử dụng | 🟡 On-demand |
| Investigate bug | **Subagent** | Research rộng, context riêng | 🟢 Isolated |
| Quick code change | **Prompt** | Đơn giản, ad-hoc | 🟢 Thấp |
| Feature phức tạp (research + plan + implement) | **Orchestrator** | Kết hợp command + agent + skills | 🟡 Managed |

> 💡 **Progressive disclosure** là chìa khóa: chỉ load skill khi cần, dùng subagent để giữ context sạch. Bạn có thể thêm 100 skills mà không ảnh hưởng hiệu suất agent chính — vì chỉ 2-3 skills được load vào context tại bất kỳ thời điểm nào.

---

### Architecture Pattern: Command → Agent → Skills (Orchestrator)

> Tham khảo: [Weather Orchestration Architecture](https://github.com/shanraisshan/claude-code-best-practice/blob/main/weather-orchestration/weather-orchestration-architecture.md)

#### Ví dụ thực tế: Java Fintech — Payment Gateway Integration

**Scenario:** Dev gõ `/payment-gateway "Thêm VNPay"` → AI tự động research, tạo migration, service, tests.

**Cấu trúc project:**

```
java-fintech-app/
├── CLAUDE.md
├── .claude/
│   ├── commands/
│   │   └── payment-gateway.md          # 🎯 Interface
│   ├── agents/
│   │   └── payment-agent.md            # 🧠 Logic
│   └── skills/
│       ├── db-query/SKILL.md           # ⚙️ Capability: SQL + JPA
│       ├── spring-service/SKILL.md     # ⚙️ Capability: Spring Boot
│       └── security-compliance/SKILL.md# ⚙️ Capability: PCI-DSS
│
├── src/main/java/com/fintech/
│   ├── domain/
│   ├── repository/
│   ├── service/
│   └── controller/
└── src/main/resources/db/migration/
```

---

**🎯 Command — `.claude/commands/payment-gateway.md`**

```markdown
---
description: Integrate a new payment gateway provider
---

You are a payment gateway integration specialist.

1. Read CLAUDE.md to understand project conventions
2. Delegate to the payment-agent for orchestration
3. The agent should use these skills in order:
   - db-query: tạo Flyway migration + JPA entity
   - spring-service: tạo service + controller
   - security-compliance: review PCI-DSS compliance
4. Viết integration tests với WireMock
5. Commit với message: "feat(payment): add <provider_name> integration"
```

---

**🧠 Agent — `.claude/agents/payment-agent.md`**

```markdown
---
description: Orchestrate payment gateway integration tasks
---

# Payment Integration Agent

## Persona
Bạn là senior Java developer chuyên fintech, hiểu sâu về:
- Spring Boot microservices
- Payment processing (VNPay, Momo, ZaloPay)
- PCI-DSS compliance
- Database design cho financial transactions

## Workflow
Khi nhận yêu cầu integrate payment provider mới:

### Phase 1: Database Layer
Dùng skill `db-query` để:
- Tạo Flyway migration: `V{next}__add_{provider}.sql`
- Tạo JPA entity kế thừa `BasePaymentTransaction`
- Tạo Repository interface

### Phase 2: Service Layer
Dùng skill `spring-service` để:
- Tạo `{Provider}PaymentService implements PaymentProvider`
- Tạo DTO cho request/response
- Tạo Controller endpoint `POST /api/v1/payments/{provider}`
- Đảm bảo @Transactional và error handling

### Phase 3: Security Review
Dùng skill `security-compliance` để:
- Review PCI-DSS compliance
- Kiểm tra encryption cho sensitive data
- Đảm bảo audit logging

### Phase 4: Testing
- Viết integration tests với WireMock mock external API
- Viết unit tests cho service logic
- Chạy full test suite
```

---

**⚙️ Skill — `.claude/skills/db-query/SKILL.md`**

```markdown
---
name: db-query
description: Database query patterns, JPA conventions, Flyway migrations
globs:
  - "src/main/java/**/domain/**"
  - "src/main/java/**/repository/**"
  - "src/main/resources/db/migration/**"
---

# Database Conventions

## Flyway Migrations
- File format: `V{number}__{description}.sql`
- Mỗi migration phải có rollback comment
- Dùng `BIGINT` cho monetary amounts (đơn vị: đồng, không dùng DECIMAL)

## JPA Entity
- Kế thừa `BaseEntity` (có `id`, `createdAt`, `updatedAt`)
- Dùng `@Enumerated(EnumType.STRING)` cho status
- Index trên các cột thường query: `transactionId`, `status`, `createdAt`

## Repository
- Kế thừa `JpaRepository<Entity, Long>`
- Custom queries dùng `@Query` với JPQL
- Pagination bắt buộc cho list endpoints

## Ví dụ
    ```java
    @Entity
    @Table(name = "payment_transactions",
           indexes = @Index(columnList = "provider,status,createdAt"))
    public class PaymentTransaction extends BaseEntity {
        @Column(nullable = false, unique = true)
        private String transactionId;

        @Column(nullable = false)
        private Long amount; // VND, không có decimal

        @Enumerated(EnumType.STRING)
        private PaymentStatus status;
    }
    ```
```

---

**⚙️ Skill — `.claude/skills/spring-service/SKILL.md`**

```markdown
---
name: spring-service
description: Spring Boot service layer patterns and conventions
globs:
  - "src/main/java/**/service/**"
  - "src/main/java/**/controller/**"
---

# Spring Service Conventions

## Service Layer
- Implement interface (e.g., `PaymentProvider`)
- `@Transactional` cho write operations
- Throw custom exceptions kế thừa `BusinessException`
- Log tất cả payment operations với MDC context

## Controller
- Prefix: `/api/v1/`
- Return `ResponseEntity<ApiResponse<T>>`
- Input validation với `@Valid` + Bean Validation
- Rate limiting annotation `@RateLimit`

## Error Handling
- `PaymentProcessingException` → 502
- `InsufficientFundsException` → 400
- `DuplicateTransactionException` → 409
```

---

**⚙️ Skill — `.claude/skills/security-compliance/SKILL.md`**

```markdown
---
name: security-compliance
description: PCI-DSS compliance checklist and security patterns
globs:
  - "src/main/java/**/security/**"
  - "src/main/java/**/service/**Payment**"
---

# Security & Compliance

## PCI-DSS Requirements
- KHÔNG lưu CVV, full card number trong DB
- Mã hóa PAN với AES-256 nếu cần lưu
- Audit log mọi payment operation
- Token hóa sensitive data trước khi log

## Audit Logging
- Mọi payment request/response phải có audit trail
- Dùng `@AuditLog` annotation
- Fields bắt buộc: userId, action, amount, timestamp, IP

## Input Validation
- Validate amount > 0, amount < MAX_TRANSACTION_LIMIT
- Validate provider-specific fields (e.g., VNPay bankCode)
- Sanitize tất cả user input
```

---

**Flow thực thi:**

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CMD as /payment-gateway<br/>(Command)
    participant AGT as Payment Agent<br/>(Orchestrator)
    participant S1 as db-query skill
    participant S2 as spring-service skill
    participant S3 as security-compliance skill
    
    Dev->>CMD: /payment-gateway "Thêm VNPay"
    CMD->>AGT: Trigger orchestration
    
    AGT->>AGT: Phân tích: cần thêm payment provider mới
    
    AGT->>S1: Phase 1: Tạo migration + entity
    Note over S1: Load SKILL.md →<br/>biết Flyway format,<br/>JPA conventions,<br/>BIGINT cho VND
    S1-->>AGT: V3__add_vnpay.sql + VNPayTransaction.java
    
    AGT->>S2: Phase 2: Tạo service layer
    Note over S2: Load SKILL.md →<br/>biết @Transactional,<br/>ResponseEntity patterns,<br/>error handling
    S2-->>AGT: VNPayService.java + PaymentController.java
    
    AGT->>S3: Phase 3: Security review
    Note over S3: Load SKILL.md →<br/>kiểm PCI-DSS,<br/>audit logging,<br/>input validation
    S3-->>AGT: Security fixes + @AuditLog added
    
    AGT->>Dev: ✅ Done: 6 files created, tests pass
```
| Đặc điểm | Giải thích |
|-----------|-----------|
| **Progressive disclosure** | Agent chỉ load skills cần thiết, không dump tất cả vào context |
| **Single execution context** | Mỗi subagent có context riêng → không ô nhiễm main context |
| **Clean separation** | Command (interface) ≠ Agent (logic) ≠ Skill (capability) |
| **Reusability** | `weather-fetcher` skill có thể dùng lại trong nhiều agent khác |
| **Scalability** | Thêm skill mới không ảnh hưởng agent hiện tại |

#### Áp dụng cho task thực tế

```mermaid
graph TB
    subgraph "Ví dụ: Feature Development"
        CMD2["/feature<br/>(Command)"] --> ORCH2["Feature Agent<br/>(Orchestrator)"]
        ORCH2 -->|"1. Research"| SA1["🔍 Subagent<br/>+ codebase-analyzer skill"]
        ORCH2 -->|"2. Plan"| SA2["📋 Subagent<br/>+ planning skill"]
        ORCH2 -->|"3. Implement"| SA3["⚙️ Subagent<br/>+ coding-standards skill"]
        ORCH2 -->|"4. Test"| SA4["🧪 Subagent<br/>+ tdd skill"]
        ORCH2 -->|"5. Review"| SA5["👀 Subagent<br/>+ code-review skill"]
        
        SA1 -->|"Summary"| ORCH2
        SA2 -->|"Summary"| ORCH2
        SA3 -->|"Summary"| ORCH2
        SA4 -->|"Summary"| ORCH2
        SA5 -->|"Summary"| ORCH2
    end
```

**Khi nào dùng Orchestrator pattern?**
- Multi-step workflows (> 3 bước)
- Domain-specific knowledge injection
- Sequential tasks cần kết quả bước trước
- Reusable components cần tổ hợp linh hoạt

---

## 5. Monorepo Considerations

### CLAUDE.md / AGENTS.md Loading

```
monorepo/
├── CLAUDE.md                        # Loaded cho tất cả packages
├── packages/
│   ├── web/
│   │   ├── CLAUDE.md                # Loaded thêm khi ở trong web/
│   │   └── src/...
│   ├── api/
│   │   ├── CLAUDE.md                # Loaded thêm khi ở trong api/
│   │   └── src/...
│   └── shared/
│       ├── CLAUDE.md                # Loaded thêm khi ở trong shared/
│       └── src/...
```

**Best practices cho monorepo:**

| Level | Nội dung nên có |
|-------|---------------|
| **Root CLAUDE.md** | Overview, tech stack chung, git conventions, CI/CD info |
| **Package CLAUDE.md** | Framework-specific commands, conventions, dependencies |

### Skills Discovery

Skills được discover từ **tất cả levels**:

```
monorepo/
├── .claude/skills/               # Shared skills (tất cả packages dùng)
│   ├── deploy/SKILL.md
│   └── review/SKILL.md
├── packages/web/
│   └── .claude/skills/           # Web-specific skills
│       └── component/SKILL.md
└── packages/api/
    └── .claude/skills/           # API-specific skills
        └── migration/SKILL.md
```

Khi ở trong `packages/web/`, AI tìm skills theo thứ tự:
1. `packages/web/.claude/skills/` (local)
2. `.claude/skills/` (shared)

### Shared vs Package-Specific Rules

```yaml
# Root: .claude/rules/general.md (shared)
---
description: General coding standards
---
- TypeScript strict mode
- No any types
- Meaningful variable names

# packages/web/.claude/rules/react.md (web-specific)
---
globs: ["src/**/*.tsx"]
---
- Functional components only
- Use hooks for state
- CSS Modules
```

---

## Tóm tắt

```mermaid
mindmap
  root["AI Config Loading"]
    Priority
      1. User Space
      2. Root Project
      3. Subproject
    Skills
      Auto-discovery
      On-demand loading
      Path-scoping
    Rules
      Always loaded in scope
      Frontmatter path-scoping
      Merge across levels
    Agent Memory
      System → User → Project → Sub
      Subagent = isolated context
      Orchestrator pattern
```

---

## Quay lại

- 👉 [Context Window & Ảnh hưởng](01-context-window.md)
- 👉 [README — Mục lục chính](../README.md)
