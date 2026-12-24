# Abdul Sami — Animated Email Signature (Abai Automations)

600 × 220 px animated Gmail signature, designed at 2x (1200 × 440 px source assets) with Pillow + CairoSVG, Inter typography, Font Awesome icons, a 4-strip photo reveal, and a Meta-style verified badge.

## Hosted links (ready to use)

| What | Link |
| --- | --- |
| **Copy page (recommended)** | https://samsystem2.github.io/abai-email-signature/ |
| Standalone signature | https://samsystem2.github.io/abai-email-signature/signature.html |
| GIF asset folder | https://samsystem2.github.io/abai-email-signature/gifs/ |

GitHub Pages hosts the GIFs over public HTTPS, so Gmail can load them from anywhere.

## Gmail me signature kaise lagayein (2 minute)

1. **Copy page** kholo: <https://samsystem2.github.io/abai-email-signature/>
2. Blue **Copy signature** button dabao. Neeche "Copied!" likha aana chahiye.
   - Agar button browser me block ho jaye: **Open standalone signature.html** kholo, `Ctrl+A` phir `Ctrl+C` dabao.
3. Gmail kholo → upar right me gear icon (Settings) → **See all settings** → **General** tab → neeche **Signature** section.
4. **Create new** dabao, signature box me click karo, `Ctrl+V` (Mac par `Cmd+V`) se paste karo, aur neeche **Save changes** dabao.
5. Khud ko ek **test email** bhejo aur check karo:
   - pehle complete signature dikhega aur 2.5 second rukega,
   - phir photo, text, badge, check mark aur icons animate honge,
   - last frame 2.5 second rukega aur animation loop hogi,
   - icons par click karne se website / Instagram / LinkedIn / X khulna chahiye,
   - naam/title/company/email image par click karne se `mailto:abdulsami07610761@gmail.com` khulna chahiye.

> **HubSpot** use karte ho? Wahan email signature settings me rich-text signature editor me seedha paste kar do. Agar wahan alag se image upload/URL maange, to hosted `gifs/` folder ke links use karo.

## Files

| File | Kaam |
| --- | --- |
| `index.html` | Hosted copy page with one-click **Copy signature** button (helper page; not part of the signature markup). |
| `signature.html` | Paste-ready signature: table layout, inline CSS only, no JavaScript/CSS animation, real table-border dividers, hosted HTTPS image URLs. |
| `preview.html` | Local preview with relative `gifs/` paths. |
| `gifs/icon-*.gif` | 4 social icon GIFs, 20 × 34 logical px (40 × 68 px at 2x). |
| `gifs/photo.gif` | 4-strip photo reveal, 150 × 150 logical px (300 × 300 px at 2x). |
| `gifs/text-top.gif` | Logo + company, name + badge/check, title: 240 × 96 logical px (480 × 192 px), y=20..116. |
| `gifs/text-bottom.gif` | Company + email: 240 × 90 logical px (480 × 180 px), y=118..208. |
| `gifs/text-badge.gif` | Combined text + badge GIF (240 × 188 logical px) kept as a single-asset deliverable; it reserves the blank rule band and is not referenced by `signature.html` (which uses the two split GIFs so the horizontal rule can be a real table border). |
| `build/final-frame.png`, `build/final-frame@2x.png` | Rendered final frame at 1x and 2x. |
| `build/animation-contact-sheet.png` | Actual GIF frames assembled at 10 points across the timeline. |
| `build/preview-initial.png` | Browser screenshot of `preview.html`. |
| `build/verification-report.json` | Machine-readable checks for GIFs, HTML, and DOM alignment. |
| `build_signature.py` | Regenerates every GIF, HTML page, final frame, and contact sheet. |
| `verify_signature.py` | Runs frame/delay/size/HTML/browser alignment checks. |

## Animation timing

