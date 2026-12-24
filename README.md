# khat website

[Live website](https://kodejeet.github.io/) · [App repository](https://github.com/kodejeet/khat) · [Install](https://kodejeet.github.io/khat/#install) · [Latest release](https://github.com/kodejeet/khat/releases/latest)

khat brings Gmail notifications to the GNOME desktop. This repository serves the homepage at [kodejeet.github.io](https://kodejeet.github.io/) through GitHub Pages.

The [project site](https://kodejeet.github.io/khat/) hosts the installer, [privacy policy](https://kodejeet.github.io/khat/privacy.html), [terms](https://kodejeet.github.io/khat/terms.html) and [support](https://kodejeet.github.io/khat/support.html).

## Updating the homepage

The canonical site lives in [khat/site](https://github.com/kodejeet/khat/tree/main/site) and deploys from the app’s [gh-pages branch](https://github.com/kodejeet/khat/tree/gh-pages). This repository mirrors the homepage, stylesheet and original screenshots. To refresh them from a sibling checkout of khat, run these commands in this repository.

```sh
cp -R ../khat/site/assets ../khat/site/style.css .
sed -E 's@href="(privacy|terms|support)\.html"@href="https://kodejeet.github.io/khat/\1.html"@g' ../khat/site/index.html > index.html
```

Keep the canonical URL and Google Search Console verification tag in the document head. Preview with `python3 -m http.server 8000 --bind 127.0.0.1` and open [localhost:8000](http://localhost:8000/).
