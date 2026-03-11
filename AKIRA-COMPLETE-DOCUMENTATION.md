# Akira AI PMO - Complete Documentation

**All-in-One: Comprehensive workflow documentation for the Akira AI-powered Program Management Office system.**

**Version:** 1.0  
**Created:** March 11, 2026  
**Total Size:** 70KB across 7 original documents  
**Repository:** https://github.com/tony-vtkl/akira-ai-pmo-docs

---

# Table of Contents

1. [System Overview](#1-system-overview)
2. [Program Manager Workflow](#2-program-manager-workflow)
3. [Squad Agent Execution](#3-squad-agent-execution)
4. [Linear Integration](#4-linear-integration)
5. [Intake Formats](#5-intake-formats)
6. [Troubleshooting](#6-troubleshooting)

---

# 1. System Overview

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

# 2. Program Manager Workflow

## 🎯 Core Responsibility

**Transform natural language requests into actionable Linear issues that trigger automated execution.**

**KEY RULE:** The PM agent **NEVER executes tasks directly**. PM only:
1. Reads & analyzes requests
2. Creates Linear issues
3. Routes to squad agents
4. Monitors completion

---

## 📋 Step-by-Step Workflow

### Step 1: Request Reception

**Input Channels:**
- Slack `#aipmo-intake`
- Direct messages
- Email forwards
- Voice note transcripts

**Initial Actions:**
```bash
1. Read TOOLS.md (Linear API config)
2. Read memory/YYYY-MM-DD.md (today + yesterday)
3. Load AGENTS.md (identity & SOPs)
```

---

### Step 2: Request Parsing

**Extract:**
- **What:** What needs to be built/fixed/changed?
- **Why:** Business value, user impact, urgency?
- **Context:** Related systems, dependencies, constraints?

**Output Format:**
```markdown
## Request Analysis

**What:**
[Clear description of deliverable]

**Why:**
[Business justification, user impact]

**Context:**
[Technical dependencies, related issues]

**Estimate:**
[Complexity: Low/Medium/High, Time: Hours/Days]
```

---

### Step 3: Critical Analysis (English)

**⚠️ CRITICAL: All analysis MUST be in English, not Portuguese**

**Framework:**
```
1. VALUE ASSESSMENT
   - Who benefits? (users, team, client)
   - Revenue impact? (direct/indirect)
   - Strategic alignment?

2. EFFORT ESTIMATION
   - Complexity: Low (1-4h), Medium (4-8h), High (8+h)
   - Dependencies: What's needed first?
   - Risk factors: What could go wrong?

3. PARETO PRIORITIZATION
   - High Value ∩ Low Effort = URGENT
   - High Value ∩ High Effort = HIGH
   - Low Value ∩ Low Effort = NORMAL
   - Low Value ∩ High Effort = LOW (question if worth doing)
```

**Example Analysis:**
```markdown
## Critical Analysis

**Value:** HIGH
- Blocks client deliverable (Kingdom/Deloitte)
- Affects 1,000+ daily active users
- Required for Q1 milestone

**Effort:** MEDIUM
- 4-6 hours estimate
- Requires TypeScript knowledge
- No external dependencies

**Priority:** URGENT (High Value ∩ Medium Effort)
- Client waiting on deliverable
- Clear requirements
- Technical path known

**Recommendation:** Route to Beta squad immediately
```

---

### Step 4: Squad Assignment

**Decision Matrix:**

```
ALPHA: Complex Infrastructure
├─ Multiple interconnected systems
├─ Full-stack applications
├─ Architecture decisions required
├─ 8+ hour estimate
└─ Examples: Mobile emulation, multi-service apps

BETA: Backend Specialized
├─ API development
├─ Data pipelines
├─ Integration work
├─ 4-8 hour estimate
└─ Examples: Embeddings API, grant pipeline

GAMMA: Frontend & Polish
├─ UI improvements
├─ Documentation
├─ Bug fixes
├─ <4 hour estimate
└─ Examples: Dashboard pagination, CSS fixes
```

**If Uncertain:**
- Default to **Beta** (most versatile)
- Escalate complex architecture to **Alpha**
- Defer simple polish to **Gamma**

---

### Step 5: Linear Issue Creation

**Using Linear GraphQL API:**

```bash
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation CreateIssue($title: String!, $description: String, $teamId: String!, $stateId: String, $priority: Int, $labelIds: [String!]) { issueCreate(input: { title: $title, description: $description, teamId: $teamId, stateId: $stateId, priority: $priority, labelIds: $labelIds }) { success issue { id identifier title url } } }",
    "variables": {
      "title": "VTK-XXX: [Clear deliverable title]",
      "description": "[Analysis + context + acceptance criteria]",
      "teamId": "de650b93-77f0-439d-a11f-de87c62c6f6d",
      "stateId": "bf5f1fbc-ff4b-4d75-87d6-68f2c6e8e8c7",
      "priority": 1,
      "labelIds": ["<squad-label-id>", "sprint-planned"]
    }
  }'
```

**Issue Template:**

```markdown
# [VTK-XXX] [Clear Deliverable Title]

## Context
[Why this matters, who requested it, business value]

## Requirements
- [ ] Requirement 1
- [ ] Requirement 2
- [ ] Requirement 3

## Technical Approach
[High-level approach, key decisions, constraints]

## Acceptance Criteria
- [ ] Criterion 1 (how to verify)
- [ ] Criterion 2 (how to verify)
- [ ] Criterion 3 (how to verify)

## Resources
- Related issue: VTK-XXX
- Documentation: [link]
- Design: [link]

## Estimate
[X hours / Y days]

## Squad Assignment
[Alpha/Beta/Gamma + rationale]

---

**Created by:** Akira PM Agent
**Analysis Date:** YYYY-MM-DD
**Priority:** [Urgent/High/Normal/Low]
```

---

### Step 6: Issue State Transition

**Move to Todo:**

```bash
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation UpdateIssue($id: String!, $stateId: String!) { issueUpdate(id: $id, input: { stateId: $stateId }) { success issue { id state { name } } } }",
    "variables": {
      "id": "[issue-id]",
      "stateId": "bf5f1fbc-ff4b-4d75-87d6-68f2c6e8e8c7"
    }
  }'
```

**This triggers OrgLoop → spawns squad agent**

---

### Step 7: Slack Response

**Format:**

```markdown
✅ **Issue Created: VTK-XXX**

**Title:** [Deliverable name]
**Squad:** [Alpha/Beta/Gamma]
**Priority:** [Level]
**Estimate:** [Time]

**What happens next:**
1. Issue moved to Todo → OrgLoop detects it
2. Squad [X] agent spawns automatically
3. Agent will:
   - Create/clone repo
   - Write code
   - Test & commit
   - Update Linear
4. You'll be notified when done (link + status)

**Linear:** [issue URL]

---

**PM Agent Status:** Issue creation complete. Squad agent will handle execution.
```

---

### Step 8: Monitoring (Passive)

**PM does NOT:**
- ❌ Check on squad agent progress
- ❌ Write code or files
- ❌ Deploy anything
- ❌ Update issue status manually

**PM ONLY:**
- ✅ Responds to questions from squad agents
- ✅ Clarifies requirements if asked
- ✅ Updates memory files with learnings

---

## 🔧 Linear API Reference

### State IDs
```json
{
  "Todo": "bf5f1fbc-ff4b-4d75-87d6-68f2c6e8e8c7",
  "In Progress": "ea758352-a498-4d10-af31-29e6b872c8ee",
  "In Review": "2f6799eb-f332-4131-974c-020c2a001a1b",
  "Done": "2bae8cba-73ae-4542-9511-badd831b9540",
  "Backlog": "6f127d8a-9c12-4fb8-9d0f-720cdce32dbf"
}
```

### Label IDs
```json
{
  "Squad Alpha": "d23c895b-323c-47bd-990f-98d4b97022ea",
  "Squad Beta": "9685f0dd-0ab8-44a1-b4ed-190ed6b88d76",
  "Squad Gamma": "c46fd7ec-99b2-4bad-b753-928bc5b8f0ce",
  "sprint-planned": "77c8b5cd-77a0-49f3-a540-965f8b4b0928"
}
```

### Priority Levels
```json
{
  "Urgent": 1,
  "High": 2,
  "Normal": 3,
  "Low": 4
}
```

---

## 🚨 Common Mistakes to Avoid

### ❌ WRONG: PM Executes Task
```
User: "Build a dashboard"
PM: *starts creating files and writing code*
```

### ✅ RIGHT: PM Creates Issue
```
User: "Build a dashboard"
PM: 
1. Analyzes requirements
2. Creates Linear issue VTK-XXX
3. Assigns to Beta squad
4. Moves to Todo
5. Responds: "Issue created, Beta agent will build it"
```

---

### ❌ WRONG: Portuguese Analysis
```markdown
## Análise Crítica
**Valor:** Alto
**Esforço:** Médio
```

### ✅ RIGHT: English Analysis
```markdown
## Critical Analysis
**Value:** HIGH
**Effort:** MEDIUM
```

---

### ❌ WRONG: Vague Issue Title
```
"Fix the thing"
"Update system"
```

### ✅ RIGHT: Clear Deliverable
```
"VTK-112: Implement BYO Embeddings API for Kingdom Client"
"VTK-113: Add Mobile Browser Emulation to Kindo Platform"
```

---

## 📊 Success Checklist

Before marking intake complete, verify:

- [ ] Request fully understood (What, Why, Context)
- [ ] Critical analysis complete (Value, Effort, Priority) **in English**
- [ ] Squad assigned (Alpha/Beta/Gamma with rationale)
- [ ] Linear issue created with:
  - [ ] Clear title (VTK-XXX: [Deliverable])
  - [ ] Detailed description
  - [ ] Requirements list
  - [ ] Acceptance criteria
  - [ ] Squad label
  - [ ] Priority set
  - [ ] Estimate included
- [ ] Issue moved to Todo state
- [ ] Slack response sent with Linear URL
- [ ] Memory updated (memory/YYYY-MM-DD.md)

**If ALL checked:** ✅ PM work complete. Squad agent will execute.

---

# 3. Squad Agent Execution

## 🎯 Squad Roles & Specializations

### Alpha Squad
**Specialty:** Complex Infrastructure & Full-Stack

**Assigned When:**
- Multiple interconnected systems
- Architecture decisions required
- Full-stack applications
- 8+ hour estimate
- High technical complexity

**Examples:**
- VTK-113: Mobile browser emulation system
- VTK-110: LLM-based context compression
- Multi-service architectures

### Beta Squad
**Specialty:** Backend APIs & Specialized Systems

**Assigned When:**
- API development
- Data pipelines
- Integration work
- Specialized algorithms
- 4-8 hour estimate

**Examples:**
- VTK-112: BYO Embeddings API
- VTK-111: Migration infrastructure
- Grant discovery pipeline

### Gamma Squad
**Specialty:** Frontend, Documentation & Polish

**Assigned When:**
- UI improvements
- Documentation updates
- Bug fixes
- CSS/styling
- <4 hour estimate

**Examples:**
- VTK-108: Dashboard pagination
- README updates
- Visual polish

---

## 🔄 Execution Workflow

### Stage 1: Issue Detection

**Trigger:** OrgLoop detects Linear issue moved to Todo

**OrgLoop Process:**
```json
{
  "issueId": "VTK-XXX",
  "state": "Todo",
  "labels": ["Squad Beta"],
  "action": "spawn_agent",
  "agent": "squad-beta"
}
```

---

### Stage 2: Context Loading

**Agent Reads:**
1. Linear issue (full description)
2. Related issues (links in description)
3. GitHub repo (if specified)
4. Documentation (if linked)

---

### Stage 3: Planning

**Agent Creates Plan:**

```markdown
# Execution Plan - VTK-XXX

## Approach
[High-level strategy]

## Tasks
1. [ ] Setup: Clone/create repo, install dependencies
2. [ ] Core Implementation: [Main feature]
3. [ ] Testing: Unit tests, integration tests
4. [ ] Documentation: README, code comments
5. [ ] Deployment: Push to GitHub, deploy if needed

## File Structure
project/
├── src/
│   ├── main.ts
│   └── utils.ts
├── tests/
│   └── main.test.ts
├── package.json
└── README.md

## Estimated Time
[X hours based on task breakdown]
```

---

### Stage 4: Implementation

**Testing Checklist (CRITICAL):**
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual smoke test successful
- [ ] No errors in console
- [ ] Meets acceptance criteria

**Victor's Rule:** Test 3x locally before committing!

---

### Stage 5: Code Quality

**Before Committing:**

1. **Code Review (Self)**
   - [ ] Follows project conventions
   - [ ] No hardcoded secrets
   - [ ] Comments explain complex logic
   - [ ] Error handling present

2. **Documentation**
   - [ ] README.md updated
   - [ ] API docs (if applicable)
   - [ ] Code comments on non-obvious parts
   - [ ] Example usage provided

---

### Stage 6: Version Control

**Git Workflow:**

```bash
# Commit with meaningful message
git commit -m "VTK-XXX: [Feature description]

- Implemented [main feature]
- Added tests for [functionality]
- Updated documentation

Resolves VTK-XXX"

# Push to GitHub
git push -u origin main
```

---

### Stage 7: Deployment (If Required)

**After Deploy:**
- [ ] Test production URL
- [ ] Verify all features work
- [ ] Check logs for errors
- [ ] Update Linear with live URL

---

### Stage 8: Linear Update

**Move to Review:**

```graphql
mutation {
  issueUpdate(
    id: "issue-id",
    input: { stateId: "in-review-state-id" }
  ) {
    success
  }
}
```

**Add Comment with Deliverables:**

```markdown
✅ Implementation Complete

**Deliverables:**
- GitHub: [repo-url]
- Live URL: [prod-url]
- Documentation: [docs-url]

**Testing:**
- [x] Unit tests passing
- [x] Integration tests passing
- [x] Manual verification complete

**Next Steps:**
Ready for review and QA.
```

---

### Stage 9: Verification & Done

**After Review Approved:**

```graphql
mutation {
  issueUpdate(
    id: "issue-id",
    input: { stateId: "done-state-id" }
  ) {
    success
  }
}
```

---

## 🚨 Error Handling

### Blocked Issues

**If Agent Can't Proceed:**

```markdown
⚠️ **BLOCKED**

**Reason:** [Clear explanation]

**Needed to Unblock:**
- [ ] [Specific information/decision]
- [ ] [Access/credentials]
- [ ] [Clarification on requirement]

**Impact:** Cannot proceed until resolved

**Recommendation:** [What should happen next]
```

---

### Testing Failures

**If Tests Fail:**

1. **Don't commit broken code**
2. **Debug locally**
3. **Iterate until passing**
4. **Only then commit**

**Victor's Rule Applies:** Test 3x locally before pushing!

---

# 4. Linear Integration

## 🔧 Configuration

### API Credentials

```bash
Linear Team: Vtkl (VTK)
Team ID: de650b93-77f0-439d-a11f-de87c62c6f6d
API Key: lin_api_YOUR_LINEAR_API_KEY_HERE
GraphQL Endpoint: https://api.linear.app/graphql
```

---

## 📊 State Machine

### Workflow States

```
┌─────────┐
│ Backlog │ (Ideas, future work)
└────┬────┘
     │
     ▼
┌─────────┐
│  Todo   │ ←── PM Agent moves here (triggers OrgLoop)
└────┬────┘
     │
     ▼
┌──────────────┐
│ In Progress  │ ←── Squad agent starts work
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  In Review   │ ←── Code ready, needs QA
└──────┬───────┘
       │
       ▼
┌──────────────┐
│     Done     │ ←── Delivered & verified
└──────────────┘
```

### State IDs

```json
{
  "Backlog": "6f127d8a-9c12-4fb8-9d0f-720cdce32dbf",
  "Todo": "bf5f1fbc-ff4b-4d75-87d6-68f2c6e8e8c7",
  "In Progress": "ea758352-a498-4d10-af31-29e6b872c8ee",
  "In Review": "2f6799eb-f332-4131-974c-020c2a001a1b",
  "Done": "2bae8cba-73ae-4542-9511-badd831b9540"
}
```

---

## 🏷️ Labels

### Squad Labels

```json
{
  "Squad Alpha": "d23c895b-323c-47bd-990f-98d4b97022ea",
  "Squad Beta": "9685f0dd-0ab8-44a1-b4ed-190ed6b88d76",
  "Squad Gamma": "c46fd7ec-99b2-4bad-b753-928bc5b8f0ce"
}
```

---

## 📝 Priority Levels

```json
{
  "Urgent": 1,
  "High": 2,
  "Normal": 3,
  "Low": 4
}
```

---

## 🔌 API Operations

### 1. Create Issue

**Query:**
```graphql
mutation CreateIssue(
  $title: String!
  $description: String
  $teamId: String!
  $stateId: String
  $priority: Int
  $labelIds: [String!]
) {
  issueCreate(
    input: {
      title: $title
      description: $description
      teamId: $teamId
      stateId: $stateId
      priority: $priority
      labelIds: $labelIds
    }
  ) {
    success
    issue {
      id
      identifier
      title
      url
    }
  }
}
```

---

### 2. Update Issue State

**Query:**
```graphql
mutation UpdateIssueState(
  $id: String!
  $stateId: String!
) {
  issueUpdate(
    id: $id
    input: { stateId: $stateId }
  ) {
    success
    issue {
      id
      state {
        name
      }
    }
  }
}
```

---

### 3. Add Comment

**Query:**
```graphql
mutation CreateComment(
  $issueId: String!
  $body: String!
) {
  commentCreate(
    input: {
      issueId: $issueId
      body: $body
    }
  ) {
    success
    comment {
      id
      createdAt
    }
  }
}
```

---

## 🔄 OrgLoop Integration

### How It Works

**OrgLoop monitors Linear webhooks or polls for state changes:**

1. **Detect Change:**
   ```json
   {
     "event": "issue.update",
     "issueId": "VTK-123",
     "oldState": "Backlog",
     "newState": "Todo",
     "labels": ["Squad Beta"]
   }
   ```

2. **Parse Squad Assignment:**
   ```javascript
   if (newState === "Todo" && labels.includes("Squad Beta")) {
     spawnAgent("squad-beta", { issueId: "VTK-123" });
   }
   ```

3. **Spawn Agent:**
   ```bash
   openclaw run ~/.openclaw/agents/squad-beta/agent/agent.md \
     --context "Linear Issue: VTK-123"
   ```

---

## 📋 Issue Template

### Standard Issue Format

```markdown
# VTK-XXX: [Clear Deliverable Title]

## Context
[Why this work is needed, who requested it, business value]

**Client:** [If external client]
**Requestor:** [Person who asked]
**Priority Rationale:** [Why this priority level]

## Requirements
- [ ] Requirement 1
- [ ] Requirement 2
- [ ] Requirement 3

## Technical Approach
[High-level technical strategy, key decisions]

**Tech Stack:**
- [Languages/frameworks]
- [Key libraries]
- [Infrastructure]

## Acceptance Criteria
- [ ] Criterion 1 (how to verify)
- [ ] Criterion 2 (how to verify)
- [ ] Criterion 3 (how to verify)

## Resources
- **Related Issue:** VTK-XXX
- **Documentation:** [link]
- **GitHub Repo:** [link]

## Estimate
[X hours / Y days]

## Squad Assignment
**Assigned:** [Alpha/Beta/Gamma]
**Rationale:** [Why this squad]

---

**Created by:** Akira PM Agent  
**Analysis Date:** YYYY-MM-DD  
**Priority:** [Urgent/High/Normal/Low]
```

---

# 5. Intake Formats

## 📥 Input Channels

### 1. Slack #aipmo-intake

**Format:**
```
@akira [request description]
```

**Examples:**
```
@akira Build a grant discovery dashboard for PATH.org

@akira Fix the pagination bug in the alerts dashboard

@akira Create API endpoint for custom embeddings
```

---

### 2. Direct Messages

**Examples:**
```
Can you help me build a reporting system?

Need to implement BYO embeddings for Kindo

The mobile browser isn't working, can you fix it?
```

---

### 3. Email Forwards

**Format:**
```
From: client@company.com
Subject: Feature Request

[Request details]
```

---

## 🔍 Parsing Patterns

### Pattern 1: Feature Request

**Input:**
```
Build a dashboard for PATH grant opportunities with filters
and analytics
```

**Parsed:**
```markdown
**Type:** Feature Request
**What:** Grant opportunities dashboard
**Who:** PATH.org
**Components:**
- Data source (grant opportunities)
- Filtering system
- Analytics/visualizations
- Dashboard UI
```

---

### Pattern 2: Bug Fix

**Input:**
```
The pagination on the alerts dashboard is broken
```

**Parsed:**
```markdown
**Type:** Bug Fix
**What:** Pagination not working
**Where:** Alerts dashboard
**Expected:** 10 items per page
**Current:** All items displayed
```

---

### Pattern 3: Integration Request

**Input:**
```
Add support for BYO embeddings in Kindo
```

**Parsed:**
```markdown
**Type:** Integration/Enhancement
**What:** Custom embeddings support
**Where:** Kindo platform
**Client:** Kingdom (Deloitte)
```

---

## 🧩 Ambiguity Resolution

### Ambiguous Request

**Input:**
```
Make the system faster
```

**PM Agent Response:**
```
I need more details:

1. Which system?
2. What's slow?
3. How slow? (current vs expected)
4. Any specific scenarios?

Can you provide:
- System/component name
- Current performance metrics
- Target performance
```

---

## 🎯 Priority Inference

### Urgent (Priority 1)

**Indicators:**
- "Blocking", "client waiting", "production down"
- External client dependency
- Revenue impact

### High (Priority 2)

**Indicators:**
- "Important", "needed for milestone"
- Planned feature for current sprint
- High user impact

### Normal (Priority 3)

**Indicators:**
- Standard feature request
- No explicit urgency
- Medium user impact

### Low (Priority 4)

**Indicators:**
- "Nice to have", "when you have time"
- Cosmetic changes
- Edge case handling

---

## 🚨 Red Flags

### Requests to REJECT/DEFER

**Insufficient Information:**
```
Do the thing
Make it better
```
**Action:** Ask clarifying questions

**Out of Scope:**
```
Build entire ERP system
Redesign all of Kindo
```
**Action:** Break down or defer

**Dangerous Requests:**
```
Delete all production data
Disable authentication
```
**Action:** Confirm intent, explain risks

---

# 6. Troubleshooting

## 🚨 PM Agent Issues

### Issue: PM Agent Executing Tasks Directly

**Symptom:**
PM Agent starts writing code, creating files, or deploying

**Fix:**
Remind in AGENTS.md:
```markdown
## YOU ARE THE PM AGENT — NOT AN EXECUTOR
You NEVER execute tasks directly.
Your job: Create Linear issues, route to squads.
```

---

### Issue: Analysis in Portuguese

**Symptom:**
```markdown
## Análise Crítica
**Valor:** Alto
```

**Fix:**
Add to PM agent prompt:
```markdown
⚠️ CRITICAL: All analysis MUST be in English
```

---

### Issue: Vague Issue Titles

**Symptom:**
```
VTK-XXX: Fix bug
VTK-XXX: Update system
```

**Fix:**
Enforce template:
```
VTK-XXX: [Action] [Component] [Purpose]

✅ VTK-112: Implement BYO Embeddings API for Kingdom Client
```

---

## 🔧 Squad Agent Issues

### Issue: Agent Not Spawning

**Diagnosis:**
```bash
# Check OrgLoop status
cat ~/.orgloop/state.json

# Check process
ps aux | grep orgloop
```

**Fix:**
1. **OrgLoop not running:**
   ```bash
   orgloop start
   ```

2. **Issue missing squad label:**
   - Open Linear
   - Add squad label
   - Save

---

### Issue: Tests Failing

**Fix:**
1. **Missing dependencies:**
   ```bash
   npm install
   ```

2. **Environment variables:**
   ```bash
   # Check .env exists
   # Verify all required vars
   ```

3. **Debug & fix:**
   ```bash
   npm test -- --verbose
   ```

**Victor's Rule:** Test 3x before committing!

---

### Issue: Deploy Fails

**Fix:**
1. **Build locally first:**
   ```bash
   npm run build
   npm start
   ```

2. **Check env vars:**
   - Platform dashboard
   - Add missing variables

3. **Check logs:**
   ```bash
   vercel logs [url]
   ```

---

## 📊 Linear Integration Issues

### Issue: 401 Unauthorized

**Symptom:**
```json
{ "errors": [{ "message": "Unauthorized" }] }
```

**Fix:**
1. Check API key in TOOLS.md
2. Test with curl:
   ```bash
   curl -X POST https://api.linear.app/graphql \
     -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
     -d '{"query": "{ viewer { name } }"}'
   ```

---

### Issue: State ID Not Working

**Fix:**
Query current state IDs:
```graphql
query {
  team(id: "de650b93-77f0-439d-a11f-de87c62c6f6d") {
    states {
      nodes {
        id
        name
      }
    }
  }
}
```

Update TOOLS.md if changed

---

## 🔍 General Debugging

### Enable Verbose Logging

```bash
export OPENCLAW_LOG_LEVEL=debug
openclaw run program-manager
```

### Check System Health

```bash
# 1. OpenClaw status
openclaw status

# 2. OrgLoop status
ps aux | grep orgloop

# 3. Active agents
openclaw agents list

# 4. Linear connectivity
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: [api-key]" \
  -d '{"query": "{ viewer { name } }"}'

# 5. GitHub auth
gh auth status
```

---

## 🆘 Emergency Procedures

### Reset Everything

```bash
# 1. Kill all agents
openclaw agents kill --all

# 2. Stop OrgLoop
orgloop stop

# 3. Clear state
rm ~/.orgloop/state.json

# 4. Restart
orgloop start

# 5. Manually respawn failed issues
# Move back to Todo in Linear
```

---

## 📞 Escalation

### When to Escalate

- System down >1 hour
- Data loss or corruption
- Security incident
- Repeated failures

### Who to Contact

- **Technical:** Victor (victor@vtkl.ai)
- **Linear:** Linear support + VTKL admin
- **GitHub:** GitHub support + tony-vtkl admin

---

## 📚 Key Files Reference

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent identity & SOPs |
| `TOOLS.md` | API credentials |
| `MEMORY.md` | Long-term memory |
| `memory/YYYY-MM-DD.md` | Daily logs |
| `~/.orgloop/state.json` | OrgLoop state |

---

## 🔑 Key Commands

```bash
openclaw status          # System health
openclaw agents list     # Active agents
openclaw logs [id]       # Agent logs
orgloop start/stop       # OrgLoop control
gh auth status          # GitHub auth
```

---

# End of Documentation

**Version:** 1.0  
**Created:** March 11, 2026  
**Owner:** Akira AI PMO System  
**Repository:** https://github.com/tony-vtkl/akira-ai-pmo-docs

**Total Pages:** Combined from 7 source documents  
**Total Size:** ~70KB

---

For individual section files, see:
- 00-OVERVIEW.md
- 01-PM-WORKFLOW.md
- 02-SQUAD-EXECUTION.md
- 03-LINEAR-INTEGRATION.md
- 04-INTAKE-FORMATS.md
- 05-TROUBLESHOOTING.md
- README.md
