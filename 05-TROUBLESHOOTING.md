# Troubleshooting Guide - Common Issues & Fixes

**Solutions for common problems in the Akira AI PMO system.**

---

## 🚨 PM Agent Issues

### Issue: PM Agent Executing Tasks Directly

**Symptom:**
```
PM Agent starts writing code, creating files, or deploying
```

**Root Cause:**
PM Agent forgot its role as coordinator, not executor

**Fix:**
1. Stop the agent
2. Remind in AGENTS.md:
   ```markdown
   ## YOU ARE THE PM AGENT — NOT AN EXECUTOR
   You NEVER execute tasks directly.
   Your job: Create Linear issues, route to squads.
   ```
3. Restart agent
4. Review memory files for confusion

---

### Issue: Analysis in Portuguese Instead of English

**Symptom:**
```markdown
## Análise Crítica
**Valor:** Alto
**Esforço:** Médio
```

**Root Cause:**
Agent defaulting to Portuguese

**Fix:**
Add to PM agent prompt:
```markdown
⚠️ CRITICAL: All analysis MUST be in English, not Portuguese
```

**Correct Format:**
```markdown
## Critical Analysis
**Value:** HIGH
**Effort:** MEDIUM
```

---

### Issue: Vague Issue Titles

**Symptom:**
```
VTK-XXX: Fix bug
VTK-XXX: Update system
VTK-XXX: Build thing
```

**Root Cause:**
PM Agent not extracting clear deliverable

**Fix:**
Enforce title template:
```
VTK-XXX: [Action] [Component] [Purpose]

Examples:
✅ VTK-112: Implement BYO Embeddings API for Kingdom Client
✅ VTK-113: Add Mobile Browser Emulation to Kindo Platform
✅ VTK-108: Fix Pagination Bug in Alerts Dashboard
```

---

### Issue: Missing Squad Assignment

**Symptom:**
Linear issue created without squad label

**Root Cause:**
PM Agent forgot to add label in mutation

**Fix:**
Verify GraphQL mutation includes:
```graphql
"labelIds": ["9685f0dd-0ab8-44a1-b4ed-190ed6b88d76"]
```

**Check in TOOLS.md:**
- Squad Alpha: `d23c895b-323c-47bd-990f-98d4b97022ea`
- Squad Beta: `9685f0dd-0ab8-44a1-b4ed-190ed6b88d76`
- Squad Gamma: `c46fd7ec-99b2-4bad-b753-928bc5b8f0ce`

---

## 🔧 Squad Agent Issues

### Issue: Agent Not Spawning

**Symptom:**
Issue moved to Todo, but no agent starts

**Diagnosis:**
```bash
# Check OrgLoop status
cat ~/.orgloop/state.json

# Check OrgLoop process
ps aux | grep orgloop
```

**Fix:**
1. **OrgLoop not running:**
   ```bash
   # Start OrgLoop
   orgloop start
   ```

2. **Issue missing squad label:**
   - Open Linear issue
   - Add squad label (Alpha/Beta/Gamma)
   - Save

3. **OrgLoop config issue:**
   - Check `~/.orgloop/config.json`
   - Verify Linear webhook/polling config

---

### Issue: Squad Agent Stuck

**Symptom:**
Issue shows "In Progress" for hours with no updates

**Diagnosis:**
```bash
# List active agents
openclaw agents list

# Check specific agent logs
openclaw logs [agent-id]
```

**Fix:**
1. **Agent waiting for input:**
   - Check Linear issue for questions/blockers
   - Provide needed information

2. **Agent encountered error:**
   - Read logs for errors
   - Fix blocking issue (missing deps, API keys, etc.)
   - Restart agent with updated context

3. **Agent timeout:**
   ```bash
   # Kill stuck agent
   openclaw agents kill [agent-id]
   
   # Manually move issue back to Todo
   # OrgLoop will respawn
   ```

---

### Issue: Tests Failing Locally

**Symptom:**
Squad agent reports test failures

**Diagnosis:**
```bash
# Check test output
npm test -- --verbose

# Or for Python
pytest -v
```

**Fix:**
1. **Missing dependencies:**
   ```bash
   npm install
   # or
   pip install -r requirements.txt
   ```

2. **Environment variables:**
   ```bash
   # Check .env file exists
   # Verify all required vars set
   ```

3. **Code errors:**
   - Review test output
   - Fix failing code
   - Re-run tests until passing

**Victor's Rule:** Test 3x locally before committing!

---

### Issue: Deploy Fails