- 20 fps, 48 frames, delays `[2500 ms, 50 ms × 46, 2500 ms]` = **7300 ms** per loop. Every GIF has the exact same delays and physical frame count.
- Frame 0 = complete signature (poster frame, used in the email preview). Frame 47 = complete signature. All GIFs contain 48 frames even where the image is static, so the loop start stays synchronized.
- Photo strips: strip `i` (0–3) starts at frame `3i`, lasts 12 frames, rises from below inside the 150 × 150 clip box with ease-out cubic.
- Text rows (12 px slide-up + fade, 10 frames): logo/company row frame 6, name 9, title 12, company 15, email 21. Phone row 18 is skipped because no phone number was supplied; email keeps its original row-18 + 3 slot = frame 21.
- Badge: starts frame 14, pops 0 → 100% over 10 frames with `ease_out_back` (slight overshoot, no rotation). Check mark: starts frame 20, draws left-to-right over 10 frames.
- Icons: icon `i` starts at frame `16 + 4i`, lasts 8 frames, rises 14 px and fades in.
- Both divider lines remain visible in every frame.

## Design notes

- **Gmail's 10,000-character limit:** Gmail rejects a signature when its stored HTML crosses 10,000 characters, and it counts tags, inline CSS, links and image URLs (not just visible text). The paste-ready root table is deliberately compact: about **6,200 characters** including every URL, attribute and inline style. That leaves roughly 3,800 characters of headroom for Gmail's own clean-up/normalisation. `verify_signature.py --hosted` reads the actual clipboard HTML from the copy button and checks the limit.
- **Why text is split into two GIFs:** Gmail strips `position`, negative margins, and CSS overlays, so a single text image cannot reliably sit under a real HTML horizontal rule. The text is split at the rule line; the 2 px rule is a genuine `border-top` on a table cell, and both GIF slices play on the same clock so they read as one animation.
- **Horizontal rule:** `border-top:2px solid #000000` on a zero-height cell in the right 240 px table, at y=116..118, x=262..502.
- **Vertical rule:** `border-left:2px solid #000000` on a zero-width cell in the left 234 px table, at x=62..64, y=20..200.
- **Badge:** 8 rounded scallops from the polar curve `r = R(1 + 0.065 cos 8θ)`, `#0095F6`, with a round-capped white check; drawn at 4x the 2x output (192 px) with CairoSVG and downsampled with LANCZOS to 48 px.
- **White backgrounds:** fades and antialiasing composite cleanly on white; every UI GIF uses a fixed deterministic 256-colour palette with exact `#FFFFFF` background.
- `photo.png` is used as the portrait (the requested `photo.jpg` was not present, and `photo.png` was approved). `logo.png` is used for the company mark.
- **X link:** `https://x.com/abaiautomations` was approved as the same-handle profile since no X URL was provided. Confirm/change if the real handle differs.
- **Phone:** omitted as requested; company remains at y=137 and email at y=186.

## Rebuild / re-host (developer notes)

Requirements on Windows: Python 3.13, Pillow, numpy, cairosvg, and a Cairo runtime (`cairo-2.dll`). On this machine the DLLs are in `%TEMP%\gtk3-gvsbuild\bin`; the script also checks `%CAIRO_BIN%`, `vendor\gtk\bin`, and the standard GTK3 install path.

```powershell
& "C:\Users\syste\AppData\Local\Programs\Python\Python313\python.exe" build_signature.py
& "C:\Users\syste\AppData\Local\Programs\Python\Python313\python.exe" verify_signature.py
```

Rebuild takes about a minute. To host somewhere else, set `SIGNATURE_ASSET_BASE` before rebuilding:

```powershell
$env:SIGNATURE_ASSET_BASE = "https://your-domain.example/gifs/"
```

To publish this folder to the live GitHub Pages repo, upload `index.html`, `signature.html`, `preview.html`, `README.md`, `.nojekyll`, and `gifs/` to `Samsystem2/abai-email-signature` (`main` branch). GitHub Pages serves it at <https://samsystem2.github.io/abai-email-signature/>.

Third-party assets: Inter 4.1 (SIL Open Font License, see `assets/fonts/Inter-LICENSE.txt`) and Font Awesome Free 7.3.1 icons (SVG files in `assets/icons/`).
