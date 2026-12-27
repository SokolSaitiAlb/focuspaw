# Asset and License Inventory — FocusBuddy

**Status:** Rights not cleared; reuse prohibited pending evidence  
**Source baseline:** `toprakpt1/Focusbuddy@3d6cc6202f755c453aa1facd72d6d374717ab425`

## 1. Repository-level license

The FocusBuddy repository declares **GPL-3.0-or-later**. This is relevant to reuse and modification of source code, subject to preserving applicable copyright notices, license text and attribution obligations.

FocusPaw's intended project license is **GPL-3.0-only**. A GPL-3.0-or-later codebase can generally be used under GPLv3 where the relevant rights and notices are valid, but every file's copyright and third-party notices must be preserved and reviewed.

This repository-level declaration does **not** prove that every image, animation, sound, font or other bundled file is owned by the repository author or licensed under GPL.

## 2. Asset inventory observed

- 44 companion image files were found in the source tree.
- 11 companion IDs were identified.
- The observed layout corresponds to four image files per companion.
- A complete per-file provenance/license manifest was not found in the inspected scope.

The count does not establish actual in-app usage, creator identity, original source, modification history or redistribution rights.

## 3. Current clearance matrix

| Asset class | Inventory evidence | Rights status | FocusPaw decision |
|---|---|---|---|
| Companion images | 44 files observed | UNCONFIRMED | Do not import |
| Animations | Source includes animated companion behavior/assets | UNCONFIRMED per asset | Do not import |
| Sounds | Custom focus sound support and bundled sound references | UNCONFIRMED per file | Do not import |
| Fonts | No complete per-font provenance evidence | UNCONFIRMED | Do not import |
| Icons/illustrations | Requires per-file/source review | UNCONFIRMED | Do not import |
| Source code | Repository declares GPL-3.0-or-later | Review notices and file-level exceptions | Reuse only after legal/technical review |

## 4. Required asset manifest

Before any asset is copied, add a manifest entry containing:

- Exact source path and target path.
- Asset type and stable identifier.
- Original creator/rights holder.
- Original source URL or acquisition record.
- Exact license and version.
- Required attribution text.
- Whether modification is allowed.
- Whether redistribution and commercial redistribution are allowed.
- Evidence file or written permission.
- Reviewer and review date.
- SHA-256 checksum of the reviewed file.

If any required field is unknown, mark the asset **NOT CLEARED** and do not ship it.

## 5. Safer alternatives

- Create original FocusPaw artwork and document its authorship and license.
- Use assets from a reputable library only after checking the exact license for each downloaded file.
- Use temporary neutral placeholders during development.
- Keep assets in a separate reviewable change set so code review cannot obscure rights review.

## 6. Gate

No FocusBuddy artwork, animation, audio or font may be copied into FocusPaw until the exact asset has a completed manifest entry and explicit clearance. This document is an inventory of uncertainty, not a license grant.