**Symptom:**
```
Deploy failed: Build error
Deploy failed: Runtime error
```

**Diagnosis:**
```bash
# Check local build
npm run build
# or
python -m pytest

# Check deployment logs
vercel logs [deployment-url]
```

**Fix:**
1. **Build errors:**
   - Fix locally first
   - Test build: `npm run build`
   - Verify all files committed

2. **Missing env vars:**
   - Check platform dashboard (Vercel/Streamlit)
   - Add missing environment variables
   - Redeploy

3. **Platform-specific issues:**
   - Verify platform config files exist
   - Check requirements.txt / package.json
   - Review platform docs

---

## 📊 Linear Integration Issues

### Issue: 401 Unauthorized

**Symptom:**
```json
{ "errors": [{ "message": "Unauthorized" }] }
```

**Fix:**
1. Check API key in TOOLS.md:
   ```
   API Key: lin_api_YOUR_LINEAR_API_KEY_HERE
   ```

2. Verify in curl:
   ```bash
   curl -X POST https://api.linear.app/graphql \
     -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
     -d '{"query": "{ viewer { name } }"}'
   ```

3. If still failing:
   - API key expired/revoked
   - Generate new key in Linear settings
   - Update TOOLS.md

---

### Issue: State ID Not Working

**Symptom:**
```json
{ "errors": [{ "message": "State not found" }] }
```

**Fix:**
Verify state IDs in TOOLS.md match Linear:
```json
{
  "Todo": "bf5f1fbc-ff4b-4d75-87d6-68f2c6e8e8c7",
  "In Progress": "ea758352-a498-4d10-af31-29e6b872c8ee",
  "Done": "2bae8cba-73ae-4542-9511-badd831b9540"
}
```

**How to Get Current IDs:**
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

---

### Issue: Label Not Applying

**Symptom:**
Issue created without expected labels

**Fix:**
1. Verify label IDs in mutation:
   ```json
   "labelIds": [
     "9685f0dd-0ab8-44a1-b4ed-190ed6b88d76"
   ]
   ```

2. Check labels exist in Linear:
   ```graphql
   query {
     team(id: "de650b93-77f0-439d-a11f-de87c62c6f6d") {
       labels {
         nodes {
           id
           name
         }
       }
     }
   }
   ```

3. Update TOOLS.md if IDs changed

---

## 🔍 Data & Context Issues

### Issue: Memory Files Missing

**Symptom:**
Agent has no context from previous sessions

**Fix:**
1. Create memory directory:
   ```bash
   mkdir -p ~/.openclaw/workspace/memory
   ```

2. Create today's file:
   ```bash
   touch ~/.openclaw/workspace/memory/2026-03-11.md
   ```

3. Populate with recent context:
   ```markdown
   # 2026-03-11 Memory
   
   ## Active Issues
   - VTK-112: BYO Embeddings (Beta, in progress)
   - VTK-113: Mobile browser (Alpha, in review)
   
   ## Recent Completions
   - VTK-109: Alert dashboard pagination (Gamma, done)
   
   ## Blockers
   - None currently
   ```

---

### Issue: TOOLS.md Out of Date

**Symptom:**
API calls failing, credentials not working

**Fix:**
1. Update TOOLS.md with current values:
   ```markdown
   ## Linear API Configuration
   
   **Team:** Vtkl (VTK)
   - **Team ID:** de650b93-77f0-439d-a11f-de87c62c6f6d
   - **API Key:** [current-key]
   - **GraphQL Endpoint:** https://api.linear.app/graphql
   ```

2. Test credentials:
   ```bash
   curl -X POST https://api.linear.app/graphql \
     -H "Authorization: [api-key]" \
     -d '{"query": "{ viewer { name } }"}'
   ```

---

### Issue: AGENTS.md Not Loading

**Symptom:**
Agent doesn't know its identity/role

**Fix:**
1. Verify file exists:
   ```bash
   ls -la ~/.openclaw/workspace/AGENTS.md
   ```

2. If missing, restore from backup or recreate:
   ```markdown
   # AGENTS.md — Program Manager Workspace
   
   ## YOU ARE THE PM AGENT — NOT AN EXECUTOR
   ...
   ```

3. Check permissions:
   ```bash
   chmod 644 ~/.openclaw/workspace/AGENTS.md
   ```

---

## 🌐 GitHub Issues

### Issue: Push Fails (No Permissions)

**Symptom:**
```
remote: Permission denied
fatal: unable to access repository
```

