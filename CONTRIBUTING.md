# Contributing to FocusPaw

Thanks for considering a contribution.

## Current project stage

FocusPaw is in planning / pre-alpha. The repository currently contains project documentation; implementation APIs and module boundaries may change as the architecture is validated.

Before substantial implementation work, open an issue to discuss the proposed change and its scope.

## Contribution workflow

1. Check existing issues and the roadmap.
2. Open an issue for significant changes or new features.
3. Keep pull requests focused and reasonably small.
4. Include tests for behavior changes.
5. Update documentation when behavior, setup, or architecture changes.
6. Describe validation performed and any limitations.

## Development principles

- Kotlin Multiplatform with shared Compose UI is the planned direction.
- Android and Linux desktop are the initial targets.
- Keep core timer and domain logic platform-independent.
- Prefer deterministic, testable timer logic and transactional persistence.
- Preserve offline-first operation.
- Avoid analytics, trackers, advertising SDKs, and mandatory network services.
- Respect accessibility, reduced-motion preferences, and localization.
- Do not add dependencies without a clear need and license review.

## Assets and licensing

Do not copy code, illustrations, animations, sounds, fonts, or other assets from Focusbuddy or any other project unless the exact source license and asset provenance permit the intended use.

Every contributed asset must include:
- Source and creator.
- License and required attribution.
- Any modifications made.
- Confirmation that redistribution and modification are permitted.

The project is intended to use GPL-3.0-only for its own code. Third-party components may retain separate compatible licenses and notices.

## Pull request checklist

- [ ] The change matches an agreed issue or roadmap item.
- [ ] Tests were added or updated.
- [ ] Relevant tests/builds pass.
- [ ] Documentation was updated.
- [ ] No secrets, personal data, generated build output, or unrelated files were added.
- [ ] New dependencies and assets have documented licenses.
- [ ] Android/Linux implications are described.

## Code of conduct

Participation is subject to [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
