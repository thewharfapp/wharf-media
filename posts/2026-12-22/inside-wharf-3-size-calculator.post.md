# Inside The Wharf #3: trading tools you should know, part 1, the position size calculator (Tue 22 Dec 2026, TEST · SHOWCASE + value how-to · pitch)

- File: inside-wharf-3-size-calculator.mp4, 1080×1920, 30 fps, H.264 + AAC
- Length: 19.47 s
- Loudness: −15.1 LUFS integrated, true peak −1.4 dBTP (ffmpeg ebur128 on the final mp4)
- Size: 24 MB
- Cover: inside-wharf-3-size-calculator-cover.png, **videoCoverMilliseconds 1300** (title + 0.50 lots, $10 stop, $500 risk)
- AI labels: on (isAiGenerated / isAigc true), Ezra voice (ElevenLabs eleven_v4, one take, 380 credits)
- Audio: original synth pulse from the kit's audio.py (`--style pulse`, 120 BPM), key-press / stretch / lock SFX, voice ducking. No copyrighted audio.

## Today's one test
Fast, conversational voice delivery (about 3.5 words a second, first word on frame 0) versus yesterday's deadpan. Format is new to us: "Trading tools you should know, part N".

## Script (exact voice text)
Trading tools you should know, part one: the position size calculator. Half a lot of gold, five-dollar stop: you risk two-fifty. Same half lot, ten-dollar stop? Five hundred. So type in your risk and your stop, and it gives you the size. Five-dollar stop, half a lot. Ten-dollar stop, a quarter lot. Wider stop, smaller size, same risk. Follow for part two.

## First frame
Inside The Wharf · #3 / Trading tools you should know, Part 1 / Position size calculator / 0.50 lots, $250 risk, $5 stop

## Caption
Position size calculator: same lot size, double the risk 👀

0.50 lots of gold with a $5 stop risks $250. Move the stop to $10 and the same 0.50 lots risks $500.

The rule: wider stop, smaller size, same risk.

Fixed lots or fixed risk? 👇

## Hashtags
#positionsize #lotsize #propfirm #goldtrading #riskmanagement

## Pinned comment
The calculator in the video is in The Wharf: put in your account, risk and stop, and it works out the lots or contracts. Free for everyone: thewharf.app

## TikTok title
Position size calculator: lot size for gold and prop firm traders (part 1)

## Checks
- K1 PASS, K2 PASS. After round 1 the animated risk figures were fixed so every frame equals lots × $100 × stop; both re-checked the final file.

## Notes
- Maths, read off the real calculator (XAU/USD, 1 lot = 100 oz, $100 per $1 move): $50,000 account, 0.5% risk = $250. $5 stop → 0.50 lots, actual risk $250.00. $10 stop → 0.25 lots, actual risk $250.00. By hand: 0.50 × 100 × $10 = $500.
- App screens: the real in-app calculator (site/position-size-calculator.html inside the app's iframe, mock backend), captured at 4x per typing step. Two cards cut from the same capture, in blank bands; the space between the panels and the 1R/2R/3R target rows are not shown. "Sample data shown" sits under the cards. The text caret is hidden. The capture sequence also contains a momentary "1" while typing "10" (2.50 lots); the video goes from cleared to "10".
- Stop is in "Distance" mode: no entry or stop price, no direction. "Example: gold, 1 lot = 100 oz" is on screen with the worked example. Contract sizes can differ by firm or broker.
- The block diagram is to scale: width = lots, height = stop distance, so its area is the risk.
- Captions show amounts as figures ($5, $250, $500) where the voice says them in words.
- No price, URL, "free" or sign-up text on screen; the only CTA is "Follow for part 2" (18.3 s → end, 1.2 s). No Pro tag needed.
