## Embedded URL problems

Sometimes embedded urls do not function properly in `html` documents produced with markdown/knitr using the standard `[text](url)` syntax.  The diagnostic is that the links work in the `html` document, until you publish it to Rpubs.  At that point, clicking the link (which remains highlighted) generates a crash icon.

See [this Rstudio post](https://support.rstudio.com/hc/en-us/articles/201105636-Using-external-links-in-RPubs) for an explanation.  The solution is to use explicit `html` syntax, as noted there.  The solution on that page has one small error (an extraneous `\`), so here is the corrected version.

```
<a href="url here" target="_top">(text to display here)</a>
```