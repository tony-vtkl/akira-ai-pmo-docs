# Intake Formats - Request Parsing Patterns

**How PM Agent processes different types of requests.**

---

## 📥 Input Channels

### 1. Slack #aipmo-intake
**Most Common Channel**

**Format:**
```
@akira [request description]
```

**Examples:**
```
@akira Build a grant discovery dashboard for PATH.org

@akira Fix the pagination bug in the alerts dashboard

@akira Create API endpoint for custom embeddings in Kingdom client
```

---

### 2. Direct Messages
**For Private/Sensitive Requests**

**Format:**
```
[Natural language request]
```

**Examples:**
```
Can you help me build a reporting system for Q1 metrics?

Need to implement BYO embeddings for the Kindo platform

The mobile browser isn't working, can you fix it?
```

---

### 3. Email Forwards
**External Client Requests**

**Format:**
```
From: client@company.com
Subject: Feature Request

[Request details]
```

**PM Agent:**
1. Extracts key information
2. Identifies stakeholder
3. Prioritizes based on client importance
4. Creates issue with "Client: [Company]" in context

---

### 4. Voice Notes (Transcribed)
**Quick Verbal Requests**

**Format:**
```
[Transcribed audio]
```

**Example:**
```
Hey, so I was thinking we should build that grant pipeline
thing for PATH that we talked about. It needs to pull from
Grants.gov and filter for health nonprofits. Can you get
Beta squad on this?
```

**PM Agent:**
1. Parses informal language
2. Extracts requirements
3. Clarifies ambiguity (if needed)
4. Formalizes into structured issue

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

**Questions:**
- Data source? (Grants.gov API?)
- Filters? (deadline, amount, funder?)
- Analytics? (charts, stats?)
```

---

### Pattern 2: Bug Fix

**Input:**
```
The pagination on the alerts dashboard is broken, showing
all results instead of 10 per page
```

**Parsed:**
```markdown
**Type:** Bug Fix
**What:** Pagination not working
**Where:** Alerts dashboard
**Symptom:** Shows all results instead of paginated view
**Expected:** 10 items per page
**Current:** All items displayed

**Questions:**
- Which environment? (dev/prod?)
- Recent changes?
- Repro steps?
```

---

### Pattern 3: Integration Request

**Input:**
```
Add support for BYO (bring your own) embeddings in Kindo
so Kingdom can use their custom OpenAI embedding models
```

**Parsed:**
```markdown
**Type:** Integration/Enhancement
**What:** Custom embeddings support
**Where:** Kindo platform
**Client:** Kingdom (Deloitte)
**Use Case:** Custom OpenAI embedding models

**Requirements:**
- API to accept custom embedding model
- Integration with existing Kindo workflow
- Client-specific configuration

**Questions:**
- API format?
- Authentication?
- Backward compatibility needed?
```

---

### Pattern 4: Infrastructure/DevOps

**Input:**
```
Set up mobile browser emulation for Kindo agents so they
can interact with web UIs that require mobile headers
```

**Parsed:**
```markdown
**Type:** Infrastructure
**What:** Mobile browser emulation
**Where:** Kindo agent runtime
**Purpose:** Interact with mobile-only web UIs

**Requirements:**
- Emulate mobile user agents
- Handle mobile-specific headers
- Work with existing Kindo agents

**Technical:**
- Playwright/Puppeteer?
- Device profiles?
- Headless operation?
```

---

### Pattern 5: Documentation Request

**Input:**
```
Create documentation for the Akira AI PMO workflow process
```

**Parsed:**
```markdown
**Type:** Documentation
**What:** Akira AI PMO workflow docs
**Scope:**
- System overview
- PM agent workflow
- Squad execution
- Linear integration
- Intake formats

**Deliverables:**
- MD files
- Architecture diagrams (ASCII)
- Examples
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
I need more details to create an actionable issue:

1. Which system? (dashboard, API, agent runtime?)
2. What's slow? (page load, API response, processing?)
3. How slow? (current timing vs expected?)
4. Any specific scenarios? (large datasets, peak traffic?)

