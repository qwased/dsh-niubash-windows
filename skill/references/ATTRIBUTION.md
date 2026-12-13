# Attribution — bundled references

The reference documents below are bundled from the Niubash skill bundle. `paths.md`
carries local DSH amendments for the `/tmp` boundary (marked in the file); the other
documents are **verbatim**, with no content changes. The upstream license text is included as
`LICENSE`; its line-ending normalization is noted below:

| File | Bytes | SHA256 |
|---|---|---|
| `paths.md` (locally amended) | 5082 | `b4d37ffacf1a097ee592081eb368e14303263d16f8e32f7eec72cdf13f5708c8` |
| `prompt-plugins.md` | 5606 | `251b1298878107932cc1f5e85406902ea9aee5e6e328acb633defcd89092ed4b` |
| `quickref.md` | 11077 | `053361a92a4eebe245a3f0586fbab4a94789833023603b2783cc7b7ba54092b9` |
| `wpm.md` | 1942 | `791aab2507ce1b2a74f9d1a0b73271651a578fc28f64527db250c5231ee209cc` |
| `LICENSE` | 1069 | `1290aae99e71239ee3154e7847830e49e7a36c758fa6d659d73fa752dc9f81c8` |

- Source project: <https://github.com/unixwin/niubash>. The URL and the MIT license were verified
  in the `README.md` and `LICENSE` files of the Niubash source tree.
- Snapshot: the skill bundle from the Niubash v1.5.7 tag (commit `2e8cf4e5`, engine pin
  rubash `e0903aa4343c`, WinuxCmd 1.2.8), copied on 2026-12-13; `quickref.md`,
  `prompt-plugins.md`, `wpm.md` and `LICENSE` are byte-identical to that tag.
- **Commit / tag: `v1.5.7` (`2e8cf4e5`).** This is the first snapshot whose exact upstream tag and
  commit are known; earlier copies were taken from an installed tree with no git metadata.
- License: MIT, Copyright (c) 2026 unixwin team. The full upstream license text is reproduced in
  [LICENSE](LICENSE) in this directory. Its CRLF line endings were normalized to LF so the
  committed bytes match the published tarball; its SHA256 above is therefore of the normalized
  file, while the other documents are byte-for-byte upstream. The package's own MIT license is
  the repository-root `LICENSE` file.

`skill/SKILL.md` is a Pi-specific rewrite and does not reproduce the upstream skill text
wholesale; consult upstream for the canonical skill.

When updating Niubash, diff these files against the new bundle, record the new hashes, tag and
capture date, and refresh them rather than editing in place, so provenance stays verifiable.
For `paths.md`, re-apply the marked DSH `/tmp` amendments after refreshing the upstream copy.
