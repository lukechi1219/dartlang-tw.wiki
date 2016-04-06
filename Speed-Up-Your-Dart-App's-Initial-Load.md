source: http://blog.sethladd.com/2014/04/speed-up-your-dart-apps-initial-load.html

**Location and order matters for scripts and CSS resources. Default projects from Dart Editor can be optimized.**

For my simple app, hosted on the public internet, the app loaded in approximately 1.29 seconds. There are two root causes: the unnecessary download of dart.js, and the blocked execution of dart.js.

I wanted the functionality of dart.js without the extra delay in startup. The solution was to move the script tags, and inline dart.js.

**Step one**, move the script tags into the <head> tag, before the CSS resource.

```html
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hugs</title>
    <script async type="application/dart" src="hugs.dart"></script>
    <script async data-pub-inline src="packages/browser/dart.js"></script>
    <link rel="stylesheet" href="styles.css">
  </head>
```

Dart apps don't begin until after DOMContentLoaded, so it's safe to start downloading the app as soon as possible (as long as the script tag is marked as async).

**Step two**, add an async attribute to the script tags. This attribute tells the browser not to block page parsing while the script is downloading and executing.

**Step three**: write a pub transformer to rewrite the HTML, and inline the contents of dart.js. Therefor, script_inliner, my new pub package and transformer, was born!

To install the transformer, add it to your pubspec.yaml dependencies:

```yaml
dependencies:
  script_inliner: ">=0.0.1 <0.1.0"
```

Then, add script_inliner to the list of transformers in your pubspec.yaml:

```yaml
transformers:
- script_inliner
```

Then, add a data-pub-inline attribute to script tags that should be inlined. For example:

```html
<script data-pub-inline src="packages/browser/dart.js"></script>
```

When you run pub build or pub serve, the transformer kicks in and inlines the script.

**Inlining dart.js, and moving the script tags, resulted in over 25% faster load times.**

