# Lamha Portfolio: working rules for Claude Code

Personal portfolio and CV site for Lamha Bhatnagar, hosted on GitHub Pages:
https://lamhabhatnagar.github.io/lamha-portfolio/
Repo: https://github.com/lamhabhatnagar/lamha-portfolio (branch: main)

Files: index.html (all content), style.css (all styling), assets/, favicon.svg, Lamha-Bhatnagar-CV.pdf

## Publishing rules

Never publish changes without my review. For every change to the site, follow this workflow:

1. Make the change on a new branch, never directly on main. Name it after the change in kebab-case (for example experience-new-bullets).
2. Commit the change with a clear message. Do not merge to main and do not push to main.
3. Before asking me anything, give me a preview section containing:
   - A short plain-language summary of what changed (which sections or files).
   - The diff, or a clear before/after of the changed text.
   - A ready-to-run command to preview the branch locally, using a local web server (do NOT use "open index.html": opened as a file, the browser blocks the tool icons, which are loaded as CSS masks, so they look missing):
     cd ~/Desktop/"Lamha Portfolio" && git checkout <branch-name> && python3 -m http.server 8000
     then open http://localhost:8000 (press Ctrl+C in the terminal to stop the server).
   - What to check in the preview, including mobile width.
4. Stop and wait. Do not publish until I explicitly say "publish" (or "approved").
5. Only after I approve: merge the branch into main, push, and tell me the live URL and that GitHub Pages may take a minute or two to update.
6. After publishing, tell me how to undo it (the commit to revert) in one line.

## Scope rules

- Change only what I asked for. Do not reword, restyle or reorder anything else.
- If I ask for text to be added, use my exact wording unless I ask you to rephrase it.
- If something I asked for looks inconsistent with the rest of the page (for example conflicting dates or numbers), flag it in the preview instead of silently changing it.
