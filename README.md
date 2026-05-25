# Git Code Review Hooks

Automated code review using Claude AI. Analyzes git diffs and blocks pushes with **CRITICAL** or **HIGH** severity issues.

## Severity Levels

| Level | Action | Examples |
|-------|--------|---------|
| 🛑 CRITICAL | Blocks push | SQL injection, hardcoded secrets, DROP without WHERE, auth bypass |
| ⚠️ HIGH | Blocks push | N+1 queries, logic bugs, missing error handling in critical paths |
| 💛 MEDIUM | Warning only | Swallowed exceptions, resource leaks, complex functions |
| ℹ️ LOW | Info only | Missing docstrings, unused imports, style issues |

---

## Setup

### Step 1 — Get Claude API Key
1. Go to https://console.anthropic.com
2. Sign up → **API Keys** → **Create Key**
3. Copy the key

### Step 2 — Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3 — Configure API Key
```bash
cp .env.example .env
# Edit .env and set: ANTHROPIC_API_KEY=your_key_here
```

---

## Local Hook Setup (Pre-Push)

Run from your project repo root:

**Windows (PowerShell):**
```powershell
powershell -ExecutionPolicy Bypass -File C:\path\to\code-review-hooks\scripts\install_local.ps1
```

**Linux / macOS:**
```bash
bash /path/to/code-review-hooks/scripts/install_local.sh
```

This installs the `pre-push` hook into your repo's `.git/hooks/`. From now on, every `git push` triggers an automatic code review.

---

## Server Hook Setup (Post-Receive)

For **self-hosted Git** (Gitea, GitLab self-managed, GitHub Enterprise):

**Windows (PowerShell):**
```powershell
powershell -ExecutionPolicy Bypass -File scripts\install_server.ps1 -RepoDir C:\path\to\repo.git -ProjectDir C:\path\to\code-review-hooks
```

**Linux / macOS:**
```bash
bash scripts/install_server.sh /path/to/repo.git /path/to/code-review-hooks
```

> **GitHub.com / GitLab.com (SaaS):** post-receive hooks are not supported.
> Use the GitHub Actions workflow below instead.

### GitHub Actions Alternative
```yaml
# .github/workflows/code-review.yml
name: Code Review
on: [push, pull_request]
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 2
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: git diff HEAD~1..HEAD | python src/run_review.py --hook=post-receive
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

---

## Testing Without API Key

```bash
# Test dry-run (uses mock issues, no API call)
python src/run_review.py --dry-run

# Run unit tests (no API key needed)
python -m pytest tests/ -v
```

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | — | Required for real reviews |
| `REVIEW_MODEL` | `claude-haiku-4-5-20251001` | Claude model to use |
| `BLOCK_ON_HIGH` | `true` | Block push on HIGH severity issues |
| `MAX_DIFF_LINES` | `500` | Truncate diffs larger than this |

---

## Emergency Bypass (Use Carefully)

If you need to push despite hook failure (e.g., hotfix):
```bash
git push --no-verify
```
> This bypasses ALL hooks. Use only in genuine emergencies and document why.
