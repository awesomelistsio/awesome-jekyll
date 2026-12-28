# Contributing to Awesome Lists

Thank you for your interest in contributing.

Awesome Lists are curated collections of useful, relevant, and high-quality resources. Contributions should strengthen the collection, provide genuine value to its audience, and maintain the editorial standards of the individual list.

Submitting a resource does not guarantee inclusion. Every contribution is subject to review.

## How to Submit a Resource (Issue-First Workflow)

To keep formatting consistent across our lists without requiring contributors to install local build tools, **all new resource submissions go through GitHub Issues**:

1. **Review the list** to understand its scope, categories, formatting, and existing entries.
2. **Open an "Add a resource" issue** using the structured issue form.
3. **Complete all required fields**, including the canonical URL, proposed category, concise neutral description, and contributor disclosure.
4. **Wait for maintainer review.** If accepted, a maintainer will update `src/README.mds` and regenerate `README.md` using [`mdsc`](https://mdsclang.com) (with template metadata managed via [`loom`](https://loomcfg.com)).

> Direct pull requests proposing new resource links may be closed with a note asking you to open an **Add a resource** issue instead.

## What We're Looking For

We welcome submissions that provide practical value and are relevant to the subject of the list, including:

- Software, tools, applications, and services.
- Libraries, frameworks, APIs, and developer resources.
- Research, technical documentation, and educational materials.
- Articles, guides, tutorials, and reference materials.
- Datasets, directories, and other useful resources.

Resources should have a clear purpose, a legitimate destination, and enough substance to be useful to the intended audience.

## Scope and Editorial Standards

Awesome Lists are curated collections, not comprehensive directories or promotional catalogs. Inclusion is selective and considers a resource's relevance, quality, usefulness, and suitability for the list.

- **Relevance and Category Fit:** Directly aligned with the subject and intended audience of the list.
- **Quality and Usefulness:** Meaningful value, accuracy, completeness, documentation, and usability.
- **Maintenance and Reliability:** Appropriate activity, release history, documentation updates, and availability.
- **Maturity and Validation:** Established adoption, credible feedback, or independent evaluations strengthen a submission. No single metric determines acceptance.
- **Transparency and Trustworthiness:** Accurate descriptions; transparent licensing, pricing, and ownership/affiliation.
- **Editorial Independence:** Commercial, paid, open-source, and closed-source resources may all be considered on their merits.

## One Resource Per Issue

Each **Add a resource** issue must contain **one distinct resource and one direct, canonical destination URL**.

Separate products, independent projects, unrelated tools, or standalone services must be submitted as separate issues, even when they belong to the same publisher.

## Contributor Disclosure

Contributors must disclose their relationship to the resource being submitted:

- Creator, owner, or maintainer.
- Employee, team member, or representative.
- Affiliate, partner, or otherwise commercially connected.
- Not affiliated with the resource.
- Connected in another way (specify in Additional information).

## Source Files & Generated Outputs

This repository uses deterministic source files under `src/`:

- `src/README.mds` -> compiled to `README.md` with [`mdsc`](https://mdsclang.com)
- `src/CHANGELOG.mds` -> compiled to `CHANGELOG.md` with [`mdsc`](https://mdsclang.com)
- `src/awesome-lists.loom` -> compiled to `awesome-lists.json` with [`loom`](https://loomcfg.com)

Maintainers should edit the files in `src/` rather than hand-editing generated Markdown or JSON outputs.

## Review and Editorial Decisions

Editorial decisions may include:

- **Accept:** The resource meets the list's requirements and is added via `src/README.mds`.
- **Reject for now:** Relevant, but does not yet demonstrate sufficient quality, maturity, validation, or reliability.
- **Reject:** Does not meet the list's scope, category requirements, or contribution standards.

Thank you for helping build and maintain useful, trustworthy, and genuinely Awesome collections.
