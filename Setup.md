# Setup ♾️

Follow these steps to activate **Aikya One-Click Autopilot**.

---

## 1. Workflow File
Create `.github/workflows/autopilot-deploy.yml`:
```yaml
name: Autopilot Deploy

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Vercel
        run: vercel --token ${{ secrets.VERCEL_TOKEN }}
      - name: Deploy to Firebase
        run: firebase deploy --token ${{ secrets.FIREBASE_TOKEN }}
      - name: Run Captions + Autonorms
        run: bash scripts/captions_autonorm.sh || true