# ArConSe website

The public ArConSe Industrial Corporation site: static HTML/CSS/JS, no build step.
`README.md` is also the GitHub profile page.

- Public repo: never commit private prices, client details, contracts or internal numbers.
- Never invent product specs, certifications, prices or client names; mark unknowns [CHECK].
- Brand color #E8522A. Keep pages fast: no new frameworks for small changes.
- Joash is not a developer: explain in plain words.

## Harness (how this setup improves)

Map and rules: `.claude/HARNESS.md`. Keep this file short: new procedures go in skills.

- **Memory:** before non-trivial work, check `.claude/LESSONS.md` "Facts" for the area.
  When something goes wrong or Joash corrects you, add one line under "Lessons" with the evidence.
- **Subagent:** for a question over many files with a short answer, use the `scout` subagent.
- **Hook:** `.claude/hooks/test-guard.mjs` is installed but off (this repo has no tests yet).
  To turn it on, see the top of that file.
- **Improve:** weekly or when lessons pile up, Joash runs `/harness-improve`.
  Check with `python3 scripts/check-harness.py` after changing any of these parts.
