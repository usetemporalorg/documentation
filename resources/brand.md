---
description: "Temporal's official channels and its visual system: the mark, palette, type, surfaces, imagery and motion."
---

# Brand and official channels

## The mark

<figure><img width="200" alt="The Temporal mark, a round form built from overlapping see-through lenses in aqua, teal and soft blue" src="../.gitbook/assets/logo-mark.png"><figcaption>The mark shown on its warm icon plate</figcaption></figure>

Several see-through lenses, coloured aqua, teal and soft blue, overlap to form a single round shape. The colour deepens toward teal wherever two lenses cross, and a thin light edge runs around each lens. It is always rendered in full colour over transparency and stays legible down to 16 px.

Three rules govern its use:

1. Only pale grounds: Porcelain, White or Linen. App icons and favicons put it on a warm plate that grades from almost white to a faint blush, with one soft mulberry shadow under the mark. No other background is permitted.
2. No recolouring, outlines, single-colour versions or effects. That one soft shadow is the sole exception.
3. Keep a margin around it of no less than half its width.

## Palette

Think of the light late in the day, when blue sky gives way to plum and the clouds pick up the sun. Mulberry is the single accent. Backgrounds are warm porcelain and linen; text is a dark night tone with a hint of plum. The mark holds on to its cool glass while the warm colours frame it instead of echoing it. Beyond that, three hues are kept purely for atmosphere, while caution, health and loss each get a semantic colour.

**Grounds**

| Token | Hex | Use |
| --- | --- | --- |
| Porcelain | `#f8f5f2` | Page background (pure white is never used for the page) |
| White | `#ffffff` | Cards and other raised surfaces |
| Linen | `#f2ede8` | Panels with a tint, and blocks nested in cards |
| Linen 2 | `#e9e2db` | A second, deeper tint for two-level nesting |
| Seam | `#e6dfd8` | Borders, rules, dividers |

**Text**

| Token | Hex | Use |
| --- | --- | --- |
| Night | `#1f1824` | Headings and main text |
| Smoke | `#5d5461` | Supporting text |
| Ash | `#998f9a` | Captions, labels, table heads |
| Pewter | `#cbc2c9` | Faintest text: counters, placeholders |

**Accent**

| Token | Value | Use |
| --- | --- | --- |
| Mulberry | `#8b2f6b` | Links, primary buttons, active states, highlighted figures |
| Mulberry, deep | `#6e2254` | Pressed states, accent text like overlines |
| Mulberry at 40% | `rgb(139 47 107 / 0.4)` | Subdued indicators |
| Mulberry at 16% | `rgb(139 47 107 / 0.16)` | Borders on active or hovered cards |
| Mulberry at 10% | `rgb(139 47 107 / 0.1)` | Backgrounds for tags and badges, input focus rings |
| Mulberry at 5% | `rgb(139 47 107 / 0.05)` | The lightest accent surfaces |

**Atmosphere**

| Token | Hex | Use |
| --- | --- | --- |
| Orchid | `#c4569a` | Progress fills, the moving arc in the rings, the midpoint of the dusk gradient |
| Blush | `#f2cddd` | Gentle washes behind the hero and closing sections |
| Apricot | `#fbe3cf` | Washes, the closing panel, the dusk gradient's warm end |

These three never carry text, buttons or data.

**Semantic**

| Token | Hex | Deep (for text) | Signals |
| --- | --- | --- | --- |
| Saffron | `#d8901f` | `#9a5f0c` | Warnings, margin calls |
| Fern | `#34905c` | `#22703f` | Healthy numbers, live status |
| Scarlet | `#d4443f` | `#ac2f2b` | Losses, liquidation, destructive actions |

A Mulberry glow sits under the primary button. Gradients show up in three spots and no others: the washes of Blush and Apricot that drift beneath a fine grain; one highlighted phrase inside a display heading, shading from Mulberry through Orchid to a sunset orange; and the slim accent bar, which uses those same colours.

## Type

| Family | Role |
| --- | --- |
| Instrument Serif (regular weight, default tracking) | Display type: the wordmark plus page and section headings |
| Figtree | Everything else: body text, smaller headings (weight 600), labels, buttons and tables, and all numbers, addresses and hashes, with tabular figures. Big figures are Figtree at 600 |

Overlines are Figtree, 12 px, weight 600, in Mulberry deep, typically set in a small white pill. Figtree also sets table heads and figure labels: 11 px, uppercase, loosely tracked, in Ash. Nothing else is ever set in capitals.

## Surfaces

Every button is a pill, rounded fully at any size. Cards are white with a 24 px radius, a Seam hairline border and a single long, very soft shadow that grows a little on hover. Inside cards, nested blocks are Linen with a 16 px radius; inputs use 12 px and icon tiles 14 px. For the header we use frosted glass, white and translucent under heavy blur, so content shows through as you scroll. Chips placed over the hero photo use a lighter, clearer version of that glass.

## Imagery

The hero image is a sunset photo shot from above a sea of clouds, with lavender sky at the top, a band of apricot light along the horizon, rose-lit cloud below, all under a light veil so white type stays readable. Elsewhere, three ornaments carry the look. Behind sections, washes of Blush and Apricot float under a fine grain. Instrument-like sections get a faint dot grid that fades before it reaches the edges. Thin concentric Mulberry rings, a nod to the round mark, carry a single Orchid arc, tipped by a small bead, that slowly rotates. Beyond those, the look relies only on the mark and on product screens. Photos never show people, and there is no clip art or illustration.

## Movement

Washes move slowly. A few elements bob up and down by a few pixels. Content eases upward into view, and progress bars fill left to right. One rotation of the ring arc takes a minute. There is no bouncing and no flashing.

## Spelling the name

Temporal is written as one word with only the T capitalised. Running text never puts it in capitals, and the wordmark follows the same form in Instrument Serif.

## Official channels
| Channel | Address |
| --- | --- |
| Website | [usetemporal.org](https://usetemporal.org) |
| Documentation | [docs.usetemporal.org](https://docs.usetemporal.org) |
| X | [@usetemporalorg](https://x.com/usetemporalorg) |
| GitHub | [github.com/usetemporalorg](https://github.com/usetemporalorg) |
| General enquiries | hello@usetemporal.org |
| Security reports | security@usetemporal.org |

Treat any domain, handle or address missing from this list as someone other than Temporal, whatever it claims. Contract addresses are published in two places only: the website and these docs.
