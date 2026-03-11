# Squad Agent Execution Workflow

**Squad agents are the execution layer - they write code, test, deploy, and deliver.**

---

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

**Model:** `anthropic/claude-sonnet-4-5-20250929` or similar

---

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

**Model:** `anthropic/claude-sonnet-4-5-20250929` or similar

---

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

**Model:** Various (can use lighter models)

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

**Agent Spawned:**
```bash
~/.openclaw/agents/squad-beta/agent/agent.md
```

---

### Stage 2: Context Loading

**Agent Reads:**
1. Linear issue (full description)
2. Related issues (links in description)
3. GitHub repo (if specified)
4. Documentation (if linked)

**Context Extraction:**
```markdown
## What to Build
[From Linear issue description]

## Requirements
[Checklist from issue]

## Acceptance Criteria
[How to verify success]

## Technical Constraints
[Dependencies, frameworks, patterns]
```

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

**Update Linear:**
```graphql
mutation {
  issueUpdate(
    id: "issue-id",
    input: { stateId: "in-progress-state-id" }
  ) {
    success
  }
}
```

---

### Stage 4: Implementation

**Agent Workflow:**

#### 4.1 Repository Setup
```bash
# If repo exists
git clone [repo-url]
cd [repo-name]

# If new project
mkdir [project-name]
cd [project-name]
git init
```

#### 4.2 Core Development
```bash
# Create file structure
mkdir -p src tests docs

# Write code files
# (Agent uses file writing tools)

# Install dependencies
npm install # or pip install -r requirements.txt
```

#### 4.3 Local Testing (CRITICAL)
```bash
# Run tests
npm test # or pytest

# Build
npm run build

# Manual verification
npm start # Check functionality

# Victor's Rule: Test 3x locally before committing!
```

**Testing Checklist:**
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual smoke test successful
- [ ] No errors in console
- [ ] Meets acceptance criteria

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

3. **Dependencies**
   - [ ] package.json/requirements.txt complete
   - [ ] No unnecessary dependencies
   - [ ] Versions pinned

---

### Stage 6: Version Control

**Git Workflow:**

```bash
# Configure git (if needed)
git config user.name "Akira Agent"
git config user.email "akira@vtkl.ai"

# Stage changes
git add .

# Commit with meaningful message
git commit -m "VTK-XXX: [Feature description]

- Implemented [main feature]
- Added tests for [functionality]
- Updated documentation

Resolves VTK-XXX"

# Push to GitHub
git remote add origin [repo-url]
git push -u origin main
```

**Commit Message Format:**
```
VTK-XXX: [One-line summary]

- Bullet point of change 1
- Bullet point of change 2
- Bullet point of change 3

[Optional: Technical notes]

Resolves VTK-XXX
```

---

### Stage 7: Deployment (If Required)

**Deployment Checklist:**

#### Web Applications
```bash
# Deploy to Vercel
vercel deploy --prod

# Or Streamlit Cloud
# (Manual via UI: share.streamlit.io)

# Or other platform
# Follow platform-specific process
```

#### APIs
```bash
# Deploy to hosting platform
# Update environment variables
# Test production endpoints
# Verify health checks
```

#### Libraries/Packages
```bash
# npm publish
npm run build
npm publish

# or PyPI
python setup.py sdist bdist_wheel
twine upload dist/*
```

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
    input: {
      stateId: "in-review-state-id"
    }
  ) {
    success
  }
}
```

**Add Comment with Deliverables:**

```graphql
mutation {
  commentCreate(
    input: {
      issueId: "issue-id",
      body: "✅ Implementation Complete\n\n**Deliverables:**\n- GitHub: [repo-url]\n- Live URL: [prod-url]\n- Documentation: [docs-url]\n\n**Testing:**\n- [x] Unit tests passing\n- [x] Integration tests passing\n- [x] Manual verification complete\n\n**Next Steps:**\nReady for review and QA."
    }
  ) {
    success
  }
}
```

---

### Stage 9: Verification & Done

**After Review Approved:**

```graphql
mutation {
  issueUpdate(
    id: "issue-id",
    input: {
      stateId: "done-state-id"
    }
  ) {
    success
  }
}
```

**Final Comment:**

```markdown
✅ **VTK-XXX: Completed**

**Delivered:**
- [x] All requirements met
- [x] Tests passing
- [x] Deployed to production
- [x] Documentation updated

**Links:**
- GitHub: [url]
- Live: [url]
- Docs: [url]

**Completion Time:** [X hours] (Est: [Y hours])

**Agent:** Squad [Alpha/Beta/Gamma]
**Completed:** YYYY-MM-DD HH:MM
```

---

## 🚨 Error Handling

### Blocked Issues

**If Agent Can't Proceed:**

1. **Identify Blocker:**
   - Missing information?
   - Unclear requirements?
   - Technical blocker?
   - External dependency?

2. **Document in Linear:**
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

3. **Notify PM Agent:**
   - Update issue state to "Blocked" (if available)
   - Tag PM agent or requester
   - Wait for resolution

---

### Testing Failures

**If Tests Fail:**

1. **Don't commit broken code**
2. **Debug locally:**
   ```bash
   npm test -- --verbose
   # Identify failing test
   # Fix code
   # Re-run tests
   ```
3. **Iterate until passing**
4. **Only then commit**

**Victor's Rule Applies:** Test 3x locally before pushing!

---

### Deployment Failures

**If Deploy Fails:**

1. **Check logs**
2. **Verify locally first:**
   ```bash
   npm run build
   npm start
   # Make sure it works locally
   ```
3. **Check environment variables**
4. **Verify platform configuration**
5. **Test deployment script**
6. **Document in Linear if unresolvable**

---

## 📊 Success Metrics

**Per Issue:**
- [ ] All acceptance criteria met
- [ ] Tests pass (3x local validation)
- [ ] Code committed to GitHub
- [ ] Deployed (if applicable)
- [ ] Documentation complete
- [ ] Linear issue updated
- [ ] Completion time within estimate ±20%

**Squad Performance:**
- **Alpha:** Complex systems delivered on time
- **Beta:** APIs functional and well-tested
- **Gamma:** Polish work enhances UX

---

## 🔄 Continuous Improvement

**After Each Issue:**

Agent records learnings:
```markdown
## VTK-XXX Retrospective

**What Went Well:**
- [Success factors]

**What Could Improve:**
- [Areas for improvement]

**Lessons Learned:**
- [Technical insights]
- [Process improvements]

**Apply Next Time:**
- [Actionable changes]
```

---

## 🛠️ Tools & Resources

### Code Quality
- ESLint / Prettier (JS/TS)
- Black / isort (Python)
- Code comments for complex logic

### Testing
- Jest / Vitest (JS/TS)
- pytest (Python)
- Manual smoke tests

### Deployment
- Vercel CLI
- Streamlit Cloud
- Platform-specific tools

### Documentation
- README.md templates
- API documentation generators
- Code comments

---

## 📋 Quick Reference

### Agent Locations
```
Alpha: ~/.openclaw/agents/squad-alpha/
Beta:  ~/.openclaw/agents/squad-beta/
Gamma: ~/.openclaw/agents/squad-gamma/
```

### Linear State Flow
```
Todo → In Progress → In Review → Done
```

### Git Workflow
```
1. Clone/init
2. Implement
3. Test (3x!)
4. Commit
5. Push
6. Deploy
7. Update Linear
```

---

**Version:** 1.0  
**Last Updated:** March 11, 2026  
**Owner:** Akira Squad Agents
