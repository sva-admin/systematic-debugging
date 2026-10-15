<p align="center"><a href="https://loop.sv-academy.org"><img src="https://raw.githubusercontent.com/sva-admin/claude-skills/main/assets/sv-academy-512.png" width="96" alt="Silicon Valley Academy"/></a></p>

# systematic-debugging

Stops the guess-and-patch loop: Claude has to name the cause and show the evidence before it is allowed to edit your code.

## Try it

Paste this into Claude Code:

```
Install the skill from https://github.com/sva-admin/systematic-debugging, then debug why my checkout endpoint returns 500 on the second request but works on the first.
```

## What changes

Without it, a bug report gets a fix in about four seconds, then another fix, then a third, and forty minutes later nobody can say what was actually wrong.

With it, you get a written reproduction, an evidence ledger of what was checked and what it ruled out, one named cause with a prediction that was tested, a failing test written before the fix, and a single edit at the source of the bad value instead of at the line that choked on it.

It also knows when to stop. Two disproven predictions in a row means the mental model is wrong, not the fix, so it goes and reads the implementation instead of generating a fifth guess. Four attempts that each uncover a new problem elsewhere gets named out loud as a design problem rather than quietly patched again.

## Learn it free, step by step:

[Find the bug, not the guess](https://loop.sv-academy.org/articles/find-the-bug-not-the-guess)

## Credit

Inspired by systematic-debugging by sickn33 (https://github.com/sickn33/antigravity-awesome-skills). This is an independent SV Academy implementation.

We read the original to understand the job it does, then closed it and wrote these instructions from scratch. The upstream collection carries a mixed licence (MIT for code, CC BY 4.0 for content) and the provenance of that particular skill's text is not tracked in its sources file, so we took the clean-room route rather than adapt text whose chain of title we could not confirm. No sentence or section here is copied. The SV Academy text is MIT, see [LICENSE](LICENSE).

## More from Silicon Valley Academy

- All of our published skills: [github.com/sva-admin/claude-skills](https://github.com/sva-admin/claude-skills)
- Courses and free lessons: [sv-academy.org](https://sv-academy.org)
- Software and AI built for your business: [svinnovation.com](https://svinnovation.com), Silicon Valley Innovation, the company behind SV Academy
