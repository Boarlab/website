# Boarlab website

Built with [Jekyll](https://jekyllrb.com) and the [Minimalist](https://github.com/BDHU/minimalist) theme. Logo sources, the palette sheets and the GitHub images are in [Boarlab/brand](https://github.com/Boarlab/brand).

## Preview

```sh
docker compose up
```

Then open <http://localhost:4000>. Pages reload when you save. If you change `_config.yml`, restart with `Ctrl-C` and `docker compose up`.

The first start takes a few minutes while the gems install into `vendor/`. If your user ID isn't 1000, run `export UID GID=$(id -g)` first so the files Jekyll writes belong to you.

## Build and serve

```sh
docker compose run --rm -e JEKYLL_ENV=production jekyll bundle exec jekyll build
```

This writes the static site to `_site/`. To serve it with busybox:

```sh
busybox httpd -f -p 8080 -h _site -c httpd.conf
```

`httpd.conf` adds the file types busybox doesn't know, like `.svg` and `.webmanifest`. Without it, browsers may skip the SVG favicon and the web manifest.

## Files

| Path | What |
|---|---|
| `_config.yml` | Title, description, email, sidebar links, color scheme |
| `_data/brand.yml` | Palette, light and dark themes, fonts and logo spec. The site's colors come from here. |
| `assets/css/style.scss` | Theme overrides for colors and fonts |
| `_includes/head-custom.html` | Fonts and favicons in `<head>` |
| `index.md` | Home page |
| `assets/` | Favicons, logos, the social image and the Puffer logo |
