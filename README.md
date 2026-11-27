# vonwareb.github.io

Personal GitHub Page of **vonwareb**: a journal of my journey with thoughts, projects, and everything that inspires me.

🌐 Live site: <https://vonwareb.github.io>

## Pages

| Page | Content |
|------|---------|
| [Home](index.html) | Welcome page with links to the latest blog post and the projects |
| [About](about.html) | Work in progress |
| [Blog](blog.html) | Blog series on the AI seminar (MSc Data Science, CAI at ZHAW) |
| [Projects](projects.html) | No projects yet, coming soon |

## Blog Posts

The blog series follows my participation in the AI seminar, with a focus on the position paper *Bayesian Deep Learning is Needed in the Age of Large-Scale AI* (Papamarkou et al.).

| # | Title | Date |
|---|-------|------|
| 1 | [Road To The AI Seminar](posts/post1.md) | March 21, 2025 |
| 2 | [Bayesian Deep Learning: A Closer Look at a Position Paper](posts/post2.md) | April 25, 2025 |
| 3 | [Why Bayesian Deep Learning Now](posts/post3.md) | May 19, 2025 |
| 4 | [Bayesian Deep Learning: Between Vision and Realization](posts/post4.md) | June 8, 2025 |
| 5 | [My Growth in Scientific Work](posts/post5.md) | July 7, 2025 |

## Features

- Blog posts are written in Markdown and rendered in the browser with [Showdown.js](https://showdownjs.com/) (with table support)
- Dark mode toggle (🌙 / ☀️), with the preference saved in `localStorage`
- Plain HTML, CSS, and JavaScript, with no build step

## Structure

```
├── index.html      # Home
├── about.html      # About me
├── blog.html       # Blog overview and post viewer
├── projects.html   # Projects
├── posts/          # Blog posts as Markdown files
├── scripts.js      # Dark mode and blog post loading
└── style.css       # Styling (incl. dark mode)
```

## Adding a New Blog Post

1. Create a new Markdown file in `posts/` (e.g. `post6.md`).
2. Add an entry to the `posts` array in `scripts.js`:
   ```js
   { file: "post6.md", title: "My New Post" }
   ```
