# Áp Dụng BE Rules Cho Google Antigravity

> Mục tiêu: khi mở bất kỳ repo `sp-be-*` trong Antigravity, agent tự biết phải áp `D:\rule code\be\rule-code.md` và `D:\rule code\be\project-overview.md` trước khi code.

Antigravity hỗ trợ rule/workflow qua thư mục `.agents`. Google codelab mô tả `.agents/` là thư mục đặc biệt được Antigravity nhận diện, bên trong có thể có `agents.md`, `skills/`, `workflows/`.

---

## 1. Cấu trúc nên thêm vào mỗi repo BE

Trong từng repo BE, ví dụ `D:\source\sp-be-svc-dashboard` hoặc `D:\source\sp-be-svc-sale`, tạo:

```text
.agents/
├── agents.md
├── skills/
│   └── sp-be-rules.md
└── workflows/
    └── be-task.md
```

Nếu repo khác cũng là BE PetroCloud, ví dụ `D:\source\sp-be-svc-customer`, tạo cùng cấu trúc trên.

---

## 2. `.agents/agents.md`

Copy nội dung này vào `[repo]\.agents\agents.md`:

```markdown
# PetroCloud BE Agent

You are a senior backend engineer working on PetroCloud ASP.NET Core services.

## Always Apply BE Rules

If the workspace path contains `sp-be`, or the project uses `SPS.POS.*`, `FW.WAPI.Core`, `RequestDTO`, `ResponseDTO`, `ApiBaseController`, or `BaseService`, you MUST treat the task as PetroCloud BE work.

Before coding, you MUST read and follow:

- `D:\rule code\be\rule-code.md`
- `D:\rule code\be\project-overview.md`

If the current module is not covered directly by the two sample services, still follow the BE rules and inspect the closest similar module in:

- `D:\source\sp-be-svc-dashboard`
- `D:\source\sp-be-svc-sale`

## Required Working Style

1. Identify the current service path and module/domain.
2. Read 2-3 existing files in the same module before editing.
3. Keep `RequestDTO` / `ResponseDTO` / `SearchDTO` contracts stable.
4. For list/search APIs, preserve paging vs non-paging behavior and set `response.Total` correctly.
5. Prefer core methods from `_repo`, `_baseService`, and `IBaseService` unless there is a clear performance reason.
6. Do not hardcode business codes, URLs, tenant, company, messages, or payment/invoice constants.
7. Preserve multi-tenancy, authorization, audit, remote service, and event flow.
8. Build the relevant solution or report the exact missing environment dependency.
```

---

## 3. `.agents/skills/sp-be-rules.md`

Copy nội dung này vào `[repo]\.agents\skills\sp-be-rules.md`:

```markdown
# Skill: PetroCloud BE Rules

Use this skill whenever the task touches backend code in a `sp-be-*` repository or an ASP.NET Core project using `SPS.POS.*` / `FW.WAPI.Core`.

## Mandatory Context

Read these files before implementation:

- `D:\rule code\be\rule-code.md`
- `D:\rule code\be\project-overview.md`

## Mandatory Checks

- Determine the service: Dashboard, Sale, or another `sp-be-*` service.
- Determine the module/domain: Invoice, Transaction, WorkingShift, InventoryOrder, Payment, Automation, Report, EInvoice, or another domain.
- Read existing controller/service/interface/DTO/entity files in the same module.
- If the module is new or uncommon, inspect the closest equivalent in Dashboard/Sale.

## Non-negotiable Rules

- Keep old behavior and API contracts working.
- Use `RequestDTO`, `RequestDTO<T>`, `ResponseDTO`.
- Search/list APIs must use `SearchDTO` / `request.Searching`.
- Paging APIs return current page in `Data` and full matched count in `Total`.
- Non-paging APIs return the full filtered list and `Total = list.Count`.
- Prefer `_repo.GetAsync`, `_repo.GetManyAsync`, `_repo.InsertAsync`, `_repo.Update`, `_repo.SaveChangesAsync`, `_baseService.GetByCodeAsync`, `SearchFieldsAysnc`, `Insert`, `Update`, `Delete`.
- Only use `_repo.Root` / custom LINQ / Dapper for clear performance or query-shape reasons.
- Use `BusinessConst`, `BusinessEnums`, `MessageConst`, `RemoteConfig`; do not hardcode codes or URLs.
- Preserve `CompanyCode`, `TenantCode`, `IBaseSession`, `ITenantStore.RegisterTenant`.
- Preserve `[Authorize]`, `[Audited(true)]`, `[RoleAuthorization]`.
- Integration events must be idempotent, saved to event log, and published after commit.
```

---

## 4. `.agents/workflows/be-task.md`

Copy nội dung này vào `[repo]\.agents\workflows\be-task.md`:

```markdown
---
description: Start a PetroCloud backend task with mandatory BE rules
---

When the user runs `/be-task <request>`, execute this workflow:

1. Read `D:\rule code\be\rule-code.md`.
2. Read `D:\rule code\be\project-overview.md`.
3. Identify the current workspace path and module/domain.
4. Inspect existing files in the same module:
   - Controller
   - BLL service/interface
   - DTO/entity/event if relevant
5. State the module pattern you found in 3-5 concise bullets.
6. Implement the requested change while preserving:
   - RequestDTO/ResponseDTO contract
   - SearchDTO and paging/non-paging behavior
   - Core `_repo` / `_baseService` method preference
   - Multi-tenancy
   - Authorization/audit
   - Event/remote service flow
7. Build the relevant solution or report the exact dependency that prevents build.
```

Sau khi tạo workflow, trong Antigravity có thể gọi:

```text
/be-task thêm API search hóa đơn theo trạng thái ...
```

---

## 5. Cách dùng thực tế

### Cách tốt nhất

Mỗi repo `sp-be-*` commit thư mục `.agents/` vào source nếu team thống nhất dùng Antigravity.

Ưu điểm:

- Ai mở repo cũng có cùng rule.
- Agent tự có context ngay trong workspace.
- Không cần paste prompt dài mỗi lần.

### Nếu không muốn commit `.agents/`

Tạo local `.agents/` trong repo đang làm, nhưng nhớ copy lại khi clone repo khác.

### Prompt ngắn khi chat với Antigravity

```text
Tôi đang code ở service: [đường dẫn repo BE hiện tại].
Module/tính năng đang sửa: [tên module/domain].
Áp rule BE trong D:\rule code\be\rule-code.md và D:\rule code\be\project-overview.md.
Nếu workspace path có sp-be hoặc project dùng SPS.POS/FW.WAPI.Core thì mặc định áp rule BE.
```

