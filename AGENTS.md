# AGENTS.md — Contributor & Cloud Agent Guidelines (`antigravity-theme-starlight`)

> **中文摘要（家规）**：本仓库为 `antigravity-starlight-suite` 的官方原生 `/theme` 轻量主题插件。**严禁云端代理擅自修改壁纸图片、Logo 或已定稿的主题色板**；请专注于 JSON 校验 CI、文档润色、Issue/PR 模板与仓库规范维护，所有改动一律通过 Pull Request 提交审阅。

---

## 1. Project Scope & Hard Invariants

- Pure declarative native theme plugin for Google Antigravity (`>= 2.42.0`).
- Zero build steps, zero runtime dependencies, zero `node_modules`.
- Main manifest: `plugin.json`; theme definitions: `themes/starlight-dark.json` and `themes/starlight-light.json`.

---

## 2. Do-Not-Touch Artistic Boundaries

Unless explicitly instructed by the task prompt, **DO NOT modify**:
- Any image or SVG under `assets/`.
- Hand-tuned color values, contrast ratios, or wallpaper references inside `themes/starlight-dark.json` and `themes/starlight-light.json`.
- `LICENSE` and `NOTICE.md` copyright/non-commercial clauses.

---

## 3. Ideal Tasks for Cloud Agents (Jules)

- **CI Validation**: Adding a lightweight `.github/workflows/validate.yml` to verify all JSON files (`plugin.json`, `themes/*.json`), ensure every referenced asset path exists on disk, and check hex color syntax.
- **Repository Hygiene**: Adding `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`, and `CHANGELOG.md`.
- **Documentation Sync**: Keeping `README.md` and `README.en.md` clear, typo-free, and synchronized with `plugin.json`.

---

## 4. Mandatory Verification Before Opening a PR

```bash
python3 -c '
import json, pathlib
root = pathlib.Path(".")
for fp in [root / "plugin.json", *(root / "themes").glob("*.json")]:
    data = json.loads(fp.read_text(encoding="utf-8"))
    print("JSON OK:", fp)
logo = json.loads((root / "plugin.json").read_text(encoding="utf-8")).get("logo")
if logo:
    assert (root / logo).is_file(), f"Missing logo: {logo}"
print("ASSETS OK")
'
```

Keep PRs minimal, clean, and include a concise bilingual (Chinese + English) PR description.
