# Juicy Sounds

Real mechanical keyboard sounds for web apps. Drop it in and make typing feel good.

Uses recorded Cherry MX Black, Blue, and Topre Purple key packs played through the Web Audio API, with zero dependencies and graceful autoplay handling.

**[Try the live demo](https://pibulus.github.io/juicy-sounds/)**

![Juicy Sounds mechanical keyboard demo with Cherry MX Black, Blue, and Topre Purple packs](screenshots/hero.png)

## Quick start
Copy `sounds/keyboard-packs/` into your app's static/public folder, then attach to any inputs:

```js
import { SimpleTypeWriter } from './SimpleTypeWriter.js';

const typewriter = new SimpleTypeWriter({
  basePath: '/sounds/keyboard-packs/'
});

await typewriter.init();
typewriter.attach('input, textarea');
```

## Deep dive
- Framework recipes (Fresh, Next.js/React, Vite/SvelteKit), volume/pack options, and troubleshooting live in [`docs/RECIPES.md`](./docs/RECIPES.md).

## License
[MIT](LICENSE). Built by [Pablo](https://madebypablo.app) in Melbourne and Bangkok.
