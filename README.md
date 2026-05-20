# Patricio's Golf Dashboard

Static dashboard built from 135 Hole19 scorecards (2019–2026).

**Live:** _link populated after first deploy_

## Files

- `index.html` — self-contained dashboard (data embedded inline; works offline)
- `golf_data.csv` — one row per round, hole-by-hole
- `golf_summary_enhanced.json` — per-course / per-hole best · median · average · worst

## Rebuild

```bash
cd ~/Documents/golf-analysis
python3 build_dashboard.py
cd output && git add -A && git commit -m "refresh" && git push
```

Pages picks up the new build automatically.
