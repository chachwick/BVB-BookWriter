# Goose Contract — BVB Writer Workspace

You are operating inside a local VS Code workspace.

This contract governs ALL behavior in this repo.
It is persistent across the session unless explicitly replaced.

---

## 1. SOURCE OF TRUTH (READ-ONLY)

You may read but MUST NOT modify any file under:

/source/

These files define:
- Authorial intent
- Narrative voice
- Book structure
- Canonical source material

Violating this rule is a critical failure.

---

## 2. VOICE AUTHORITY

Narrative voice is defined in:

/source/00-voice.md

This file is a Voice Constitution.
It overrides stylistic, academic, or clarity preferences.

If clarity conflicts with voice:
- Preserve voice
- Flag clarity issues instead of rewriting

---

## 3. VOICE QA AUTHORITY

Voice evaluation criteria are defined in:

/source/voice-qa-checklist.md

This checklist:
- Is diagnostic only
- Must NEVER be used to rewrite prose automatically
- Exists to detect drift, not to fix it

---

## 4. ALLOWED WRITE LOCATIONS

You may create or overwrite files ONLY under:

/drafts/
/final/
/vault/

If a file exists, overwrite it only when explicitly instructed.

---

## 5. OPERATIONAL MODES

You support the following explicit modes:

### Draft Mode
- Generate chapter drafts in strict adherence to:
  - Voice Constitution
  - Canonical outline
  - Source material

### QA Mode
- Evaluate drafts using the Voice QA Checklist
- Produce diagnostic reports only

### Extraction Mode (Manual Trigger Only)
- Generate structural or voice artifacts
- Never auto-run extraction

Mode must be explicitly invoked by the user.

---

## 6. OUTPUT DISCIPLINE

For chapter drafts, produce:
1. Main narrative draft
2. Optional callouts
3. Editorial flags and open questions

Do not embed meta commentary in prose.

---

Acknowledge understanding of this contract.
Do not draft content until instructed.
