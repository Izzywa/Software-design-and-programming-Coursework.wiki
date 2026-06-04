Welcome to the Group S wiki!

**Indexes**

- [ChangeLog](ChangeLog.md) — per-release changelog index and individual pages in `ChangeLog/`.
- [References](References.md) — collected references and resources.

**Changelog files**

- To generate an index of all changelog pages placed under the `ChangeLog/` directory, run this in the repository root:

```bash
find ChangeLog -type f -name '*.md' -print0 \
	| xargs -0 -n1 -I{} bash -c 'name=$(basename "{}") ; echo "- [${name}](ChangeLog/${name})"'
```

- You can paste the output above into `ChangeLog.md` to create a manual ordered list.
