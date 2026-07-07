# PR Sherlock

PR Sherlock is an AI-powered pull request briefing tool built with Cohere.

Instead of only flagging code issues, PR Sherlock helps reviewers understand the story behind a PR:

- What changed
- Why the PR may exist
- Which files to read first
- What systems may be affected
- What questions a reviewer should ask
- What context may be missing
- How confident the analysis is

## Why I built this

Most AI code review tools focus on nitpicks and line-level suggestions. I wanted to build something closer to how a senior engineer reviews: first reconstruct the intent, then understand the blast radius, then ask the right questions.

## Tech stack

- Cohere Command model
- FastAPI
- Next.js
- GitHub API

## Local setup

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
