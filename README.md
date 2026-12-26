<img src="docs/assets/cover.png" width="1280" alt="Voice Debug Harness. Same audio. Every test.">

# Voice Debug Harness

**Same audio. Every test.**

Feed a WAV into a Chromium microphone. Repeat your voice tests without
repeating yourself.

Control the feed from Playwright. Your app receives it through
`getUserMedia()`, so you can replay the same input without speaking into
your laptop.

![Claude Code running the real isolated Chromium browser check](docs/assets/microphone-demo.png)

[Watch the recording](docs/assets/microphone-demo.webm) · [API & CLI reference](docs/reference.md) · [MIT license](LICENSE)

## Check two turns on the same microphone

With Node.js 20+ and Git, try the bundled synthetic WAV. The first command after cloning measures the file with no dependencies.

```sh
git clone https://github.com/firstbitelabsllc/voice-debug-harness.git
cd voice-debug-harness
node cli.mjs energy
```

Expect `samples=57600` and `rms=0.1739`. To prove the sound actually reaches a browser, run:

```sh
npm ci --ignore-scripts
npx playwright install chromium --only-shell
node browser-smoke.mjs
```

The check opens one fake Chromium microphone and prints a single JSON result. Look for `ok: true` and four measurements:

| Measurement | Expected RMS |
| --- | --- |
| `baselineEnergy` before playback | below 0.02 |
| `browserEnergy` during the first feed | above 0.02 |
| `betweenFeeds` after the WAV ends | below 0.02 |
| `replayEnergy` on the same stream | above 0.02 |

Unexpected audio in either quiet window, even a peak, fails the check. The fixture tests audio delivery. To test recognition, supply a recording you own and assert your app's transcript or action.

## Try the visual demo

For a visible window, install the full browser after `npm ci`:

```sh
npx playwright install chromium
npm run demo
```

Click **Feed the WAV**. The browser microphone starts quiet, receives the
2.4-second fixture, then returns to silence. The waveform and RMS value come
from a Web Audio analyser connected to that stream. Close the window to exit.

## Use the API in a test

In a Playwright project, install from GitHub or use `npm install /path/to/voice-debug-harness` with a local clone:

```sh
npm install --ignore-scripts git+https://github.com/firstbitelabsllc/voice-debug-harness.git
```

The example assumes an existing Playwright `page` with microphone permission. If needed, run `npm install -D playwright` and `npx playwright install chromium` first.

```js
import { readFile } from "node:fs/promises";
import { installMicFeed, feedAudio } from "voice-debug-harness";

await installMicFeed(page);
await page.goto("http://localhost:3000");
await page.getByRole("button", { name: "Start listening" }).click();

const wav = await readFile("fixtures/hello.wav");
await feedAudio(page, wav);
// Assert what your app should do after hearing the clip.
```

Install the override before navigation; feed audio after your app opens its
microphone. Use a disposable Chromium context. The package makes no network
calls and needs no model account.

The override supplies audio only, even for a combined camera and microphone request. Use mono PCM16 WAV input.

## Run the checks

```sh
npm test                 # WAV handling, energy measurement, input validation
npm run test:browser     # quiet → WAV → quiet → replay on one stream
npm run test:consumer    # install and use the packed package
```

Run `npm run test:browser:regression` to see the check reject a short burst, a looping clip and a microphone that only plays once. The suite also verifies that stopping tracks releases their audio contexts.

GitHub Actions runs these checks on pull requests, pushes to `main`, and all
tags. Feature-branch pushes use the pull request run instead of starting a
duplicate suite. Use the **Run workflow** button on the `ci` workflow for a
branch that needs remote proof before a pull request exists. Security scans
keep their independent triggers.

## Code review

`.coderabbit.yaml` configures CodeRabbit for this repository when the GitHub app
has access. It enables incremental reviews, including drafts, with extra focus
on offline operation, WAV validation, package safety, and measured Chromium
microphone behavior. Fix suggestions and generated tests remain subject to the
checks above; a clean AI review does not prove microphone behavior.

Knowledge-base learnings, issues, and prior PR context stay local to this
repository. Automatic cross-repository linking is disabled; review guidelines
come from its README, SECURITY, and AGENTS files.

CodeRabbit approval may be issued through a manual override. Require an
independently completed review of the exact PR head, passing required checks,
and resolved human change requests before merging; approval alone is not that
proof.

Automatic review pauses after five reviewed commits to avoid repeated review
loops. Batch related fixes and resume review deliberately. This configuration
does not install the app, grant trial features, enable automatic merging, or
replace existing test and release gates.

To record the waveform demo with FFmpeg, run `npm run demo:record`. The command prints a fresh output directory and leaves the README assets intact. See
[the example source](examples/demo.mjs) and [capture notes](docs/capture.md).

If something fails, open an [issue](https://github.com/firstbitelabsllc/voice-debug-harness/issues)
with the command and its output.
