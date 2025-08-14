# Aikya One-Click Autopilot ♾️

Welcome to the Aikya Spiritual OS **One Click Autopilot** Wiki.  
Yahan se tumhare sare deploy + captions + autonorms ek click me run honge — bina confirmation, full Charevati mode ♾️.

---

## Features
- **Vercel Deploy** (aikya.space)
- **Firebase Deploy** (aikya.ink)
- **Automatic Captions + Autonorms**
- **Error skip logic** – missing step hone par fail nahi karega
- **Always-On Autopilot** — commit/push → auto deploy

---

## Quick Start
1. Add workflow file `.github/workflows/autopilot-deploy.yml`
2. Set repo secrets:
   - `VERCEL_TOKEN`
   - `VERCEL_ORG_ID`
   - `VERCEL_PROJECT_ID`
   - `FIREBASE_SERVICE_ACCOUNT` (JSON) or `FIREBASE_TOKEN`
   - `FIREBASE_PROJECT_ID`
3. (Optional) captions/autonorm script → `scripts/captions_autonorm.sh`
4. Push to `main` branch → Watch Actions run automatically.

---

## Related Pages
- [[Setup]]
- [[Troubleshooting]]
- [[Charevati Autonorms]]
- [[Captions]]