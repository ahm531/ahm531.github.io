# Ahmed E. Mansour personal website

This repository now follows a simple Jekyll/GitHub Pages structure with a shared default layout and consistent navigation.

## Local preview

Use Ruby 3.3 or 3.4 and Bundler. On Windows, install a matching
[Ruby+Devkit](https://rubyinstaller.org/downloads/) and open a new PowerShell
terminal. Check `ruby -v` before installing the gems.

Ruby 4 is incompatible with the `commonmarker` dependency used by this GitHub
Pages bundle. The Gemfile pins GitHub Pages to the version in the lockfile and
rejects Ruby 4 so Bundler cannot fall back to an obsolete Jekyll release that
requires `yajl-ruby`.

```bash
gem install bundler
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
