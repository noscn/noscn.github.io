# noscn.github.io

Source of [noscn.github.io](https://noscn.github.io/), built with [Hugo](https://gohugo.io/) and
published by GitHub Actions on every push to `main`.

- New post: add `content/posts/<slug>.md` with `draft: true`, preview with `hugo server -D`,
  then set `draft: false` and push.
- Drafts are never built in CI, so a draft can sit in the repository unpublished. The file is
  still readable by anyone in this public repository.
