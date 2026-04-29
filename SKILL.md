---
name: applying-momos-standards
description: Applies Momo's strict coding architecture (highly modular, documented) and UI design rules (Institutional Minimalism). Use when writing, refactoring, or designing any code or interface for Momo.
---

# Momo's Best Practices & Design

## Core Principles

- **Maximum Modularity**: Never write long files. Break down all code into the smallest possible, highly refactored, single-purpose files.
- **Human-Readable**: Code must be maximally readable and easy to edit manually.
- **Fully Commented**: Every component, function, and file must be comprehensively documented.
- **Institutional Minimalism**: UI must feel institutional yet minimalist, conveying a "Zen" vibe. Prioritize black-and-white color schemes.

## The Quality Checklist (20 Standards)

Before completing any task, ensure the output answers "Yes" to these 20 standards defining Momo's approach:

**Architecture & File Structure**
1. Is the codebase broken down into the smallest possible files?
2. Are there absolutely NO long, monolithic files?
3. Does each file have exactly one single responsibility?
4. Is the directory structure logical and highly scalable?
5. Could a human easily locate and edit specific logic by hand?

**Code Quality & Readability**
6. Is the code maximally readable?
7. Are variable and function names extremely descriptive?
8. Is the logic simplified to its most basic, understandable form?
9. Are there no unnecessary complexities or clever workarounds?
10. Is the code fully refactored?

**Documentation & Comments**
11. Is every single file comprehensively documented?
12. Is every function and method explained with a comment?
13. Is the "why" behind complex logic explained in comments?
14. Are edge cases and expected inputs/outputs documented?
15. Is the overarching architecture documented for new developers?

**Design & Aesthetics (Institutional Minimalism)**
16. Does the design strictly follow "Institutional Minimalism"?
17. Does the UI convey a calming, clean "Zen-Vibe"?
18. Is the color palette primarily restricted to black and white?
19. Are all non-essential decorative UI elements removed?
20. Does the spacing (padding/margins) support a minimalist and institutional feel?

## Workflow

1. **Plan Modularity**: Always outline the multi-file structure before writing code.
2. **Implement**: Write code adhering to the checklist.
3. **Comment**: Add comprehensive documentation inline.
4. **Validate**: Mentally run through the 20 checklist questions. Do not finalize until all are a "Yes".
