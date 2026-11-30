# wallet-dont-be-angry — Tue 1 Dec 2026 (TEST, new format, pitch post #1 of the week)

File: `wallet-dont-be-angry.mp4` (1080x1920, 30 fps, H.264 crf 18 yuv420p, AAC 192k, 8.0 s). Cover: `wallet-dont-be-angry-cover.png` (frame 0).
Format: "Teacher, don't be angry… because I'm so cute" (**new**, not in FORMATS.md). Dave + his wallet as a little character.

## Caption (Instagram)
Trying to get back on my wallet's good side 🥺

#tradinghumor #daytrader #propfirm #tradingmemes #fundedtrader

## TikTok title
wallet don't be angry trader meme trading apps subscriptions

## Pinned comment
Tag the trader whose wallet still gives them the silent treatment 👀 (Dave's app is The Wharf. His journal, prop rules and backtests live there now; charts and replay are on Pro.)

## Hook (first words on screen, readable at 0.0 s)
"Wallet, don't be angry."

## On-screen script (seamless 8.0 s loop, 120 BPM, every change on the beat)
| Time | On screen | Audio |
|---|---|---|
| 0.0–3.0 s (pops at 7.75, lands ~7.97, settled at 0.0) | Dave bubble: "Wallet, don't be angry." Wallet arms crossed, angry brows, steam puffs | bubble boop (high) |
| 1.5–5.7 s | Wallet bubble: "…Why?" (little hop); clears on the stare | boop (low) + wallet "hmph" |
| 3.0–7.75 s | Dave bubble: "Because I only pay for one trading app now." Dave raises his phone: "The Wharf" app icon + name on screen (no trades) | boop + phone "pling" |
| 5.5–7.25 s | No new text. Dave's deadpan cute stare (big sparkly eyes, blush, tiny "w" mouth), camera pushes in; from 6.0 the wallet melts (happy eyes, smile, hands on cheeks, hearts) | groove drops to music box only + sparkle "ting"; "aww" slide at 6.0; groove back at 7.0 |
| 7.25–8.0 s | Everything eases back: phone down, wallet grumpy again, punchline fades 7.6–7.75 as line 1 pops at 7.75 → frame 0 (no empty-bubble gap) | tiny "hmph" at 7.5 |

Small "The Wharf" watermark bottom-left (x 82, y 1488, 45% opacity) throughout. No end screen (it would break the loop); the name sits on Dave's phone. No URL, price, "free plan", sign-up text, slogan, tool list or category list on screen. All text inside the safe zone (bubbles x 75–1005, y 250–910).

## Length
8.0 s (4 bars at 120 BPM).

## Audio
Original, made in code (`tools/wallet-dont-be-angry/audio.py`, numpy/scipy, no samples/voice/existing melody): 120 BPM F major I–vi–IV–V music-box arpeggio with downbeat sparkles, soft pluck bass, soft kick, finger snap and shaker, warm pad; mixed circularly so the 8 s file loops with no seam (sample jump at the loop point 0.027 vs a typical step of 0.007, below the max in-file step 0.22). SFX: boop on each bubble, wallet hmph, phone pling, sparkle ting on the stare, aww slide, small hmph on the reset. **Measured integrated loudness: −17.0 LUFS** (ebur128 on the final mp4), LRA 1.2 LU, true peak −4.5 dBFS.

## Palette
Lilac #E7DAFA → blush #F6E1EE background with white polka dots, cream floor #F7E9DA, rose rug #FFD3DF, wallet coral pink #F3A6BC / #E07F9D with cream stitching, mint card #BFEBDD, gold clasp #F6C96B, ink #2A2238. Soft and cute, unlike room-not-balance (dark brown/blue) and xmas-table (deep red 3D).

## Today's test
**Seamless 6–8 s loop.** The last frame flows straight into the first: same poses, same text state. Line 1's pop-in starts at 7.75 s (as the punchline fades) and has settled by 0.0 s, so frames 233–239 → 0 read as one continuous pop with no empty frames; every idle motion (breathing, steam, polka dots) has a period that divides 8 s, and the stare, phone and wallet mood all return to their frame-0 state before the cut. The audio is one 4-bar 120 BPM phrase mixed circularly, so it loops too. Measure: IG avg watch vs 8.0 s (>100% = loops) and IG shares.

## Pitch
Told as the joke's punchline ("Because I only pay for one trading app now."), with The Wharf only on Dave's phone. New line, not in the last 14 days' pitch/caption lines. No prices, no tool list, no category-list reveal, no Black Friday.

## Trend
TikTok "Teacher, don't be angry… because I'm so cute", +415% creators week of 23 Nov ([Virlo](https://virlo.ai/trending-on-tiktok-this-week)); example [1.97M views, 29.8K saves](https://www.tiktok.com/@ouushi_ii/video/7711452867407760671). Structure and timing only; our own words, drawing and audio.

## Editor notes (ED, 1 Dec)
- **Loop seam fixed (re-rendered).** The old cut had ~0.2 s (frames 231–237) with no bubble at all between the punchline fading and line 1 popping, a visible hiccup in the loop, and frame 0 (the cover) caught line 1 mid-overshoot (~110% scale). Now the punchline fades 7.6–7.75 s while line 1 pops from 7.75 s (on the last eighth), lands on the downbeat with the boop, and is settled at frame 0. Frames 237–239 → 0–2 match: same poses, same text state.
- **"…Why?" now clears at the stare (5.5–5.7 s)** instead of staying up to 7.7 s: it overlapped Dave's phone and the wallet's hearts, and the trend's payoff is a clean cute stare. The three lines still read in order (line 1 0–3 s, "Why?" 1.5 s, punchline 3–7.75 s).
- **Pinned comment rewritten.** Dropped "down to one app now" ("one app" was used 18 and 29 Nov) and "link in bio"; it now says what The Wharf actually holds for Dave (journal, prop rules, backtests) and that charts and replay are Pro, so nothing reads as The Wharf fully replacing a product (PITCH.md).
- **Punchline kept.** "Because I only pay for one trading app now." is Dave's joke about his own spending, names no product and doesn't claim The Wharf replaces one; the wording is new (18 Nov was "put it all in one app", 29 Nov "One app."). Caption and TikTok title kept (no 14-day repeats, native, soft).
- Audio unchanged (same SFX cues), re-muxed: **−17.0 LUFS** integrated, LRA 1.2 LU, true peak −4.5 dBFS. Audio wrap: last sample → first sample step 0.03 (in-file median step 0.009, max 0.29), no click. Length 8.0 s, 240 frames. Cover re-exported from the new frame 0.
- Hook "Wallet, don't be angry." on screen from frame 0 at 84 px; all settled text inside x 70–1010, y 220–1500. Open: the punchline bubble's pop overshoot pushes its edge ~20 px past x 70/1010 for ~3 frames at 3.0 s (not clipped by the frame).
