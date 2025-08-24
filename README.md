# Webstorm-66265

https://youtrack.jetbrains.com/issue/WEB-66265/Navigation-does-not-work-when-CSS-layer-with-CSS-modules-are-used

TLDR: Webstorm does not index css classes inside of css `@layer` modules.

Workaround: Run a postcss processor that cascades layers to a single bundled file.

```bash
npm i -g postcss-cli
npm i -D postcss postcss-import @csstools/postcss-cascade-layers
```

`postcss.config.js`

```js
module.exports = {
    plugins: {
        'postcss-import': {},
        '@csstools/postcss-cascade-layers': {},
    },
};
```

```bash
postcss acme.css -o acme.bundled.css 
```