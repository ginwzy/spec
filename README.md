# Go Spec Library for Trellis

This repository is a reusable Go guideline baseline for future projects.

The source of truth lives in the repository-level `spec/` directory, not in `.trellis/`.
Trellis-facing files under `.trellis/spec/` should stay as thin adapters that point to the
real documents.

## Design Goals

- Keep reusable guidance in normal repository content so future projects can copy, vendor, or fork it.
- Base the baseline on official Go guidance first.
- Adapt cleanly to Trellis without forcing the main spec library to live under `.trellis/`.
- Ship a backend-focused MVP for Go services, CLIs, and TUIs.

## Source Hierarchy

Primary sources:

- Effective Go: https://go.dev/doc/effective_go
- Organizing a Go module: https://go.dev/doc/modules/layout
- Code Review Comments: https://go.dev/wiki/CodeReviewComments

Secondary source:

- golang-standards/project-layout: https://github.com/golang-standards/project-layout

Production supplement:

- Uber Go Style Guide: https://github.com/uber-go/guide
- Chinese translation: https://github.com/xxjwxc/uber_go_guide_cn

The official Go documents define the baseline. Community layout guidance is used only as
optional, non-mandatory structure for larger applications. The Uber guide is used as a
production-oriented supplement when it sharpens or operationalizes the official guidance.

## Repository Layout

```text
.
├── spec/
│   └── backend/        # Source-of-truth Go backend baseline
└── .trellis/
    └── spec/
        └── backend/    # Thin Trellis adapters pointing to spec/backend/
```

## How Future Projects Should Use This Repo

1. Start from the repository-level `spec/backend/` files.
2. In the consuming project, either:
   - keep the source of truth in `spec/backend/` and point Trellis task context to those files, or
   - copy the files into `.trellis/spec/backend/` if the project wants a self-contained Trellis setup.
3. Add project-specific framework rules only after the standard Go baseline is in place.
4. Replace generic examples with code examples from the consuming project as the codebase matures.

## Scope

This MVP ships a backend Go baseline only. Frontend standards are intentionally out of scope.
