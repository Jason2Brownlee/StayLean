# Stay Lean

Visit: http://JasonBrownlee.me/StayLean

## Run

How to run the book locally:

```bash
git clone https://github.com/Jason2Brownlee/StayLean.git
cd StayLean
hugo server
open http://localhost:1313/
```

## Install

Helpful reminder for how the site was created:

```bash
hugo new site StayLean
cd StayLean
git init
git submodule add https://github.com/alex-shpak/hugo-book themes/hugo-book
echo "theme = 'hugo-book'" >> hugo.toml
...
```

## Resources

* Hugo: https://gohugo.io/
* hugo-book theme: https://github.com/alex-shpak/hugo-book
* Deploy to GitHub Pages https://gohugo.io/host-and-deploy/deploy-to-github-pages/