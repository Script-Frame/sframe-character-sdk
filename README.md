# SFrame Character SDK

Browser ESM distribution for 2D characters, rigs, skins and performance. The host supplies the clock. The SDK does not require an installed editor.

## Load the SDK

Merge [the versioned imports and integrity entries](dist/character-importmap.json) into a single inline import map in the document head before any modules. Use the [pinned browser module](https://cdn.jsdelivr.net/gh/2noScript/sframe-character-sdk@v0.1.0-dev.1/dist/sframe-character-sdk.min.js) for all actors in a Comp.

```js
import { HumanRig, HumanFaceRig } from "sframe-character-sdk"

const rig = new HumanRig({}, {face: new HumanFaceRig()})
console.log(rig.getPart("head").id)
```

Use one rig per actor instance. Pass the rig, channels and color slots to createPackActor when binding a character template. Sample the rig for drawing and picking. Call actor.rig.dispose() on unmount. Keep the factory and rig on the same module instance. Pin the URL and SHA-256 together when upgrading. First use requires access to the CDN.

## Distribution

This repository contains the browser build. Download the bundle and import map from the same release. Verify the files against SHA256SUMS from this directory.

## Copyright

[SFrame Character SDK](LICENSE) © 2026 2noScript.

<details>
<summary>Third-party dependency notice · Zod only</summary>

MIT License

Copyright (c) 2025 Colin McDonnell

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>
