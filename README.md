# mattsheehan.dev

Personal site for Matthew Sheehan. The source is Jekyll. Pushes to `master` publish the site to GitHub Pages at <https://mattsheehan.dev>.

## Local setup

Ruby 3.4.13 (`.ruby-version`, `mise.toml`). Node is only there so Autoprefixer can run during the build.

```sh
bundle install
bundle exec jekyll serve
```

A production build, which is what GitHub Actions runs:

```sh
JEKYLL_ENV=production bundle exec jekyll build
```

Posts marked `published: false`, and anything under `_drafts/`, stay out of `_site`.

## Deploy

`.github/workflows/pages.yml` builds the site and deploys the `_site` artifact with `actions/deploy-pages`. The custom domain is `mattsheehan.dev` (`CNAME`).

GitHub still needs a few settings that cannot be committed: the repository has to be public (this one is private, and Pages on a private repo needs a paid plan), and Settings → Pages → Source has to be GitHub Actions. After the first deploy, set the custom domain to `mattsheehan.dev` and turn on Enforce HTTPS once the certificate is ready.
