# Ap Dung BE Rules Cho Codex

> Muc tieu: khi mo bat ky repo `sp-be-*` bang Codex, agent tu biet day la backend PetroCloud va phai doc `D:\rule code\be\rule-code.md` + `D:\rule code\be\project-overview.md` truoc khi code.

Codex khong dung `.agents/` nhu Antigravity. Surface tuong duong trong Codex la:

- `AGENTS.md`: rule ben vung theo repo/folder.
- `~\.codex\AGENTS.md`: rule global cho may ca nhan.
- `.codex\config.toml`: cau hinh project nhu sandbox, MCP, model, hooks.
- Skill: workflow/references tai su dung duoc, phu hop khi muon dong goi rule thanh capability rieng.

---

## 1. Cach Khuyen Nghi Cho Cac Repo `sp-be-*`

Trong tung repo BE, vi du:

- `D:\source\sp-be-svc-dashboard`
- `D:\source\sp-be-svc-sale`
- `D:\source\sp-be-svc-*`

tao file:

```text
AGENTS.md
```

voi noi dung:

```markdown
# PetroCloud BE Rules

This repository is a PetroCloud backend service.

## Mandatory Rules

If the workspace path contains `sp-be`, or the project uses `SPS.POS.*`, `FW.WAPI.Core`, `RequestDTO`, `ResponseDTO`, `ApiBaseController`, or `BaseService`, you MUST treat the task as PetroCloud BE work.

Before coding, you MUST read and follow:

- `D:\rule code\be\rule-code.md`
- `D:\rule code\be\project-overview.md`

If the current module is not covered directly by Dashboard/Sale, still follow the BE rules and inspect the closest similar module in:

- `D:\source\sp-be-svc-dashboard`
- `D:\source\sp-be-svc-sale`

## Working Checklist

1. Identify the current service path and module/domain.
2. Read 2-3 existing files in the same module before editing.
3. Keep `RequestDTO` / `ResponseDTO` / `SearchDTO` contracts stable.
4. For search/list APIs, preserve paging vs non-paging behavior and set `response.Total` correctly.
5. Prefer core methods from `_repo`, `_baseService`, and `IBaseService` unless there is a clear performance reason.
6. Do not hardcode business codes, URLs, tenant, company, messages, payment constants, or invoice constants.
7. Preserve multi-tenancy, authorization, audit, remote service, integration event, and background task flow.
8. Build the relevant solution or report the exact missing environment dependency.
```

Nen commit `AGENTS.md` vao repo neu team dung Codex chung. Neu chi dung ca nhan, tao local file va tu quan ly viec copy sang repo khac.

---

## 2. Global Rule Tren May Ca Nhan

Neu muon Codex tu nho rule moi khi mo bat ky source nao co `sp-be`, them vao:

```text
C:\Users\ADMIN\.codex\AGENTS.md
```

Noi dung goi y:

```markdown
# Personal Codex Rules

When the current workspace path contains `sp-be`, or the project uses `SPS.POS.*`, `FW.WAPI.Core`, `RequestDTO`, `ResponseDTO`, `ApiBaseController`, or `BaseService`, apply PetroCloud BE rules.

Before backend code changes, read:

- `D:\rule code\be\rule-code.md`
- `D:\rule code\be\project-overview.md`

If the target module is not in Dashboard/Sale, inspect the closest similar module in:

- `D:\source\sp-be-svc-dashboard`
- `D:\source\sp-be-svc-sale`
```

Global rule giup ban khong can paste prompt dai. Repo `AGENTS.md` van tot hon cho team vi di cung source.

---

## 3. Khi Nao Can `.codex\config.toml`

Chi tao `.codex\config.toml` khi can cau hinh Codex cho repo, vi du:

- MCP server.
- Sandbox/approval policy.
- Hook kiem tra truoc/sau command.
- Model/reasoning mac dinh.
- Skill enable/disable.

Khong nen nhet coding convention vao `.codex\config.toml`; dung `AGENTS.md` de de doc va de review hon.

---

## 4. Prompt Ngan Khi Chat Voi Codex

```text
Toi dang code o service: [duong dan repo BE hien tai].
Module/tinh nang dang sua: [ten module/domain].

Neu workspace path co sp-be hoac project dung SPS.POS/FW.WAPI.Core thi mac dinh ap rule BE.
Doc va tuan thu:
- D:\rule code\be\rule-code.md
- D:\rule code\be\project-overview.md

Neu module nay khong co trong Dashboard/Sale, van tuan thu rule BE va tham khao module tuong tu nhat trong Dashboard/Sale.
```

---

## 5. So Sanh Nhanh Voi Antigravity

| Muc tieu | Antigravity | Codex |
| --- | --- | --- |
| Rule theo repo | `.agents\agents.md` | `AGENTS.md` |
| Workflow/slash command | `.agents\workflows\*.md` | Skill hoac prompt; custom prompts da bi thay bang skills |
| Technical skill | `.agents\skills\*.md` | Codex skill trong `~\.codex\skills` hoac plugin |
| Cau hinh tool/model/MCP | Antigravity settings | `.codex\config.toml` hoac `~\.codex\config.toml` |
| Team dung chung | Commit `.agents\` | Commit `AGENTS.md` |

