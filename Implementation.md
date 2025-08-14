#!/bin/bash
echo "♾️ Running Captions + Autonorms..."
# Auto captioning
python3 scripts/auto_caption.py
# Autonormalization
python3 scripts/auto_norm.py
echo "♾️ Captions & Autonorms complete!"