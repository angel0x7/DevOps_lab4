# CI/CD Lab – User API

## Objectives
1. Continuous Integration (GitHub Actions)  
2. Continuous Delivery (Render)  

---

## 🚀 Setup
- Push your **User API** project to GitHub.  
- Create `.github/workflows/ci.yml` for CI/CD.  

### Example Workflow
```yaml
name: Node.js CI/CD
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      redis:
        image: redis
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm test
```

