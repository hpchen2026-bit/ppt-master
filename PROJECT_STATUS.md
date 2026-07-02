# PPT Master Secondary Development Status

## Repository

- Upstream: https://github.com/hugohe3/ppt-master
- Fork: https://github.com/hpchen2026-bit/ppt-master
- Local path: `/Users/rice/.feishu-codex-bridge/projects/PPT 训练计划/ppt-master`

## Local Bootstrap

- Python runtime used: `/Users/rice/.local/bin/python3.11`
- Virtual environment: `.venv/`
- Dependency install command:

```bash
.venv/bin/python -m pip install -r requirements.txt
```

## Verified Smoke Test

A minimal one-slide export was verified locally through the native PPTX pipeline.

- Test project: `projects/smoke_test_ppt169_20260702`
- Export: `projects/smoke_test_ppt169_20260702/exports/smoke_test_20260702_222130.pptx`
- Result: valid Microsoft OOXML `.pptx`
- Validation: 1 slide, 7 shapes
- Export mode reported by tool: `Native DrawingML shapes`

Commands used:

```bash
.venv/bin/python skills/ppt-master/scripts/project_manager.py init smoke_test --format ppt169
.venv/bin/python skills/ppt-master/scripts/project_manager.py validate projects/smoke_test_ppt169_20260702
.venv/bin/python skills/ppt-master/scripts/finalize_svg.py projects/smoke_test_ppt169_20260702
.venv/bin/python skills/ppt-master/scripts/svg_to_pptx.py projects/smoke_test_ppt169_20260702
```

## Development Direction

Initial secondary-development targets:

1. Hermes skill wrapper for stable Feishu/Hermes invocation.
2. Hospital and operations-report templates.
3. Data-to-PPT workflows for CSV, Excel, SQLite, and PostgreSQL-backed reports.
4. PPT quality checks for overflow, overlap, weak hierarchy, and low-resolution assets.
5. Template-fill workflow tuned for existing hospital presentation decks.

## Notes

- Do not commit `.venv/`, generated private documents, hospital source files, or model/API keys.
- Keep `origin` pointed at the fork and `upstream` pointed at the original project.
- Pull upstream updates with:

```bash
git fetch upstream
git rebase upstream/main
```
