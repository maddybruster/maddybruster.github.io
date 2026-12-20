# maddybruster.github.io

Source for maddybruster.com: a Hugo site deployed to GitHub Pages by
`.github/workflows/hugo.yml` on every push to `main`, and once a day.

## Run locally

```sh
hugo server
```

Drafts (`draft: true`) show locally and are labelled; they never publish.

## Where things live

- **Work** comes from the Are.na channel set as `arenaChannel` in `config.toml`.
  Each image block is a project; its description is the caption. The daily
  rebuild picks up changes.
- **About** is `content/about.md`, shown as a section on the homepage.
- **Blog** posts are in `content/blog/`. Start one with
  `hugo new blog/my-post.md`, or use the editor at `/admin/` (needs a
  fine-grained GitHub token with Contents: Read and write on this repo).
  Blog appears in the nav once a post is published.
- **Styles** are all in `assets/css/main.css`.

## Writing posts

- `---` on its own line: 96px of blank space
- `{{< line >}}` on its own line: a thin grey line
- `![description](image.jpg "caption")`: image with a caption

Leave a blank line above dividers.
