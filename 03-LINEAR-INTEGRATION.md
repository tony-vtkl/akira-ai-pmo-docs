# Linear Integration - API Usage & Automation

**Linear is the source of truth for Akira AI PMO system.**

---

## 🔧 Configuration

### API Credentials

**Stored in:** `TOOLS.md`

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
  "Done": "2bae8cba-73ae-4542-9511-badd831b9540",
  "Canceled": "5485f906-a41e-4c54-b846-2ad99ad9a913",
  "Duplicate": "1e1f8202-55ef-448e-8f85-ee12761eebab"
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

### Workflow Labels

```json
{
  "sprint-planned": "77c8b5cd-77a0-49f3-a540-965f8b4b0928"
}
```

**Note:** Add more labels as needed (e.g., bug, enhancement, documentation)

---

## 📝 Priority Levels

```json
{
  "Urgent": 1,    // Blocking client work, critical bugs
  "High": 2,      // Important features, major improvements
  "Normal": 3,    // Standard work
  "Low": 4        // Nice-to-have, polish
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

**cURL Example:**
```bash
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation CreateIssue($title: String!, $description: String, $teamId: String!, $stateId: String, $priority: Int, $labelIds: [String!]) { issueCreate(input: { title: $title, description: $description, teamId: $teamId, stateId: $stateId, priority: $priority, labelIds: $labelIds }) { success issue { id identifier title url } } }",
    "variables": {
      "title": "VTK-XXX: Implement Feature",
      "description": "# Context\n\n...",
      "teamId": "de650b93-77f0-439d-a11f-de87c62c6f6d",
      "stateId": "6f127d8a-9c12-4fb8-9d0f-720cdce32dbf",
      "priority": 2,
      "labelIds": ["9685f0dd-0ab8-44a1-b4ed-190ed6b88d76"]
    }
  }'
```

**Response:**
```json
{
  "data": {
    "issueCreate": {
      "success": true,
      "issue": {
        "id": "abc123...",
        "identifier": "VTK-123",
        "title": "VTK-123: Implement Feature",
        "url": "https://linear.app/vtkl/issue/VTK-123"
      }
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

**cURL Example:**
```bash
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation UpdateIssueState($id: String!, $stateId: String!) { issueUpdate(id: $id, input: { stateId: $stateId }) { success issue { id state { name } } } }",
    "variables": {
      "id": "abc123...",
      "stateId": "bf5f1fbc-ff4b-4d75-87d6-68f2c6e8e8c7"
    }
  }'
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

**cURL Example:**
```bash
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation CreateComment($issueId: String!, $body: String!) { commentCreate(input: { issueId: $issueId, body: $body }) { success comment { id createdAt } } }",
    "variables": {
      "issueId": "abc123...",
      "body": "✅ Implementation complete\n\n**GitHub:** https://github.com/..."
    }
  }'
```

---

### 4. Query Issue Details

**Query:**
```graphql
query GetIssue($id: String!) {
  issue(id: $id) {
    id
    identifier
    title
    description
    priority
    state {
      name
    }
    labels {
      nodes {
        name
      }
    }
    assignee {
      name
    }
  }
}
```

**cURL Example:**
```bash
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetIssue($id: String!) { issue(id: $id) { id identifier title description priority state { name } labels { nodes { name } } } }",
    "variables": {
      "id": "abc123..."
    }
  }'
```

---

### 5. List Team Issues

**Query:**
```graphql
query ListIssues($teamId: String!, $first: Int!) {
  team(id: $teamId) {
    issues(first: $first) {
      nodes {
        id
        identifier
        title
        state {
          name
        }
        labels {
          nodes {
            name
          }
        }
      }
    }
  }
}
```

**cURL Example:**
```bash
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: lin_api_YOUR_LINEAR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query ListIssues($teamId: String!, $first: Int!) { team(id: $teamId) { issues(first: $first) { nodes { id identifier title state { name } } } } }",
    "variables": {
      "teamId": "de650b93-77f0-439d-a11f-de87c62c6f6d",
      "first": 50
    }
  }'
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

**OrgLoop State File:** `~/.orgloop/state.json`

```json
{
  "lastPoll": "2026-03-11T08:00:00Z",
  "activeAgents": [
    {
      "issueId": "VTK-112",
      "squad": "beta",
      "agentPid": 12345,
      "startedAt": "2026-03-11T07:30:00Z"
    }
  ]
}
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

**Dependencies:**
- [Other issues/systems]

## Acceptance Criteria
- [ ] Criterion 1 (how to verify)
- [ ] Criterion 2 (how to verify)
- [ ] Criterion 3 (how to verify)

## Resources
- **Related Issue:** VTK-XXX
- **Documentation:** [link]
- **Design:** [link]
- **GitHub Repo:** [link]

## Estimate
[X hours / Y days]

**Breakdown:**
- Setup: [X hours]
- Implementation: [Y hours]
- Testing: [Z hours]
- Documentation: [W hours]

## Squad Assignment
**Assigned:** [Alpha/Beta/Gamma]

**Rationale:** [Why this squad is appropriate]

---

**Created by:** Akira PM Agent  
**Analysis Date:** YYYY-MM-DD  
**Priority:** [Urgent/High/Normal/Low]
```

---

## 🔍 Query Patterns

### Find Issues by State
```graphql
query {
  team(id: "de650b93-77f0-439d-a11f-de87c62c6f6d") {
    issues(filter: { state: { name: { eq: "Todo" } } }) {
      nodes {
        identifier
        title
      }
    }
  }
}
```

### Find Issues by Label
```graphql
query {
  team(id: "de650b93-77f0-439d-a11f-de87c62c6f6d") {
    issues(filter: { labels: { name: { eq: "Squad Beta" } } }) {
      nodes {
        identifier
        title
        state { name }
      }
    }
  }
}
```

### Find Urgent Issues
```graphql
query {
  team(id: "de650b93-77f0-439d-a11f-de87c62c6f6d") {
    issues(filter: { priority: { eq: 1 } }) {
      nodes {
        identifier
        title
        priority
      }
    }
  }
}
```

---

## 🚨 Error Handling

### Common Errors

**401 Unauthorized:**
```json
{ "errors": [{ "message": "Unauthorized" }] }
```
**Fix:** Check API key in TOOLS.md

**404 Not Found:**
```json
{ "errors": [{ "message": "Issue not found" }] }
```
**Fix:** Verify issue ID is correct

**Validation Error:**
```json
{ 
  "errors": [{ 
    "message": "Field 'stateId' is required" 
  }] 
}
```
**Fix:** Ensure all required fields in mutation

---

## 📊 Best Practices

### Issue Creation
1. ✅ Always use full description template
2. ✅ Include acceptance criteria
3. ✅ Set priority appropriately
4. ✅ Assign squad label
5. ✅ Link related issues

### State Transitions
1. ✅ Update state as work progresses
2. ✅ Add comments when moving states
3. ✅ Don't skip states (Todo → In Progress → Review → Done)
4. ✅ Include deliverable links when marking Done

### Labels
1. ✅ Use squad labels consistently
2. ✅ Add sprint-planned for scheduled work
3. ✅ Create labels for recurring patterns

---

## 🔗 Related Resources

- **Linear API Docs:** https://developers.linear.app/docs
- **GraphQL Playground:** https://api.linear.app/graphql
- **Linear UI:** https://linear.app/vtkl

---

**Version:** 1.0  
**Last Updated:** March 11, 2026  
**Owner:** Akira AI PMO System
