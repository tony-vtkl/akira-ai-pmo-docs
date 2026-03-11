# Akira AI PMO - System Overview

**Akira** is an AI-powered Program Management Office (PMO) system that automates issue intake, analysis, prioritization, and execution through orchestrated AI agent squads.

---

## 🎯 Purpose

Transform natural language requests (Slack messages, emails, voice notes) into executed deliverables through:
1. **Intelligent Intake** - Capture and parse requests
2. **Critical Analysis** - Evaluate value, effort, and priority
3. **Squad Assignment** - Route to specialized AI agents
4. **Automated Execution** - Code, deploy, deliver
5. **Quality Assurance** - Verify and iterate

---

## 🏗️ Architecture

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

## 🔑 Key Components

### 1. Program Manager (Operations Commander)
- **Role:** Intake, analysis, prioritization, issue creation
- **Location:** `~/.openclaw/agents/program-manager/`
- **Model:** `anthropic/claude-sonnet-4-5-20250929`
- **Responsibilities:**
  - Parse natural language requests
  - Critical analysis in English (not Portuguese)
  - Create Linear issues with proper metadata
  - Move to Todo state (triggers OrgLoop)
  - **Never execute tasks directly** - only coordinate

### 2. Squad Agents (Execution)
- **Alpha:** Complex infrastructure, full-stack, multi-component systems
- **Beta:** Backend APIs, specialized systems, data pipelines
- **Gamma:** Frontend polish, documentation, minor fixes
- **Location:** `~/.openclaw/agents/squad-{alpha,beta,gamma}/`
- **Trigger:** OrgLoop detects Todo state → spawns agent

### 3. OrgLoop (Automation Engine)
- **File:** `~/.orgloop/state.json`
- **Function:** Monitor Linear board, trigger workflows
- **Process ID:** Tracked in state.json

### 4. Linear Integration
- **API:** GraphQL endpoint (`https://api.linear.app/graphql`)
- **Team:** Vtkl (VTK)
- **Authentication:** API key in TOOLS.md
- **Workflow States:** Backlog → Todo → In Progress → Review → Done

---

## 📊 Request Flow

```
1. USER REQUEST
   └─> Slack #aipmo-intake message

2. PM AGENT RECEIVES
   └─> Parse: What, Why, Context
   └─> Analyze: Value, Effort, Priority
   └─> Pareto Score: High Priority ∩ Low Effort = Top

3. PM CREATES LINEAR ISSUE
   └─> Title, Description, Labels
   └─> Assign Squad: Alpha/Beta/Gamma
   └─> Set Priority: Urgent/High/Normal/Low
   └─> Move to: Todo

4. ORGLOOP DETECTS
   └─> Issue moved to Todo
   └─> Squad label detected
   └─> Spawn corresponding agent

5. SQUAD AGENT EXECUTES
   └─> Clone/create repo
   └─> Write code
   └─> Test locally
   └─> Commit & push
   └─> Deploy (if needed)
   └─> Update Linear: In Progress → Review → Done

6. DELIVERABLE READY
   └─> GitHub repo link
   └─> Live URL (if deployed)
   └─> Documentation
   └─> Linear issue closed
```

---

## 🎯 Squad Assignment Logic

### Alpha Squad
**When to use:**
- Complex infrastructure setup
- Multiple interconnected systems
- Full-stack applications
- Architecture decisions required
- 8+ hour estimate

**Examples:**
- Mobile browser emulation system
- Multi-service architectures
- LLM integration pipelines

### Beta Squad
**When to use:**
- Backend API development
- Specialized systems (grant pipelines, data processing)
- Integration work
- 4-8 hour estimate

**Examples:**
- BYO embeddings API
- Grant discovery pipeline
- Data transformation services

### Gamma Squad
**When to use:**
- Frontend polish
- Documentation
- Bug fixes
- UI improvements
- <4 hour estimate

**Examples:**
- Dashboard pagination
- README updates
- CSS fixes

---

## 🔧 Technical Stack

### Program Manager
- **Runtime:** OpenClaw Agent
- **Model:** Claude Sonnet 4.5
- **Tools:** Linear API (GraphQL), file system access
- **Skills:** GitHub, retrieval, task coordination

### Squad Agents
- **Runtime:** OpenClaw Subagents
- **Model:** Various (Claude, GPT-4, etc.)
- **Tools:** Git, bash, coding environments
- **Skills:** coding-agent, github, deployment

### Infrastructure
- **Issue Tracking:** Linear (Vtkl team)
- **Code Hosting:** GitHub (tony-vtkl org)
- **Deployment:** Vercel, Streamlit Cloud, others
- **Monitoring:** OrgLoop state machine

---

## 📝 Key Files

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent identity, SOPs, safety rules |
| `TOOLS.md` | Linear API config, credentials |
| `MEMORY.md` | Long-term memory (private) |
| `memory/YYYY-MM-DD.md` | Daily logs |
| `~/.orgloop/state.json` | OrgLoop state |
| `~/.openclaw/agents/*/agent.md` | Individual agent configs |

---

## 🚀 Success Metrics

### Program Manager
- Time from intake to Linear issue: <5 minutes
- Analysis quality: English, critical, prioritized
- Issue metadata: Complete (title, desc, labels, priority)

### Squad Agents
- Code quality: Production-ready
- Test coverage: Validated locally before commit
- Documentation: README + implementation notes
- Delivery time: Within estimate ±20%

### System Overall
- Issue completion rate: >80%
- Manual intervention: <10% of issues
- Client satisfaction: Deliverables match requirements

---

## 🔒 Safety & Constraints

### Program Manager
- **NEVER execute tasks directly** - only coordinate
- **NEVER write code** - that's squad agents' job
- **NEVER deploy** - focus on issue creation & routing

### Squad Agents
- Test 3x locally before pushing
- Never commit secrets or credentials
- Always update Linear issue status
- Document all decisions in code comments

### System
- No destructive operations without confirmation
- All GitHub repos under tony-vtkl org
- Linear issues are source of truth
- Memory files track long-term context

---

## 📖 Related Documentation

- `01-PM-WORKFLOW.md` - Program Manager detailed process
- `02-SQUAD-EXECUTION.md` - Squad agent execution flow
- `03-LINEAR-INTEGRATION.md` - Linear API usage
- `04-INTAKE-FORMATS.md` - Request parsing patterns
- `05-TROUBLESHOOTING.md` - Common issues & fixes

---

**Version:** 1.0  
**Last Updated:** March 11, 2026  
**System Status:** Production (VTK-108-117 active)
