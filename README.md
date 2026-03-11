# Akira AI PMO - Complete Documentation

**Comprehensive workflow documentation for the Akira AI-powered Program Management Office system.**

---

## 📚 Documentation Index

### [00-OVERVIEW.md](./00-OVERVIEW.md)
**System Architecture & Introduction**

- What is Akira AI PMO?
- System architecture diagram
- Key components (PM Agent, Squad Agents, OrgLoop, Linear)
- Request flow end-to-end
- Squad assignment logic
- Technical stack
- Success metrics

**Read this first** to understand the overall system.

---

### [01-PM-WORKFLOW.md](./01-PM-WORKFLOW.md)
**Program Manager Agent - Detailed Process**

- Core responsibilities (coordinate, not execute)
- Step-by-step workflow:
  1. Request reception
  2. Request parsing
  3. Critical analysis (in English!)
  4. Squad assignment
  5. Linear issue creation
  6. State transition
  7. Slack response
  8. Monitoring (passive)
- Linear API reference
- Common mistakes to avoid
- Success checklist

**For PM Agents** and anyone creating issues.

---

### [02-SQUAD-EXECUTION.md](./02-SQUAD-EXECUTION.md)
**Squad Agent Execution Workflow**

- Squad roles (Alpha, Beta, Gamma)
- Execution stages:
  1. Issue detection
  2. Context loading
  3. Planning
  4. Implementation
  5. Code quality checks
  6. Version control
  7. Deployment
  8. Linear updates
  9. Verification
- Error handling
- Success metrics
- Tools & resources

**For Squad Agents** and execution monitoring.

---

### [03-LINEAR-INTEGRATION.md](./03-LINEAR-INTEGRATION.md)
**Linear API Usage & Automation**

- Configuration (credentials, state IDs, labels)
- State machine workflow
- API operations:
  - Create issue
  - Update state
  - Add comment
  - Query issues
  - List team issues
- OrgLoop integration
- Issue template
- Query patterns
- Error handling
- Best practices

**For Linear API integration** and automation.

---

### [04-INTAKE-FORMATS.md](./04-INTAKE-FORMATS.md)
**Request Parsing Patterns**

- Input channels (Slack, DM, email, voice)
- Parsing patterns:
  - Feature requests
  - Bug fixes
  - Integrations
  - Infrastructure
  - Documentation
- Ambiguity resolution
- Context extraction
- Priority inference
- Red flags (requests to reject/defer)
- Quality checklist
- Feedback loops
- Examples

**For understanding request intake** and parsing logic.

---

### [05-TROUBLESHOOTING.md](./05-TROUBLESHOOTING.md)
**Common Issues & Fixes**

- PM Agent issues
- Squad Agent issues
- Linear integration issues
- Data & context issues
- GitHub issues
- OrgLoop issues
- General debugging
- Emergency procedures
- Escalation process

**For debugging** and problem resolution.

---

## 🚀 Quick Start

### For PM Agents
1. Read `00-OVERVIEW.md` for system context
2. Follow `01-PM-WORKFLOW.md` for daily operations
3. Reference `03-LINEAR-INTEGRATION.md` for API usage
4. Check `05-TROUBLESHOOTING.md` when issues arise

### For Squad Agents
1. Read `00-OVERVIEW.md` for system context
2. Follow `02-SQUAD-EXECUTION.md` for execution workflow
3. Reference `03-LINEAR-INTEGRATION.md` for status updates
4. Check `05-TROUBLESHOOTING.md` for debugging

### For System Admins
1. Read all files in order (00 → 05)
2. Bookmark `05-TROUBLESHOOTING.md` for quick reference
3. Keep `03-LINEAR-INTEGRATION.md` handy for API queries
4. Review `04-INTAKE-FORMATS.md` for intake improvements

---

## 📊 System Overview

