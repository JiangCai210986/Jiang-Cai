# Jiang Cai — Portfolio

Personal portfolio site. Plain HTML, CSS and JavaScript in a single file, with no build step. It is hosted on GitHub Pages.

## Edit your content

Open `index.html` and scroll to the `SITE` object near the bottom. Every section of the page is built from it. Replace each line marked `TODO`:

- `work` — 3 to 6 projects, each with a Problem, an Approach and an Outcome
- `experience` — 2 or 3 bullet points per role
- `resume` — add a `resume.pdf` file to the repo root

The **Open source** section fills itself from your public GitHub repos. Forks are skipped, and the repos with the most stars appear first. Give your repos a description and topics so the cards look good.

## Publish on GitHub Pages

1. Push these files to the `main` branch.
2. In the repo, go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, then pick `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://jiangcai210986.github.io/Jiang-Cai/`.

If you want the shorter address `https://jiangcai210986.github.io/`, name the repo `JiangCai210986.github.io` instead.

## Preview locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```
