# SignCheck — 招牌一眼清

Can they read your sign from across the street?

Upload a storefront photo and SignCheck scores the shop sign on five things — letter size, contrast, information clutter, obstruction and placement, and nighttime visibility — 20 points each. It simulates the view from 5 to 40 meters away, then ends with a concrete, cheapest-first fix list.

Built for Merry Shipmas (Open build + Nebius sponsor track) by a sign maker with 20 years in print advertising. Tested on 9 real storefronts photographed in Pingwu, Sichuan: best 90, worst 62. The pattern is consistent — high scorers keep it to few, big, high-contrast characters; low scorers bury the name under phone numbers, slogans and service lists.

## How the AI scoring works

- With a Nebius Token Factory API key entered on the page, scoring calls the OpenAI-compatible Token Factory endpoint (`https://api.tokenfactory.nebius.com/v1/chat/completions`) with the vision model `openbmb/MiniCPM-V-4_5`. The photo is downscaled in the browser and sent as a base64 image; the model returns strict JSON with the five scores and one Chinese comment naming the biggest problem and the cheapest fix.
- The key is stored only in the visitor's own browser (`localStorage`). It is never committed to this repo and never sent anywhere except Nebius.
- Without a key, the page falls back to a local pixel-statistics estimate (contrast, brightness, edge density as a clutter proxy) and labels the result as a local estimate, so the demo always works.
- The 9 Pingwu sample scores shown on the page are human scores: the author photographed each storefront on 2026-12-13 and scored them by hand on the same five criteria. They are the calibration benchmark for the AI and local-estimate scorers, not AI output. (Nebius Token Factory keys are bring-your-own; the page never ships one.)

## v2 (2026-12-18, responding to peer feedback)

A fellow builder (Septian Panjaya) tested three photos and found real problems; v2 fixes each one:

- **Scores now move with the distance slider.** Base scores are assessed at an 18 m reference; what you see decays with simulated distance — letter size and clutter suffer most, contrast and night visibility less, placement least. (Before: 76 points at 5 m, 18 m and 40 m alike.)
- **No-sign photos no longer score well.** The local estimate runs a text-texture heuristic (letter strokes spread edges across many rows and columns of a grid cell; a horizon line touches only a row or two). A beach sunset with no sign is flagged "No sign detected" and capped low instead of beating real storefronts. It is a heuristic and says so; cropping tighter on the sign is the suggested retry.
- **Obstruction is measured per photo**, not a constant 12/20: busy texture above the sign band, one crowded side, or a dark mass in front of the centre each lower the score and produce a matching fix suggestion.
- **Upload reset fixed**: the file input is cleared so the same photo can be re-chosen without refreshing, the previous score is wiped the moment a new photo is picked, and scoring runs automatically on upload.
- **English UI by default** with a 中文 toggle (the sample shop names stay in Chinese, as painted).

## Run it

Static page, no build step: open `index.html`, or serve the folder with any static host.

（中文说明：上传店面照，五项各 20 分打分，模拟 5–40 米外远看效果，最后给最便宜有效的改造清单。填 Nebius Key 走真 AI 看图打分，不填走本地估算兜底并标明来源。）
