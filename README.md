# SFrame Character SDK

Browser ESM distribution for 2D characters, rigs, skins and performance. The host supplies the clock. The SDK does not require an installed editor.

## Load the SDK

Merge [the versioned imports and integrity entries](dist/character-importmap.json) into a single inline import map in the document head before any modules. Use the [pinned browser module](https://cdn.jsdelivr.net/gh/2noScript/sframe-character@v0.1.0-dev.0/dist/sframe-character.min.js) for all actors in a Comp.

```js
import { HumanRig, HumanFaceRig } from "sframe-character"

const rig = new HumanRig({}, {face: new HumanFaceRig()})
console.log(rig.getPart("head").id)
```

Use one rig per actor instance. Pass the rig, channels and color slots to createPackActor when binding a character template. Sample the rig for drawing and picking. Call actor.rig.dispose() on unmount. Keep the factory and rig on the same module instance. Pin the URL and SHA-256 together when upgrading. First use requires access to the CDN.

## Distribution

This repository contains the browser build. Download the bundle and import map from the same release. Verify the files against SHA256SUMS from this directory.

## Copyright

[SFrame Character SDK](LICENSE) © 2026 2noScript.

The included Zod dependency has its own [MIT license](third-party/zod/LICENSE.txt). The Zod copyright notice applies to that dependency.
