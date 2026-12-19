# Awesome Meta Muse Image 2 API

Meta Muse Image 2 generation and editing on WaveSpeedAI. Choose an endpoint, try a prompt and adapt the example to your own media.

[Playground and pricing](https://wavespeed.ai/models/meta/muse-image-2/text-to-image?utm_source=github&utm_medium=readme&utm_campaign=awesome-muse-image-api) · [API key](https://wavespeed.ai/accesskey) · [Python wrapper](https://github.com/WaveSpeedAI/muse-image-2-api) · [Prompt library](#prompt-library)

## Run it via API

Sign in with the [WaveSpeed CLI](https://github.com/WaveSpeedAI/wavespeed-cli). The last command submits a paid generation.

```bash
npm i -g @wavespeed/cli
wavespeed login
wavespeed run meta/muse-image-2/text-to-image -p 'A square espresso label with a red heron and the words "LOW TIDE" in cream block letters. No other text.'
```

For Python, install the [wrapper](https://github.com/WaveSpeedAI/muse-image-2-api) and set `WAVESPEED_API_KEY`. This example accepts a public image URL in `IMAGE_URL`.

```python
import os
import muse_image_2 as api

image = os.environ["IMAGE_URL"]
outputs = api.edit(
    images=[image],
    prompt='In @Image1 change only the chair upholstery to moss-green velvet. Preserve the wood grain, camera angle and floor reflections.',
)
print(outputs)
```

## REST API

To use HTTP directly, submit once with your API key. Copy the returned `data.id` into `ID`.

```bash
curl -fsS "https://api.wavespeed.ai/api/v3/meta/muse-image-2/text-to-image" \
  -H "Authorization: Bearer $WAVESPEED_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A square espresso label with a red heron and the words \"LOW TIDE\" in cream block letters. No other text."}'
```

Poll the result URL every few seconds. Stop on `completed` and read `data.outputs`, or on `failed` and inspect `data.error`.

```bash
curl -fsS "https://api.wavespeed.ai/api/v3/predictions/$ID/result" \
  -H "Authorization: Bearer $WAVESPEED_API_KEY"
```

## Model Variants

For a composite, pass up to 10 images in order. Use `@Image1` for the product and `@Image2` for the setting. Choose `output_format="png"` for graphics or `"webp"` for the web.

### Meta Muse Image 2

[text-to-image](https://wavespeed.ai/models/meta/muse-image-2/text-to-image?utm_source=github&utm_medium=readme&utm_campaign=awesome-muse-image-api) · [edit](https://wavespeed.ai/models/meta/muse-image-2/edit?utm_source=github&utm_medium=readme&utm_campaign=awesome-muse-image-api)

## Prompt Library

For prompts that mention media, attach the matching files in the playground. Replace any words in braces with your own.

### 1. Label design

> A square espresso label with a red heron and the words "LOW TIDE" in cream block letters. No other text.

### 2. Reference composite

> Place the bottle from @Image1 on the windowsill in @Image2. Match the direction of the window light. Keep the label legible and add a short contact shadow.

### 3. Change a single material

> In @Image1 change only the chair upholstery to moss-green velvet. Preserve the wood grain, camera angle and floor reflections.

### 4. Wide editorial crop

> A tiny yellow ferry crosses a vast dark bay from left to right. Keep the upper left empty for a headline. Horizontal composition, 4:1.

### 5. Poster series

> Use @Image1 as a layout reference. Replace the citrus fruit with {fruit}, match the screen-print texture, and set only the word "{title}" in the bottom band.

### 6. Catalog photo

> Front view of a single {product} on warm white paper. Softbox at camera left, gentle shadow to the right. Leave an even margin around all four edges.

## Related Model Guides

Part of the WaveSpeedAI **Awesome Model** series — one guide per frontier model, all runnable through one API:

- 🎬 [awesome-seedance-api](https://github.com/WaveSpeedAI/awesome-seedance-api) — ByteDance Seedance video
- 🌊 [awesome-wan-api](https://github.com/WaveSpeedAI/awesome-wan-api) — Alibaba Wan video
- ⚡ [awesome-minimax-h3-api](https://github.com/WaveSpeedAI/awesome-minimax-h3-api) — MiniMax Hailuo H3 video
- 🎞️ [awesome-kling-api](https://github.com/WaveSpeedAI/awesome-kling-api) — Kling video
- 🖼️ [awesome-seedream-api](https://github.com/WaveSpeedAI/awesome-seedream-api) — ByteDance Seedream image
- 🎨 [awesome-gpt-image-api](https://github.com/WaveSpeedAI/awesome-gpt-image-api) — OpenAI GPT Image
- 🍌 [awesome-nano-banana-api](https://github.com/WaveSpeedAI/awesome-nano-banana-api) — Google Nano Banana image
- [awesome-happywan-api](https://github.com/WaveSpeedAI/awesome-happywan-api) — Alibaba HappyWan and Prime video
- [awesome-magi-api](https://github.com/WaveSpeedAI/awesome-magi-api) — Sand AI MAGI-2 video

## Contributing

Include the endpoint, prompt and input roles. Credit the original author and only share media you have permission to publish.

## License

[CC0 1.0](LICENSE) covers the text and prompts. Model outputs are subject to the applicable provider terms.
