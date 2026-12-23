# Night Post

![A clockwork owl turns above a snowy town](preview.gif)

[Film with sound](demo.mp4) · [Still](example.png) · [中文](README.zh-CN.md) · [Art direction](prompts.md)

The station clock is lit, snow is drifting past the roofline, and a tiny brass courier is waiting for the last train. Can you tell what it carries before it turns?

### A one-view experiment

1. Press **Face**. Save **518 PNG** for a 518 × 518 front view on white. Sketch what you think is on the back. Do this before looking at the cloud or the rest of the film.
2. Drag **Orbit** to pause and add up to half a turn either way. Look for the overlap of the outer wing, leather pouch and eye rims. Press **Back** to reveal the wax seal. **Cutout** saves the current view with transparency. Face and Back reset the orbit offset.
3. **PLY cloud** samples the visible surfaces of the original solid model from twelve directions. Open the binary little-endian file as a colored point cloud, Y up and face toward +Z. Increase point size to close small gaps. The file stores XYZ and base RGB. There are no faces, Gaussian attributes, backdrop or specular highlights. Surfaces hidden in every horizontal view may have gaps.

For a separate experiment, use only the white portrait with the [Apple research implementation](https://github.com/apple-aiml-research/ml-flito). Inspect the resulting silhouette from the side and compare the reverse with our drawing. Many backs fit the same portrait. Missing a detail hidden in every input pixel is different from breaking a visible wing.

The offline page renders known geometry analytically, casting orthographic rays through ellipsoids and drawing the envelope as a thin solid. It performs no reconstruction. The [checkpoint license](https://huggingface.co/apple/FLiTo/blob/main/LICENSE) and the upstream dependencies have separate conditions, including a noncommercial default background remover. No weights are included.

### Play and compare

On slower hardware the moving preview can switch to a 480 px object layer. Pausing restores full detail. Both Save PNG and Cutout pause the film and save at 960 × 960.

Save the raw [index.html](index.html) and open it in a modern desktop or mobile browser. No server or dependencies. Tap the picture to pause, scrub or focus the slider and step with the arrow keys. Sound is optional. Press Play if you prefer reduced motion. Save PNG captures the displayed frame.

Load the [opening](before.png) and [second view](after.png) into [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=nightpost&utm_campaign=before-after-studio&utm_content=before-after-studio). Choose **Side by side**, adjust the individual images to fit without cropping, then export the comparison as PNG. Only the comparison uses the website. The artwork, motion and music run locally.

Independent, hand-coded study for [FLiTo](https://huggingface.co/apple/FLiTo). All imagery here comes from this program. No model inference, accounts or API keys are needed. [MIT](LICENSE) covers the original files here. External models and services have their own terms.
