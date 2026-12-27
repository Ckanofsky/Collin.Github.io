# [Collin Kanofsky — Engineering Portfolio](https://ckanofskyschool.github.io/Collin.Github.io/)

A Jekyll site hosted on GitHub Pages.

## Where things are

| What | File |
| --- | --- |
| Home page text: header, projects, about, skills, contact | `_data/home.yml` |
| Menu links for each page | `_data/navigation.yml` |
| Robopack page text | `_data/sitetext.yml` |
| Robopack build sections | `_portfolio/` |
| Robopack daily journal | `_DailyJournal/` |
| Home page layout | `_layouts/home.html`, `_includes/home_*.html` |
| Robopack page layout | `_layouts/robopack.html` |
| Styles | `_sass/` |

## Adding a project photo

Put the image in `assets/img/projects/`, then set `image:` on that project in `_data/home.yml`:

```yaml
image: assets/img/projects/frisbee.jpg
```

Projects without an `image:` show a "photo coming soon" placeholder.
