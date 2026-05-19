# WCAG 2.2 Accessibility Checker — Claude Skill

A Claude skill that audits any content against the **Web Content Accessibility Guidelines (WCAG) 2.2** and produces a structured, actionable accessibility report.

**Author:** Courtney Stephenson  
**Version:** 1.0  
**Default conformance level:** WCAG 2.2 Level AA

---

## What it does

Point it at any content — HTML, Markdown, a UI component description, or a document — and it will:

- Evaluate each applicable WCAG 2.2 success criterion and return a **✅ PASS**, **❌ FAIL**, **⚠️ PARTIAL**, or **— N/A** verdict
- Highlight the **8 criteria that are new in WCAG 2.2** (not present in WCAG 2.1) with a 🆕 badge
- Provide a **summary table** of all verdicts at a glance
- Give **specific, actionable remediation steps** with corrected code examples for every failure
- Produce a **prioritised action plan** ranked by severity (Level A failures first)
- Be transparent about criteria that cannot be assessed from the provided input format

---

## Supported content types

| Content type | What gets checked |
|---|---|
| **HTML / CSS** | Alt text, labels, contrast ratios, heading hierarchy, ARIA, focus indicators, link text, lang attribute, autocomplete, and more |
| **Markdown / plain text** | Heading structure, link text, image references, redundant entry, reading level |
| **UI component descriptions** | Keyboard interaction model, ARIA roles/states, focus management, target size |
| **Documents** | Heading hierarchy, alt text, table headers, link text, language |

---

## WCAG 2.2 new criteria

This skill explicitly checks the criteria that are **new in WCAG 2.2** and not present in WCAG 2.1:

| Criterion | Level | What it checks |
|---|---|---|
| 2.4.11 Focus Appearance | AA | Focus indicators must meet minimum size and contrast |
| 2.5.7 Dragging Movements | AA | Dragging actions need a single-pointer alternative |
| 2.5.8 Target Size (Minimum) | AA | Interactive targets must be at least 24×24 CSS pixels |
| 3.2.6 Consistent Help | A | Help mechanisms must appear consistently across pages |
| 3.3.7 Redundant Entry | A | Don't make users re-enter information they've already provided |
| 3.3.8 Accessible Authentication (Minimum) | AA | Authentication must not rely solely on cognitive function tests |
| 3.3.9 Accessible Authentication (Enhanced) | AAA | No cognitive tests in authentication, no exceptions |

---

## Example output

```
# WCAG 2.2 Accessibility Audit Report

**Content audited:** Contact form (HTML)
**Conformance level:** Level AA
**Audit date:** 2026-05-14

## Summary

| Verdict     | Count |
|-------------|-------|
| ✅ PASS     | 14    |
| ❌ FAIL     | 19    |
| ⚠️ PARTIAL  | 4     |
| — N/A       | 21    |
| **Total applicable** | 37 |

**Overall conformance:** DOES NOT CONFORM to WCAG 2.2 Level AA

---

### 1.1.1 Non-text Content (Level A) — ❌ FAIL

**Finding:** `<img src="banner.jpg" />` is missing an `alt` attribute.

**Remediation:** Add descriptive alt text: `<img src="banner.jpg" alt="Team working together in a modern office" />`

...

## 🛠️ Prioritised Remediation Plan

### Critical (Level A failures — fix immediately)
1. Add `lang="en"` to the `<html>` element
2. Associate all form inputs with `<label for="...">` elements
...
```

---

## Installation

### Option 1: Install the `.skill` file directly

1. Download [`wcag-checker.skill`](./wcag-checker.skill)
2. Open Claude (desktop app or Claude Code)
3. Drag the `.skill` file into the Claude window, or run:
   ```bash
   claude skill install wcag-checker.skill
   ```

### Option 2: Use the source

Clone this repo and point Claude at the skill folder:
```bash
git clone https://github.com/YOUR_USERNAME/wcag-checker-skill.git
```
Then in Claude Code, add the skill path to your configuration.

---

## Usage

Just describe what you want checked — the skill will trigger automatically:

```
Check this HTML for WCAG 2.2 accessibility issues.

Is this form accessible?

Does my component pass WCAG 2.2 Level AA?

Audit this Markdown document for accessibility.
```

To target a specific conformance level:
```
Check this against WCAG 2.2 Level A only.
Check this for full WCAG 2.2 Level AAA conformance.
```

---

## Report structure

Every audit produces:

1. **Header** — what was audited, conformance level, date
2. **Summary table** — verdict counts at a glance
3. **Overall conformance verdict** — CONFORMS / DOES NOT CONFORM / PARTIALLY CONFORMS
4. **Criterion-by-criterion breakdown** — grouped by WCAG principle (Perceivable → Operable → Understandable → Robust)
5. **Prioritised remediation plan** — Critical (Level A) → Important (Level AA) → Recommended

---

## Files

```
wcag-checker.skill              ← Install this in Claude
wcag-checker/
├── SKILL.md                    ← Skill instructions
└── references/
    └── wcag22-criteria.md      ← Full WCAG 2.2 criteria reference (all 78 criteria)
```

---

## License

MIT — feel free to use, modify, and share.