Can you provide:
- System/component name
- Current performance metrics
- Target performance
- Impact (who's affected, how often)
```

---

### Vague Requirements

**Input:**
```
Build something for PATH
```

**PM Agent Response:**
```
I can help! A few questions to scope this properly:

1. What does PATH need? (dashboard, API, report, tool?)
2. What problem does it solve? (grant discovery, tracking, reporting?)
3. Who will use it? (PATH staff, external partners?)
4. Any specific requirements? (data sources, features, constraints?)
5. Timeline? (urgent, this week, this month?)

Once I have these details, I can:
- Estimate effort
- Assign appropriate squad
- Create a detailed issue
```

---

### Multi-Part Request

**Input:**
```
Build a grant pipeline that fetches from Grants.gov,
filters for PATH profile, scores opportunities, stores
in Vercel Blob, and displays in a Streamlit dashboard
with analytics
```

**PM Agent Approach:**

**Option A: Single Issue (If Tightly Coupled)**
```markdown
VTK-XXX: PATH Grant Discovery System (End-to-End)

**Components:**
1. Backend pipeline (Beta squad, 6-8h)
2. Frontend dashboard (Beta squad, 4-6h)

**Total Estimate:** 10-14 hours (Beta squad)
```

**Option B: Multiple Issues (If Independent)**
```markdown
VTK-XXX: PATH Grant Pipeline (Backend)
- Grants.gov adapter
- PATH filtering
- Scoring engine
- Vercel Blob sync
**Squad:** Beta, 6-8h

VTK-YYY: PATH Grant Dashboard (Frontend)
- Streamlit UI
- Filters & analytics
- Vercel Blob integration
**Squad:** Beta, 4-6h
**Depends on:** VTK-XXX
```

---

## 📝 Context Extraction

### Required Information

For every request, extract:

1. **What:** Clear deliverable
2. **Why:** Business value
3. **Who:** Stakeholder/user
4. **When:** Urgency/deadline
5. **How:** Technical constraints

### Optional (But Helpful)

- **Budget:** Time/resource constraints
- **Dependencies:** Other systems/issues
- **Success Metrics:** How to measure success
- **Risks:** What could go wrong

---

## 🎯 Priority Inference

### Urgent (Priority 1)

**Indicators:**
- "Blocking", "client waiting", "production down"
- External client dependency
- Revenue impact
- Security issue

**Examples:**
```
Client is blocked waiting for this API
Production bug affecting all users
Security vulnerability discovered
```

---

### High (Priority 2)

**Indicators:**
- "Important", "needed for milestone", "sprint goal"
- Planned feature for current sprint
- High user impact
- Strategic value

**Examples:**
```
Needed for Q1 roadmap deliverable
Affects 1000+ users
Competitive differentiator
```

---

### Normal (Priority 3)

**Indicators:**
- Standard feature request
- No explicit urgency
- Medium user impact
- Incremental improvement

**Examples:**
```
Add new filter to dashboard
Improve documentation
Refactor for maintainability
```

---

### Low (Priority 4)

**Indicators:**
- "Nice to have", "when you have time", "polish"
- Cosmetic changes
- Edge case handling
- Future optimization

**Examples:**
```
Polish UI animations
Add Easter egg
Optimize cold start time
```

---

## 🚨 Red Flags

### Requests to REJECT/DEFER

**Insufficient Information:**
```
Do the thing
Make it better
Fix it
```
**Action:** Ask clarifying questions

**Out of Scope:**
```
Build entire ERP system
Redesign all of Kindo
Solve P vs NP
```
**Action:** Break down into phases or defer

**Contradictory Requirements:**
```
Make it faster and add 10 new features
Keep it simple and add complex analytics
Do it in 1 hour but make it perfect
```
**Action:** Clarify priorities, discuss tradeoffs

**Dangerous Requests:**
```
Delete all production data
Disable authentication
Remove error handling
```
**Action:** Confirm intent, explain risks, require explicit approval

---

## 📊 Quality Checklist

Before creating Linear issue, verify:

- [ ] **What** is clear and specific
- [ ] **Why** provides business context
- [ ] **Who** identifies stakeholder
- [ ] **When** indicates priority/urgency
- [ ] **How** (technical approach) is feasible
- [ ] Requirements are testable
- [ ] Acceptance criteria are verifiable
- [ ] Estimate is realistic
- [ ] Squad assignment is appropriate

---

## 🔄 Feedback Loop

### If Request is Unclear

**Template:**
```
Thanks for the request! I need a bit more info to create a proper issue:

**What I understand:**
- [Summary of what you parsed]

**What I need:**
1. [Specific question 1]
2. [Specific question 2]
3. [Specific question 3]

Once I have these details, I can:
- Provide accurate estimate
- Assign to appropriate squad
- Create a detailed Linear issue

Reply here or DM me!
```

---

### If Estimate Seems Large

**Template:**
```
Based on the requirements, this looks like a [X-Y hour] effort.

**Breakdown:**
- [Component 1]: X hours
- [Component 2]: Y hours
- [Testing/docs]: Z hours

**Options to reduce scope:**
1. [Simplification option 1]
2. [Phase 1 vs Phase 2 approach]
3. [MVP vs full feature]

Would you like to:
- Proceed with full scope?
- Simplify to [specific option]?
- Break into multiple issues?
```

---

## 📖 Examples

### Example 1: Well-Formed Request

**Input:**
```
@akira Build a grant discovery dashboard for PATH.org

Context: PATH is a global health nonprofit. They need a way
to discover relevant grants from Grants.gov filtered for
their 501(c)(3) status and health focus areas (vaccines,
maternal health, etc).

Requirements:
- Pull from Grants.gov API
- Filter for nonprofit eligibility
- Score by mission fit
- Display in interactive dashboard
- Budget: $100K-$50M grant capacity

Timeline: Demo needed in 2 days
```

**PM Agent Response:**
```
✅ **Issue Created: VTK-112**

**What:** PATH grant discovery dashboard
**Why:** Enable PATH to find relevant funding opportunities
**Squad:** Beta (specialized data pipeline + dashboard)
**Priority:** High (client demo in 2 days)
**Estimate:** 10-12 hours

**Approach:**
1. Backend: Grant pipeline with PATH-specific filters
2. Frontend: Streamlit dashboard with filters/analytics
3. Data: Sample data + Grants.gov API integration

**Linear:** https://linear.app/vtkl/issue/VTK-112

OrgLoop will auto-spawn Beta agent when I move this to Todo.
```

---

### Example 2: Requires Clarification

**Input:**
```
Fix the bug
```

**PM Agent Response:**
```
I'd love to help fix the bug! Can you provide:

1. **Which system?** (dashboard, API, agent, etc.)
2. **What's broken?** (error message, wrong behavior, crash?)
3. **Steps to reproduce?** (how to trigger the bug)
4. **Expected vs actual?** (what should happen vs what does)
5. **When started?** (always there, or after recent change?)

With these details, I can create a focused issue and get the
right squad on it!
```

---

**Version:** 1.0  
**Last Updated:** March 11, 2026  
**Owner:** Akira PM Agent
