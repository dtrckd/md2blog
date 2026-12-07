@ai
@image-generation
@video
@3d
@openrouter
@pi

# Generative media models: best picks, end of 2026

Data from early Dec 2026. Scores are blind-vote Elo: AA = Artificial Analysis, Arena = LMArena. Gaps under ~15 Elo count as ties. Use-case picks partly come from vendor roundups, so treat them as leanings.
OR = available through OpenRouter (checked on my key, Dec 2026).

## Still images: by model

| Model | Good for | Weak at / watch | OR id | Price |
|---|---|---|---|---|
| GPT Image 2.6 Sunburst | top overall quality (AA t2i #1, 1265), ads, product shots | expensive | `openai/gpt-image-2.6-sunburst` | ~$211/1k at max quality |
| GPT Image 2.5 Sunburst | edits (Arena 1519), multi-ref / character consistency, photoreal faces, dense text | expensive | `openai/gpt-image-2.5-sunburst` | |
| GPT Image 2.5 / 2.6 Flare | fast GPT, campaign photos, raster logo marks | | `openai/gpt-image-2.6-flare` | |
| MAI-Image-2.7 | close #2, edits (AA edit #1, 1217), ads | | `microsoft/mai-image-2.7` | cheaper than GPT |
| MAI-Image-2.7-Flash | cheap good quality (1161) | | `microsoft/mai-image-2.7-flash` | $10/1k |
| FLUX 3.1 (Fast / Quality) | fast ideation, best price/quality (1183 / 1185) | | `black-forest-labs/flux-3-1-image` | $15 / $30 per 1k |
| FLUX 3 Klein | budget ads, keeps labels and text intact | | `black-forest-labs/flux-3-image-klein` | ~$0.012/image |
| Nano Banana 2.1 | infographics, wide banners (8:1), edits, multi-ref | | `google/gemini-nano-banana-2.1` | |
| Seedream 5.5 / 5.0 Pro | cheap edits, photorealism (5.0 Pro), multilingual text | | `bytedance-seed/seedream-5-5`, `-5-0-pro` | ~$0.02 |
| MiniMax H3-Image | photoreal people on a budget, open weights | | `minimax/minimax-h3-image` | ~$0.09 |
| Recraft V4.1 Vector / V4 Pro Vector | logos as editable SVG | raster mode weak, redraws supplied products | `recraft/recraft-v4.1-vector`, `recraft/recraft-v4-pro-vector` | ~$0.08 |
| Recraft V4.1 Flash | cheap drafts | | `recraft/recraft-v4.1-flash` | ~1/5 of V4.1 |
| Muse Image | cheapest edits / multi-ref | | `meta/muse-image` | ~$0.01 |
| Qwen-Image 2.1 / 3 | open weights (LMArena open #1), Chinese text | | `qwen/qwen-image-2.1-pro`, `qwen/qwen-image-3` | |
| Grok Imagine Image 2.0 | edits | | `x-ai/grok-imagine-image-2.0` | |
| Ideogram 4.5 | raster logos, lettering with design character, translating text inside designs | not on OR | - | |
| Ideogram Vector | native SVG with outlined text | not on OR | - | |
| Midjourney 8.2 | photorealism, artistic style | not on OR, API status unclear | - | |

## Still images: by use case

| Use case | Best | Alternatives | Budget | Good for / note |
|---|---|---|---|---|
| Overall quality | GPT 2.6 Sunburst | GPT 2.5 Sunburst / Flare, MAI-2.7 | FLUX 3.1 Fast, MAI-2.7-Flash | hero images where cost doesn't matter |
| Image editing | GPT 2.5 Sunburst | MAI-2.7, GPT 2.6, Grok Imagine 2.0, Nano Banana 2.1 | Seedream 5.5, Muse | "change X, keep the rest" instructions |
| Multi-ref / consistent character | GPT 2.5 Sunburst | MAI-2.7, Nano Banana 2.1, Seedream 5.0 Pro | Muse | series, mascots, storyboards (Arena measures preference, not identity drift) |
| Photorealism / people | GPT 2.5 Sunburst | GPT 2.5 Flare, Midjourney 8.2, Seedream 5.0 Pro, MiniMax H3 | MiniMax H3 | portraits, lifestyle, stock-style shots |
| Text / typography / layout | GPT 2.5 Sunburst, GPT Image 2 | Nano Banana 2.1, Seedream 5 Pro, Qwen (Chinese) | FLUX 3 Klein | posters, infographics, UI mockups. Proofread every character |
| Logo, raster | Ideogram 4.5 | GPT 2.5 Flare, Nano Banana Pro | | concept marks to trace or vectorize later |
| Logo, SVG | Recraft V4.1 Vector / V4 Pro Vector | Ideogram Vector | | final editable assets. No tool checks trademarks |
| Advertising / product | GPT 2.5 Sunburst | GPT 2.5 Flare, MAI-2.7, Nano Banana 2.1 | FLUX 3 Klein | packshots, campaigns. Check packaging and labels survive |
| Fast ideation | FLUX 3.1 Fast | Nano Banana 2.1, Seedream 5.5, Muse | Recraft V4.1 Flash | mood boards, many variants |
| Open weights / self-host | Ming-Image-0.2-Design | H3-Image, Qwen-Image-2.1, FLUX 3 Klein, Fibo 2.0 | FLUX.2 dev, Z-Image Turbo | privacy, LoRAs, local GPU. Edit: Qwen-Image-Edit-2511, FLUX.2 dev |

License gotchas: Ideogram 4.0 open is non-commercial. The Hunyuan3D open license excludes the EU, UK and South Korea.

## Video

| Model | Good for | Score | Price |
|---|---|---|---|
| Gemini Omni 1.2 Flash | best text-to-video and image-to-video by preference, cheap | Arena t2v 1541, i2v 1510 | ~$0.70/video |
| Kling 4.0 | strong all-rounder in t2v and i2v | Arena t2v 1505 | |
| Seedance 2.5 | image-to-video (AA i2v #1) | AA i2v 1163, Arena t2v 1487 | ~$2.31/video |
| Wan 3.0 | t2v with audio (AA #1 tie), open lineage | AA 1172, Arena 1476 | ~$2.00/video |
| MiniMax H3 | budget t2v and i2v | Arena t2v 1456, i2v 1495 | ~$0.80-1.30/video |
| Grok Imagine Video 1.5 | t2v | Arena 1487 | |
| MAGI-2 / Boreal-H3 | long i2v billed per minute | AA i2v 1162 | $4.80 / $2.42 per min |
| HeyGen Video 1 | cheap per-minute clips, avatars, lipsync (`media-use`) | | $2.40/min (~$0.02/s) |
| Veo 3.1 / Sora 2 Pro | still usable, no longer top tier | Arena ~1365 | |

None of these are on OpenRouter.

## 3D

| Model | Good for | Note |
|---|---|---|
| Meshy 7.1 / 7.5 | best overall image-to-3D (Elo 1387), game-ready (7.5) | |
| Hi3D v3.0 | about level with Meshy (1372) | |
| Tripo H3.5 Preview | 3D printing, free printability check | export limited on free plan |
| Tripo P2.0 | game-ready low poly with native quads | |
| Hunyuan3D 3.1 Pro | matching a real object, up to 8 views | $0.375/model on fal |
| Rodin, Tripo, Meshy | API / agent pipelines | |
| TRELLIS.2 (MIT), Hunyuan3D 2 / 2.1 | self-hosted open weights | Hunyuan3D 2.x beats TRELLIS.2 on 3D Arena |

Vote scores don't measure topology, UVs or rigging.

## Use from pi (codemode)

Image models are reached only through `models` in codemode, not `/model`. Built-in image backends: OpenRouter and Radius only. Radius is a subset of OpenRouter's list. Direct Google / OpenAI / HF keys can't generate images without a custom provider extension (`docs/custom-provider.md`, `type: "image"`).

```js
const avail = await models.getAvailableOfType("image"); // needs OPENROUTER_API_KEY
const r = await models.generateImages(
  { provider: "openrouter", id: "openai/gpt-image-2.6-sunburst" },
  { input: [{ type: "text", text: "..." }] },   // + {type:"image",data,mimeType} to edit
  { aspectRatio: "16:9", size: "2K" },          // size: 1K | 2K | 4K
);
if (r.stopReason !== "stop") return r.errorMessage;
for (const b of r.output) if (b.type === "image") image(b);
```

Other routes:
- `media-use` skill (HeyGen): images (nano-banana-2.1, gpt-image-2.6, -flare, minimax-h3-image), video (heygen-video-1), lipsync, avatars, music, voice. No 3D or SVG.
- Hugging Face Inference Providers (`HF_TOKEN`): open-weight models only (FLUX.2 dev / klein, Qwen-Image, Z-Image, SD 3.5). Uses the per-task API, not the OpenAI-compatible `/v1`, so no pi image backend.
- 3D: `~/.pi/agent/skills/3d-design/`.

## Sources

- AA image / video leaderboards: https://artificialanalysis.ai/image/leaderboard/text-to-image, https://artificialanalysis.ai/video/leaderboard/text-to-video
- Arena: https://arena.ai/leaderboard/image/image-edit/single-image, https://arena.ai/leaderboard/video/text-to-video
- Ads: https://budgetpixel.com/arena/leaderboard/product, https://genmagic.co/blog/best-ai-ad-generator-tested
- Text: https://masonry.so/blog/best-ai-image-model-for-text-rendering
- Logos: https://kenerateai.com/blogs/recraft-v4-1-vs-ideogram-v4
- Photoreal: https://contralabs.com/research/seedream-5-pro-photorealism
- 3D: https://aiverso.net/compare/best-ai-3d-model-generator