**Fix:**
1. Check GitHub auth:
   ```bash
   gh auth status
   ```

2. Login if needed:
   ```bash
   gh auth login
   ```

3. Verify repo access:
   ```bash
   gh repo view tony-vtkl/[repo-name]
   ```

---

### Issue: Wrong Repo or Branch

**Symptom:**
Code pushed to wrong location

**Fix:**
1. Check remote:
   ```bash
   git remote -v
   ```

2. Update if wrong:
   ```bash
   git remote set-url origin [correct-url]
   ```

3. Check branch:
   ```bash
   git branch
   ```

4. Switch if needed:
   ```bash
   git checkout -b [correct-branch]
   ```

---

## 🔄 OrgLoop Issues

### Issue: OrgLoop Not Detecting Changes

**Symptom:**
Issues moved to Todo but agents don't spawn

**Diagnosis:**
```bash
# Check OrgLoop state
cat ~/.orgloop/state.json

# Check last poll time
jq '.lastPoll' ~/.orgloop/state.json
```

**Fix:**
1. **Stale polling:**
   ```bash
   # Restart OrgLoop
   orgloop restart
   ```

2. **Webhook not configured:**
   - Go to Linear settings
   - Add webhook: `[orgloop-url]/webhook`
   - Or switch to polling mode

3. **Filter mismatch:**
   - Check OrgLoop config
   - Verify state/label filters match Linear

---

### Issue: Multiple Agents for Same Issue

**Symptom:**
Two agents working on same issue simultaneously

**Fix:**
1. **Kill duplicate agents:**
   ```bash
   openclaw agents list
   openclaw agents kill [duplicate-agent-id]
   ```

2. **Update OrgLoop state:**
   ```json
   {
     "activeAgents": [
       {
         "issueId": "VTK-XXX",
         "squad": "beta",
         "agentPid": [correct-pid]
       }
     ]
   }
   ```

3. **Add deduplication to OrgLoop:**
   - Before spawning, check activeAgents
   - Skip if issue already has active agent

---

## 📝 General Debugging

### Enable Verbose Logging

**For PM Agent:**
```bash
export OPENCLAW_LOG_LEVEL=debug
openclaw run program-manager
```

**For Squad Agents:**
```bash
export OPENCLAW_LOG_LEVEL=debug
# OrgLoop will inherit log level
```

**Review Logs:**
```bash
tail -f ~/.openclaw/logs/agent-[id].log
```

---

### Check System Health

**Quick Health Check:**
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

# 6. Memory files
ls -la ~/.openclaw/workspace/memory/
```

---

## 🆘 Emergency Procedures

### Reset Everything

**If system is completely broken:**

```bash
# 1. Kill all agents
openclaw agents kill --all

# 2. Stop OrgLoop
orgloop stop

# 3. Clear OrgLoop state
rm ~/.orgloop/state.json

# 4. Restart OrgLoop
orgloop start

# 5. Manually respawn failed issues
# Move them back to Todo in Linear
```

---

### Manual Issue Execution

**If automation fails, execute manually:**

```bash
# 1. Read Linear issue
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: [api-key]" \
  -d '{"query": "{ issue(id: \"[issue-id]\") { title description } }"}'

# 2. Spawn appropriate agent
openclaw run ~/.openclaw/agents/squad-beta/agent/agent.md \
  --context "Linear Issue VTK-XXX: [details]"

# 3. Monitor progress
openclaw logs [agent-id]

# 4. Manually update Linear when done
```

---

## 📞 Escalation

### When to Escalate

- System completely down >1 hour
- Data loss or corruption
- Security incident
- Repeated failures with no clear cause

### Who to Contact

- **Technical Issues:** Victor (victor@vtkl.ai)
- **Linear Issues:** Linear support + VTKL admin
- **GitHub Issues:** GitHub support + tony-vtkl admin

---

## 📚 Reference

### Key Files
- `~/.openclaw/workspace/AGENTS.md` - Agent identity
- `~/.openclaw/workspace/TOOLS.md` - API credentials
- `~/.openclaw/workspace/memory/` - Context files
- `~/.orgloop/state.json` - OrgLoop state
- `~/.orgloop/config.json` - OrgLoop config

### Key Commands
```bash
openclaw status          # System health
openclaw agents list     # Active agents
openclaw logs [id]       # Agent logs
orgloop start/stop       # OrgLoop control
gh auth status          # GitHub auth
```

---

**Version:** 1.0  
**Last Updated:** March 11, 2026  
**Owner:** Akira AI PMO System
