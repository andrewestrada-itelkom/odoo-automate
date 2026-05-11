# Skill Registry — odoo-automate

## Project Context

**Type**: Documentation/Architecture Spec (no code yet)
**Stack**: Odoo + MiniMax LLM + WhatsApp integration
**Git**: No (not initialized)

---

## Installed Skills

### SDD Workflow

| Skill | Trigger | Key Constraints |
|-------|---------|----------------|
| `sdd-init` | sdd init, iniciar sdd | Initializes SDD context and persistence |
| `sdd-explore` | Explore SDD ideas | Clarify before committing |
| `sdd-propose` | Create SDD proposals | Intent, scope, approach |
| `sdd-spec` | Write SDD specs | Requirements and scenarios |
| `sdd-design` | Technical design | Architecture approach |
| `sdd-tasks` | Break into tasks | Implementation planning |
| `sdd-apply` | Implement SDD tasks | Do the work |
| `sdd-verify` | Verify change | Tests prove correctness |
| `sdd-archive` | Archive completed SDD | Sync delta specs |

### Odoo Integration

| Skill | Trigger | Key Constraints |
|-------|---------|----------------|
| `migrate-partner-odoo` | Migrate Odoo records | Copy data prod→test |
| `chatwoot-mcp-tools-expert` | Chatwoot API via MCP | Use MCP tools |
| `chatwoot-admin-configuration` | Configure Chatwoot | Teams, agents, inboxes |
| `chatwoot-contact-operations` | Manage Chatwoot contacts | Search, filter, merge |

### n8n Automation

| Skill | Trigger | Key Constraints |
|-------|---------|----------------|
| `n8n-mcp-tools-expert` | Use n8n MCP tools | Node selection, parameters |
| `n8n-node-configuration` | Configure n8n nodes | Field dependencies |
| `n8n-workflow-patterns` | Build n8n workflows | Architectural patterns |
| `n8n-expression-syntax` | n8n expressions | `{{}}` syntax validation |

### Project Skills

| Skill | Trigger | Key Constraints |
|-------|---------|----------------|
| `graphify` | Knowledge graph | Code/docs→graph→HTML |
| `skill-registry` | Update skill registry | Scan and regenerate |

---

## Notes

- No `openspec/` found — if you later switch to `openspec` mode, existing content will be reported and you'll be asked before updating.
- No test runner detected — `strict_tdd` will be `false`.
- No project-level skills (`.claude/skills/`, `.agent/skills/`) found.
- No `.git` initialized yet.
