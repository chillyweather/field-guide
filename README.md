# Field Guide

A Figma plugin that suggests names for UI components in screenshots and flags the ones a designer should review. I built it to explore **when a model has enough evidence to rename a layer**.

For a row of controls labeled *All, Unread, Flagged, Archived*, the model predicted **Tabs with 0.98 confidence**. Asked what the controls did, it answered *selection*. The guide defines tabs as navigation, so the plugin left the layer for the designer to review.

[Watch the billing screen demo](https://blog.dmdz.dev/posts/field-guide/field-guide-billing.mp4) · [See the component sheet take shape](https://blog.dmdz.dev/posts/field-guide/field-guide-models.mp4) · [Read the experiment](https://blog.dmdz.dev/posts/field-guide/)

[![Field Guide reviewing six marked regions on a billing screen in Figma. Click to play the recording.](https://blog.dmdz.dev/posts/field-guide/field-guide-billing-poster.jpg)](https://blog.dmdz.dev/posts/field-guide/field-guide-billing.mp4)

*Four of six regions passed the naming checks. “Back to project” split between Button (0.69) and Link (0.31). A screenshot can’t tell you what a click does.*

## Try it offline

Run these commands from the repository root with Node.js and npm. Both work without installing packages, signing into Figma or using API keys.

```sh
npm run check
node spike/report.js
```

The first command tests the decision rules and builds the plugin. The first test shows why the plugin flags Tabs at 0.98 confidence. The second regenerates the [evaluation report](spike/report.md) in your terminal from saved model responses.

### Try the review panel in Figma

1. After the build, open Figma Desktop and choose **Plugins → Development → Import plugin from manifest**. Select [manifest.json](manifest.json).
2. Place a screenshot on the canvas. Draw eight slices over components with the Slice tool and select the slices.
3. Run **Field Guide**, check **work offline**, then click **Identify selection**.
4. Inspect the first result. **Apply confident names** renames five layers. Two need a check and one is unsure. You can override a suggestion or choose **Build sheet on canvas** to group the results, including pending reviews.

Offline mode replays [eight fixed cases](fixtures/offline.json) in selection order. Seven came from live calls and one is synthetic. The answers stay the same when you change the screenshot.

## How the plugin decides

Figma supplies each crop, its geometry and surrounding context when available. In **Vision + Jev** mode, a vision model describes the region. The plugin [masks component names](src-vocabulary.js) in the description before Jev classifies it. **Jev only** sends the images directly to Jev.

Both paths use the same [16-entry guide](taxonomy/components.json) and [JavaScript decision function](src-weigh.js).

| Verdict | Rule |
| --- | --- |
| Confident | Confidence is at least 0.90 and all checks pass. The layer is eligible for bulk renaming. |
| Check | Confidence is at least 0.50, but the result falls short of 0.90 or fails a check. |
| Unsure | Confidence is below 0.50. The designer supplies the name. |

The plugin asks for review if the predicted behavior conflicts with the component family, a required property scores below 0.50, or two components compete and the runner-up has at least 0.20 probability. The ambiguity check excludes `Other`. For example, a panel may look like a modal in isolation. The guide also asks whether it floats above the page.

## Did adding HTML help?

I tested whether adding page structure (the DOM) to Jev’s image input could settle cases like Button versus Link. I collected 50 candidates across five GitHub pages, labeled 49 and ran each setup twice. Both runs used the same examples.

| Evidence sent to Jev | Correct labels across both runs | Correct among confident answers |
| --- | ---: | ---: |
| Images | **69/98 (70%)** | **90% of 40** |
| DOM and accessibility data | 51/98 (52%) | 56% of 41 |
| Images plus DOM | 63/98 (64%) | 80% of 46 |

Each setup also included geometry. Adding raw DOM data hurt accuracy on this sample. A control styled as a button can use an HTML link for navigation. Both labels describe something true, but the designer is inventorying visual components.

I’d keep images as the baseline and test visual identity and interaction behavior as separate questions. The [experiment design](spike/README.md) and [individual disagreements](spike/report.md#4-changed-answers) show how to reproduce the comparison.

## What still goes wrong

A blank rectangle once came back as **Toggle at 0.97**. Masking the word “toggle” left the vision model’s suggestive description intact. A designer can inspect **What the vision model saw** and correct the result.

This is a proof of concept. Confidence scores are uncalibrated, and I haven’t measured whether reviewing suggestions saves time over naming everything by hand.

<details>
<summary><strong>Run live classification in Figma</strong></summary>

Live calls send screenshot content to external providers and may incur charges. Use a screen you have permission to share.

1. Run `npm run proxy` in the repository root and leave it running. The Figma development plugin sends Jev requests through a [local proxy](proxy.js) at `http://localhost:8787`.
2. In **Keys & endpoints**, choose **Jev only** and enter a TypeSafe API key. For **Vision + Jev**, also enter a vision API key and model name. The manifest allows the OpenAI API for vision.
3. Click **Save keys**, uncheck **work offline**, and click **Identify selection**. Figma stores the keys in plugin client storage.
4. Open **Run record** to copy per-region decisions, timings and estimated costs. The recorded [17-region survey](https://blog.dmdz.dev/posts/field-guide/field-guide-models.mp4) took 29.3 seconds and cost about $0.083 at the configured rates. Eight suggestions passed, five needed review and four were unsure.

For command-line probes, use [.env.local.example](.env.local.example) to create a gitignored `.env.local`. See [probe.js](probe.js), [probe-vision.js](probe-vision.js) and [probe-chain.js](probe-chain.js) for the separate API and end-to-end checks.

</details>

[MIT license](LICENSE)
