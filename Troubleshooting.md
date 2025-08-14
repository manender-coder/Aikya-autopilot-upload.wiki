# Troubleshooting ♾️

Common issues and their solutions for **Aikya One-Click Autopilot**.

---

## 1. Workflow Not Triggering
- Make sure your changes are pushed to the `main` branch.
- Check `.github/workflows/autopilot-deploy.yml` exists.

---

## 2. Vercel Deploy Fails
- Verify `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` in repo secrets.
- Regenerate token if expired.

---

## 3. Firebase Deploy Fails
- Check `FIREBASE_SERVICE_ACCOUNT` (JSON) or `FIREBASE_TOKEN` in secrets.
- Ensure correct `FIREBASE_PROJECT_ID`.

---

## 4. Captions/Autonorm Script Not Running
- Confirm `scripts/captions_autonorm.sh` file has execution permissions.
- Add `chmod +x scripts/captions_autonorm.sh` in workflow.

---

## 5. Error Skip Logic
- Even if captions script fails, deploy will continue.
- Check logs in GitHub Actions for debug.

---

💠 Always keep secrets updated for uninterrupted Charevati mode.