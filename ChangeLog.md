**ChangeLog Index — ChangeLog/**

- **Purpose**: Place individual changelog pages in the `ChangeLog/` folder and they will be listed here for the wiki to surface.
- **File format**: Create files named like `YYYY-MM-DD-my-change.md` inside `ChangeLog/`.
- **Template**: copy this header into new files:

```
---
title: Short title for this changelog
date: YYYY-MM-DD
---

# Changelog — Short title

- Summary of changes
- Bug fixes

```

- **Add to index automatically (local helper)**: run this in the repository root to print Markdown links for every file in `ChangeLog/`:

```bash
find ChangeLog -type f -name '*.md' -print0 \
  | xargs -0 -n1 -I{} bash -c 'name=$(basename "{}") ; echo "- [${name}](ChangeLog/${name})"'
```

- **Manual listing**: add links below in this file if you prefer to control order.

