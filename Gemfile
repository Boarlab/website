source "https://rubygems.org"

gem "jekyll", "~> 4.3"

# Minimalist theme, installed from GitHub once by `bundle install` and cached in vendor/.
# Pinned to a commit so upstream changes can't break the site; bump `ref` to update.
gem "jekyll-theme-minimalist",
    git: "https://github.com/BDHU/minimalist.git",
    ref: "3b60d33fe88e3ba22226115a0ed7f2c030ea86c0"

group :jekyll_plugins do
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
  gem "jemoji"
end

# Needed by Ruby 3.x for `jekyll serve`, and for GitHub-flavoured Markdown.
gem "webrick"
gem "kramdown-parser-gfm"
