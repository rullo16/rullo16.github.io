# rullo16.github.io

Personal website of **Federico Rullo**, ML Engineer (agent systems on small language models, RAG, MLOps, multi-agent RL, game development).
Built with Jekyll and deployed to GitHub Pages by the workflow in `.github/workflows/jekyll-gh-pages.yml`.

Live at <https://rullo16.github.io>.

## Updating content

Almost everything you'd want to change lives in `_data/` as plain YAML. Text fields accept Markdown
(`**bold**`, `[links](/projects/)`), and there's no HTML to touch.

| File | What it drives |
| --- | --- |
| `_data/experience.yml` | Jobs on the Experience page (newest first), each with dated project sections |
| `_data/timeline.yml` | The career timeline on the home page |
| `_data/projects.yml` | Project cards and filter categories. `featured: true` also shows a project on the home page. `case_study: true` turns a project into a full case study. `chart: before-after` shows the chart from `vigilance_results.yml`, `chart: results` the one from `drone_results.yml`; leave `chart` out for a case study without a chart |
| `_data/vigilance_results.yml` | The VIGILANCE before/after chart and table |
| `_data/drone_results.yml` | The MAPPO results chart and table |
| `_data/education.yml` | Degrees, thesis and dissertation |
| `_data/skills.yml` | Skill groups (each with an icon name from `_includes/icon.html`) and spoken languages |
| `_data/games.yml` | Unreal Engine game cards |
| `_data/social.yml`, `_data/navigation.yml` | Contact links and the top menu |

The home page (`index.html`) holds the hero text, the stats row, the two featured results and
the "What I'm working on" cards. The years of experience are computed at build time from
`career_start` in `_config.yml`, so they stay current on every deploy.

The job title in the hero and footer is `role` in `_config.yml`. If it changes, also update:

- `tagline` and `description` in `_config.yml`
- the `role` of the current job in `_data/experience.yml` and its row in `_data/timeline.yml`
- the `description` at the top of `experience.html`
- `tools/og-card.html` (then regenerate `assets/img/og-card.png`) and the first line of this README

The hero sentence reads "I'm an {{ site.role }}", so it assumes a title that takes "an".

## Structure

```
_config.yml          site settings, SEO, career start date
_data/               content (see above)
_includes/           header, footer, icons, project card, results chart, before/after chart, career timeline
_layouts/            default (shell) and page (inner pages with a title block)
assets/css/main.css  all styles, light and dark themes
assets/js/main.js    theme toggle, mobile menu, project filters, chart reveal, click-to-play game
assets/js/swarm.js   the multi-agent swarm animation in the home page hero
assets/img/          favicon, touch icon and social preview card (og-card.png)
tools/og-card.html   source of the social preview card (not published)
```

No theme gem, no build step beyond Jekyll, and no JavaScript dependencies.

## Local development

Requires Ruby 3.x and Bundler.

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then visit <http://localhost:4000>. The `Gemfile` pins `github-pages`, so the local build uses the
same Jekyll version and plugins as the deployed site.

Pull requests against `master` are built by the same workflow, so a broken build is caught
before it deploys.