```
┌─────────────────────────────────────────────────────────┐
│              INTAKE CHANNELS                             │
│   Slack #aipmo-intake | Email | Voice Notes | Forms     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              PROGRAM MANAGER AGENT                       │
│  • Parse request                                        │
│  • Critical analysis (English)                          │
│  • Pareto prioritization                               │
│  • Create Linear issue                                 │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                   LINEAR BOARD                           │
│   Backlog → Todo → In Progress → Review → Done         │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                  ORGLOOP MONITOR                         │
│  Watches: Todo state changes                            │
│  Triggers: Squad agent spawns                           │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│               SQUAD AGENTS (Execution)                   │
│  Alpha: Complex infrastructure & full-stack             │
│  Beta: Backend APIs & specialized systems               │
│  Gamma: Frontend, docs, minor fixes                     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                  DELIVERABLES                            │
│   Code → GitHub | Deploys → Vercel/Cloud | Docs         │
└─────────────────────────────────────────────────────────┘
```

---

## 🔑 Key Principles

### 1. PM Agents Coordinate, Never Execute
- PM creates issues, routes to squads
- PM does NOT write code, deploy, or build
- PM monitors passively, intervenes only when needed

### 2. English for All Analysis
- Critical analysis MUST be in English
- Issue descriptions in English
- Technical documentation in English

### 3. Test 3x Before Deploy (Victor's Rule)
- Local tests pass
- Manual verification complete
- No errors in console
- **Then** commit and push

### 4. Linear is Source of Truth
- All work tracked in Linear
- State transitions trigger automation
- Comments document progress
- Done means truly done (with links)

### 5. Squad Specialization Matters
- Alpha: Complex, architectural, full-stack
- Beta: Backend APIs, data, specialized
- Gamma: Frontend polish, docs, fixes

---

## 📈 Success Metrics

### Program Manager
- Time from intake to Linear issue: <5 minutes
- Analysis quality: English, critical, prioritized
- Issue metadata: Complete and accurate

### Squad Agents
- Code quality: Production-ready
- Test coverage: 3x local validation
- Documentation: Complete README + notes
- Delivery time: Within estimate ±20%

### System Overall
- Issue completion rate: >80%
- Manual intervention: <10% of issues
- Client satisfaction: Deliverables match requirements

---

## 🛠️ Key Files

| File | Purpose |
|------|---------|
| `~/.openclaw/workspace/AGENTS.md` | Agent identity & SOPs |
| `~/.openclaw/workspace/TOOLS.md` | Linear API config & credentials |
| `~/.openclaw/workspace/MEMORY.md` | Long-term memory (private) |
| `~/.openclaw/workspace/memory/YYYY-MM-DD.md` | Daily logs |
| `~/.orgloop/state.json` | OrgLoop active state |
| `~/.openclaw/agents/*/agent.md` | Individual agent configs |

---

## 🔗 External Resources

- **Linear UI:** https://linear.app/vtkl
- **Linear API Docs:** https://developers.linear.app/docs
- **GitHub Org:** https://github.com/tony-vtkl
- **OpenClaw Docs:** https://docs.openclaw.ai

---

## 📝 Document Status

| File | Status | Last Updated |
|------|--------|--------------|
| 00-OVERVIEW.md | ✅ Complete | 2026-03-11 |
| 01-PM-WORKFLOW.md | ✅ Complete | 2026-03-11 |
| 02-SQUAD-EXECUTION.md | ✅ Complete | 2026-03-11 |
| 03-LINEAR-INTEGRATION.md | ✅ Complete | 2026-03-11 |
| 04-INTAKE-FORMATS.md | ✅ Complete | 2026-03-11 |
| 05-TROUBLESHOOTING.md | ✅ Complete | 2026-03-11 |

**Version:** 1.0  
**Created:** March 11, 2026  
**Owner:** Akira AI PMO System

---

## 🤝 Contributing

Found an error or want to improve the docs?

1. Note the issue
2. Suggest improvement
3. Update relevant file(s)
4. Test changes
5. Commit with clear message

All improvements welcome!

---

**Happy Building! 🚀**
