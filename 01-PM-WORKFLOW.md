# Program Manager Workflow - Detailed Process

**Role:** Operations Commander - Coordinate, don't execute

---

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

## 🔄 Iteration & Learning

**After Each Issue:**

Update `memory/YYYY-MM-DD.md`:
```markdown
## VTK-XXX: [Title]

**Request:** [Original ask]
**Analysis:** [Value/Effort/Priority]
**Squad:** [Alpha/Beta/Gamma]
**Outcome:** [Completed/Blocked/Needs revision]

**Lessons:**
- [What worked well]
- [What to improve next time]
```

**Weekly Review:**

Update `MEMORY.md` with:
- Patterns in successful assignments
- Common bottlenecks
- Improved analysis techniques

---

**Version:** 1.0  
**Last Updated:** March 11, 2026  
**Owner:** Akira PM Agent
