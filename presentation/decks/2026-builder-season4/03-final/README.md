# Builder Season 4 — final presentation draft

[한국어 원본](slides.ko.md) · [English source](slides.en.md) · [행사 안내와 검증 출처](../../../../events/2026-builder-season4/03-final/)

The Korean and English decks have 25 matching slides, including the cover, agenda and Q&A. The agenda precedes the project introduction. The talk then presents a database failure scenario and the difference between Kubernetes Pod recovery and SQL/data recovery. It maps five operating questions to the Lab design, compares the official and Lab architectures without claiming superiority, and explains the design choices and deployed topology. It then shows scenario-driven development, including the restore PoC and its design decision, v0.1 standalone scope, implementation, reproducible demonstrations, negative cases, the decision to defer HA, and the roadmap. The earlier validation decks and their released exports remain unchanged.

From `presentation/`, run `npm run dev:operator3:ko` or `npm run dev:operator3:en` to open a local preview. Use `npm run export:operator3:pdf` and `npm run export:operator3:pptx` to generate both languages under `presentation/exports/`. The [shared tooling guide](../../../README.md) describes browser setup and release packaging.
