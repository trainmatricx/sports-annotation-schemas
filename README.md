# Sports annotation schemas and templates

Open file formats, example outputs and QA templates for sports video annotation: football event data, basketball tracking and court segmentation, ice hockey, tennis, and annotation quality audits.

Use them to write the spec for a labeling job, check data you received from a vendor, or start your own pipeline without designing a format from scratch.

Maintained by [Train Matricx](https://trainmatricx.com), a sports data annotation team.

**Every example in this repo is synthetic.** The events, tracks and coordinates were written to show the format. None of it comes from a real match, real footage or a client project.

## What's here

### Football

| File | What it is | Guide |
|---|---|---|
| [football-event-data.schema.json](football/football-event-data.schema.json) | JSON Schema (draft 2020-12) for match event files, `tm-football-1.x`. Required fields cover what an analysis pipeline needs; optional fields add frame-level video alignment for computer vision training | [Football event data: JSON schema and data dictionary](https://trainmatricx.com/blog/football-event-data-json-schema-data-dictionary) |
| [football-event-data-cv-example.json](football/football-event-data-cv-example.json) | Example file for schema 1.1, with frame numbers, video source, pressure grades, linked events and QA flags | Same as above |
| [football-event-tagging-example.json](football/football-event-tagging-example.json) | Shorter example for schema 1.0 (pressure as true/false) | [Football event tagging service](https://trainmatricx.com/services/football-event-tagging) |
| [football-event-tagging-example.csv](football/football-event-tagging-example.csv) | The same events as a flat CSV | Same as above |
| [football-event-definitions-template.md](football/football-event-definitions-template.md) | Template for writing event definitions (pass, cross, clearance, carry, duel, tackle, interception, pressure) so two taggers reach the same call | [Football event definitions: pass, duel and pressure](https://trainmatricx.com/blog/football-event-definitions-pass-duel-pressure-tagging) |

### Basketball

| File | What it is | Guide |
|---|---|---|
| [basketball-annotation-example.json](basketball/basketball-annotation-example.json) | Player boxes with track IDs and jerseys, court keypoints, mask reference and shot/rebound events | [Basketball annotation service](https://trainmatricx.com/services/basketball-computer-vision-annotation) |
| [basketball-court-segmentation-class-map.json](basketball/basketball-court-segmentation-class-map.json) | Class map for court segmentation masks (floor, paint, lines, ignore), mask file rules, line ownership under FIBA and NBA rules, and QA measures | [Basketball court segmentation: paint and line masks](https://trainmatricx.com/blog/basketball-court-segmentation-mask-labeling-paint-lines) |

### Ice hockey

| File | What it is | Guide |
|---|---|---|
| [ice-hockey-annotation-example.json](ice-hockey/ice-hockey-annotation-example.json) | Line changes, puck positions with occlusion, shots, zone entries and faceoffs | [Ice hockey annotation service](https://trainmatricx.com/services/ice-hockey-annotation) |

### Tennis

| File | What it is | Guide |
|---|---|---|
| [tennis-match-tagging-example.csv](tennis/tennis-match-tagging-example.csv) | Point-by-point tagging: serve, direction, return depth, rally length, how the point ended, video timestamps | [Tennis match tagging service](https://trainmatricx.com/services/tennis-match-tagging) |

### Quality audit

| File | What it is | Guide |
|---|---|---|
| [sports-annotation-audit-report-template.md](quality-audit/sports-annotation-audit-report-template.md) | Report template for auditing a labeled sports dataset: sample plan, method, error rates with Wilson intervals, root causes, fix list | [Sports annotation audit checklist](https://trainmatricx.com/blog/sports-annotation-audit-checklist-independent-quality-review) |
| [sports-annotation-audit-error-log.csv](quality-audit/sports-annotation-audit-error-log.csv) | Error log to go with the report: one row per confirmed error, with spec rule and second-reviewer check | Same as above |

## Conventions

- **Coordinates.** Football files use metres on a 105 x 68 m pitch with the origin at the centre mark. Each file states its own coordinate system in its header, so check it before mixing files.
- **Unknown is null.** A jersey that can't be read, or a ball that can't be seen, is `null` with a note. It is never guessed.
- **Versions.** Each format carries a version string (`tm-football-1.1`, `tm-basketball-1.0`, `tm-hockey-1.0`). Event definitions have their own guideline version, separate from the file format.

## Licence

[CC BY 4.0](LICENSE). Copy, change and use these files in your own work, including commercial work. Please credit "Train Matricx" with a link to https://trainmatricx.com.

## Questions or fixes

Open an issue or a pull request. For annotation work on your own footage, see [trainmatricx.com](https://trainmatricx.com).
