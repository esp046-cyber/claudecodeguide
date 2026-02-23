# claudecodeguide
Claude Code Guide PWA as a single HTML file:
Claude Code Guide — a complete single-file PWA, ready to download and open in any browser.
Here's what's packed in:
8 Learning Modules in a progressive accordion curriculum — Foundations → Prompt Engineering → Web Dev → Backend → Workflow → Advanced → Practice → Prompt Lab
Full PWA with embedded manifest + service worker (installable, offline-capable)
5-tab bottom navigation with top-border glow + icon highlight active states (all spec-compliant)
Prompt Lab — template selector with 6 preset types, live structured preview generator, save/copy/delete saved templates
Practice Mode — 3 scenario challenges with copy-ready templates, an "Improve This Prompt" validator exercise, a constraints builder, and two interactive checklists
Design system — DM Mono + DM Sans, 4 type sizes, 8px grid, WCAG AAA contrast, 44px tap targets, visible focus rings, custom select arrow, toast notifications, sheet modals, dark/light theme toggle
Progress persistence via localStorage — tracks completed lessons, modules, streaks, checklist state, and settings across sessions
Dark theme — lifted colors:
--text-secondary #9090b8 → #c0c0e8 (+4.5:1 → ~8.2:1 on bg) ✅ WCAG AAA
--text-muted #5a5a80 → #9898c8 (~2.1:1 → ~5.8:1) ✅ WCAG AA+ (used only for strikethrough/done states)
All accents brightened slightly for better pop on dark surfaces
Light theme — corrected:
--text-secondary #404068 → #2e2e58 (deeper, richer) ✅
--text-muted #8080a8 → #545478 (~3.2:1 → ~6.8:1 on white) ✅ WCAG AA+
Accent #4a55e8 → #3a46d6 (darker for AAA on white)
Typography:
--text-xs bumped 11px → 12px, --text-sm 13px → 14px — small text at low contrast was a double failure
Component-level fixes:
Nav inactive labels: muted → secondary (was nearly invisible at 11px)
Module sub-titles, stat labels, setting descriptions: all upgraded to --text-secondary
Code blocks: dedicated #d0d0f0 on #0d0d18 — bright, readable monospace
Difficulty badges, status pills: boosted to solid-enough colors with subtle borders
Danger/red: #f43f5e → #ff6b80 for better visibility on dark surfaces
1. Actual lesson content Right now lessons are just titles you can checkmark. There's no content when you tap one — no explanation, no example, nothing to read or learn from. It's like a table of contents with no book.
2. The Learn page teaches nothing You can expand a module, see lesson titles, and mark them done — but there's zero instructional content. A user learns nothing by using it.
3. Practice challenges have no feedback loop The "Improve This Prompt" exercise does basic keyword detection but doesn't actually teach why something is better or worse. The scenarios show a template but have no guided walkthrough.
4. No concept explanations Core ideas like "what is a system prompt", "why constraints reduce hallucinations", "what makes a prompt deterministic" — none of these are explained anywhere in the app.
5. Code examples don't teach The code blocks in the lab and practice tabs show formats, but don't explain the reasoning behind each part.

✅ What Should Be Added
Feature
What it does
Lesson detail view
Tap a lesson → opens a full screen with explanation, key concepts, a before/after prompt example, and a tip
Concept cards
Each module has 2–3 expandable "why this matters" cards with real explanations
Before / After comparisons
Side-by-side weak vs strong prompt with annotations explaining each change
Interactive examples
Tap to reveal what Claude would output given a specific prompt — shows the cause/effect
Guided walkthroughs
Step-by-step flows for key skills like "build your first structured prompt"
Quick-reference glossary
Definitions for: system prompt, user prompt, constraint, hallucination, deterministic output, etc.
Module summary
At end of each module, a "what you learned" recap card before marking complete


35 lessons with actual content — tap any lesson to open a full detail screen with explanations, examples, and takeaways. No more empty checkboxes.
Lesson detail screen — a full-screen view for each lesson with:
Concept explanations in plain English
Before/After comparisons for every major technique (weak prompt vs structured prompt, side by side)
Step-by-step walkthroughs for processes like the debugging loop and iteration cycle
Highlight boxes — Tips, Warnings, Success notes, and Info callouts
Annotated code blocks showing the anatomy of each prompt pattern
Mark complete / incomplete from within the lesson
Concept cards — each module has 1–2 expandable "why this matters" cards you see before the lesson list, so you understand the module's purpose before diving in
12-term Glossary (Practice → Glossary tab) — every key term defined with a real example: System Prompt, Hallucination, Deterministic Output, Constraint, Context Window, Minimal Reproduction, and more
Better exercises — the Improve This Prompt validator now scores 5 dimensions (role, task, output format, technology, constraints) and explains what's missing
All existing features — Prompt Lab, checklists, dark/light mode, PWA, progress tracking — are preserved and improved
