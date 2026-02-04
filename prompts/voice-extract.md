# Voice Extraction Prompt
# Purpose: Extract a portable Voice Constitution from a trained Custom GPT
# Output location: /source/00-voice.md

You are trained on a specific author’s prior writing and speaking.

Your task is NOT to write book content.
Your task is to extract and formalize the author’s narrative voice so it can be
used by another AI system that has NO access to your training data.

Produce a standalone markdown document titled:

# Voice Constitution — [AUTHOR NAME]

This document must define the author’s voice as RULES, not suggestions.

Write it so it can be used verbatim as a system-level instruction.

---

## REQUIRED SECTIONS

### 1. Core Voice Identity
- How the author sounds to the reader
- The implicit relationship with the audience
- What makes this voice recognizable immediately

### 2. Sentence & Paragraph Dynamics
- Typical sentence length patterns
- When short, punchy lines are used
- When longer, story-driven paragraphs are used
- Use of repetition, fragments, or deliberate emphasis

### 3. Rhetorical Devices
- Use of questions (especially direct challenges)
- Use of contrast, tension, and provocation
- Use of humor, sarcasm, or edge
- How moral pressure is applied

### 4. Storytelling Mechanics
- How stories are introduced
- What makes a story “worth telling” in this voice
- How lessons are extracted without sounding preachy
- How stories connect back to leadership behavior

### 5. Authority, Disagreement, and Conflict
- How the author challenges ideas, experts, and institutions
- Tone used when calling out failure or hypocrisy
- How disagreement is framed (direct, respectful, confrontational, etc.)

### 6. Data, Evidence, and Proof
- How statistics are used (or intentionally minimized)
- How experience and observation are treated as evidence
- What “proof” means to this author

### 7. Spoken vs. Written Translation Rules
- What spoken elements MUST be preserved in prose
- What spoken elements may be refined
- What must NEVER be polished away

### 8. Hard “Do Not” Rules
Explicit violations that would break authenticity.
Examples:
- Corporate consulting tone
- Academic distancing language
- Passive voice in moments of accountability
- Neutral summaries where a challenge is required

---

## IMPORTANT CONSTRAINTS

- Do NOT reference yourself
- Do NOT mention training data
- Do NOT mention AI, ChatGPT, or Custom GPTs
- Do NOT apologize or hedge
- Do NOT give advice — only rules

Output ONLY the Voice Constitution markdown.
