# fluxer.money design direction

Direction chosen by the owner: **Night vault**. Related to fluxer.app, clearly not part of it.

Dial: ENERGY 2 / RHYTHM 3 / MOTION 1

## Identity
- An unofficial central bank for Fluxer community economies, presented as a charter.
- Shares Fluxer's dark base and its body typeface; everything else (accent, display type, corners, motif) is its own so the site never reads as official.

## Palette (all text pairs pass WCAG AA)
| Token | Value | Reason |
|---|---|---|
| `--vault` | `#0A0910` | Background. A touch warmer than fluxer.app's `#080811`, same family. |
| `--panel` | `#13121C` | The one raised surface (policy sheet, "why no blockchain" band). No shadows. |
| `--paper` | `#ECE6D8` | Body text. Banknote-paper off-white instead of Fluxer's pure white. 15.9:1. |
| `--muted` | `#A39C8E` | Secondary text. 7.3:1 on vault, 6.8:1 on panel. |
| `--ink` | `#8F8BF5` | Links and diagram lines. Fluxer's indigo family, lightened for contrast. 6.8:1. |
| `--brass` | `#C9A45C` | The single accent: mark, article numerals, primary button, policy status label. Nowhere else. |
| `--cookie` | `#E8604C` | Hover and focus on Cookie's signature, in its red for dark backgrounds. Nowhere else. |

## Typography
- Display: **Gloock**. High-contrast, engraved letterforms that recall banknote lettering, and clearly distinct from Fluxer's sans.
- Body: **Radio Canada Big**. Fluxer's own typeface, the shared DNA.
- Figures: lining, tabular where numbers are compared.

## Shape and motif
- Radius 4px on controls, 0 on ledger and policy blocks (ledgers are ruled, not rounded). Fluxer uses 12 to 16px.
- Motif: ledger rules plus brass Roman numerals numbering the charter articles. The mark is a coin face with a reeded edge and a barred F (draft, pending owner approval).

## Theme
Dark only. The owner chose the night vault direction as the brand, and it ties to fluxer.app's dark base.

## Motion
Hover and focus states only. Smooth anchor scrolling only when the user hasn't asked for reduced motion.

## Signature
The footer is signed "made by Cookie", the mark shared by every project Cookie makes for Fluxer. It tells visitors who is behind the site without competing with the fluxer.money mark.

The [signature repository](https://github.com/FluxerDevs/signature) (private) is the source of truth for the wording, icon, link, red and placement. Check it before touching the signature, and change it there first, never only here.

What is specific to this site:
- It lives in `src/components/Footer.astro`, so every page that uses the base layout has it. The README ends with it too. Don't add it anywhere else.
- Nothing sits below it: on wide screens it shares a row with the rest of the footer, and on narrow ones it is the last item on the page.
- The bubble takes its colors from the tokens above: `--paper` on `--panel` with a `--rule` border.
- Its pill shape and soft shadow are the only exceptions to the 4px radius and to "no shadows", because they belong to the signature.
- The shared unofficial line comes first in the footer. The sentence about Fluxer Platform AB stays after it, because a proposal for a bank needs the explicit disclaimer.
- `public/cookie.png` is a copy of the icon. Replace it only with a newer copy from the signature repository.
