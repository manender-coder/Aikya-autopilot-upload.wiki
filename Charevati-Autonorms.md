# Charevati Autonorms ♾️

Ensures perpetual deployment and caption alignment without manual triggers.

---

## Features
- Automatic captions for all media.
- Text autonormalization.
- Runs after every deploy.

---

## Implementation
1. Add `scripts/captions_autonorm.sh` file.
2. Include in workflow after deploy:
```yaml
- name: Run Captions + Autonorms
  run: bash scripts/captions_autonorm.sh