# sopopoola.github.io

Personal academic website, built with [Jekyll](https://jekyllrb.com) and the
[Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme.
GitHub Pages rebuilds the site on every push to `main`.

## Updating content

| To change | Edit |
|---|---|
| Publications | `_data/publications.yml` |
| Courses | `_data/courses.yml` |
| Committees and service | `_data/service.yml` |
| Grants, awards, training | `_data/honors.yml` |
| Students | `_data/team.yml` |
| Top menu | `_data/navigation.yml` |
| Sidebar, contact details, theme version | `_config.yml` |
| Bio | `index.md` |
| Page introductions | `_pages/` |
| CV | replace `files/Saheed_CV.pdf` |

### New blog post

Create `_posts/YYYY-MM-DD-my-title.md`; it is published at `/blog/my-title/`.

```markdown
---
title: My title
excerpt: One-line summary for the lists
tags: [conferences]
---

Post text in Markdown.
```

### Post published on Medium

Create a post file as above, but add a `link` and use a one or two sentence
summary as the text. The title in the blog list then opens the Medium article.

```markdown
---
title: "My title"
link: https://medium.com/@saheedpopoola/my-title-123456789abc
tags: [software engineering]
---

Short summary of the article.
```

## Running locally

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>. The build downloads the theme, so it needs
an internet connection.
