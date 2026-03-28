# End-to-End CI/CD Pipeline
By Abdul Hameed Ansari Mohammed — Site Reliability Engineer | Cloud DevOps Engineer, Atlanta, GA.
## Stack
Jenkins, Docker, GitHub Actions
## How it flows
Commit -> Test -> Build -> Docker Image -> Deploy
## Run / validate
```bash
python -m pytest tests -q
```
## Notes
Production patterns: least-privilege IAM, pinned versions, health checks, rollback by reverting Git.
