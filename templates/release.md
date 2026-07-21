---
version: X.Y.Z
date: YYYY-MM-DD
stories: []
deployed:
  hosting: false
  functions: false
  rules: false
  indexes: false
---

# Release X.Y.Z — YYYY-MM-DD

## Summary

…

## Stories included

- SGA-000 — …

## Deploy checklist

```bash
cd web && npm run build
cd ..
firebase deploy --only "hosting,firestore:rules,firestore:indexes"
# firebase deploy --only functions   # if needed
```

- [ ] `node scripts/validate-stories.mjs` passed
- [ ] Staging / smoke checks
- [ ] Production deploy
- [ ] Story phases moved to `ops` where applicable

## Rollback

…

## Notes

…
