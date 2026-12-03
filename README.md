# My Personal Website

A [Jekyll](https://jekyllrb.com) site hosted on GitHub Pages, based on the
[Indigo](https://github.com/sergiokopplin/indigo) theme.

## Run locally

Requires Ruby 3.x (Ruby 4 is not supported by the `github-pages` gem).

```sh
bundle install
bundle exec jekyll serve
```

## Layout

- `_posts/`: blog posts (set `blog: true` to list one on the blog page)
- `_includes/main.css`: all styling, inlined into every page
- `projects/motionTracking/`: webcam demos

Write internal links and images as `{{ "/images/example.jpg" | relative_url }}`,
never as a full address.
