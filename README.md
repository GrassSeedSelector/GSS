# 🌱 Which Grass Should I Plant?

**A Virginia Cooperative Extension grass selection tool for homeowners**

Answer a short set of tappable questions about your site, and get a VCE-adapted grass recommendation, what to look for on the seed bag at the store, and how much to buy. For patching or overseeding an existing lawn, the tool first asks what's already growing and then matches the patch to it.

> Built from VCE turfgrass publications. No brands, no ads — just Extension science in a tap-friendly format.

---

## 🎯 What This Tool Does

A Virginia homeowner walks into a big-box store, stares at a wall of seed bags, and has no idea which one to grab. This tool gets them ready *before* they go.

**In about two minutes, the tool delivers:**

- 🌾 **A grass recommendation** — for a new lawn, matched to region, sunlight, use, and maintenance level using VCE SPES-748 logic. For patching or overseeding, matched to the existing grass (because warm-season species are not designed to blend with each other, and even cool-season patches look best when matched)
- 🪡 **Matching existing turf** — for patch and overseed projects, the tool asks "what's already growing?" first. Known species short-circuit straight to a matching recommendation, with adaptation warnings if the existing species doesn't fit the region. "I'm not sure" falls back to the property-based engine with a strong caveat to confirm species via the Master Gardener Help Desk before buying
- 🛒 **What to look for on the bag** — a brand-free checklist that teaches how to read a real seed analysis tag
- 📐 **How much to buy** — enter the lawn area, get the pounds. For warm-season seed (bermudagrass, centipedegrass), hulled/unhulled and coated/uncoated toggles adjust the calculation per VCE Agronomy Handbook Part III (SPES-299P) and the UMD pure live seed conversion formula
- 📅 **When to plant** — species-specific timing windows
- 🔍 **Renovation diagnosis** (for overseed/patch projects) — interactive troubleshooter: tap the symptom, get the VCE fix
- 🌼 **Lawn alternative path** — for sites where a native groundcover beats turf
- 📚 **Numbered footnotes and a Sources block** — every claim is footnoted to a numbered superscript that links to the Sources section at the bottom of the recommendation. Only sources actually cited in that recommendation appear in its Sources block

---

## 🗺️ How It Works

```
 ┌──────────────────┐
 │   Project type   │──→ New / Overseed / Patch / Alternative
 └────────┬─────────┘
          ▼
 ┌──────────────────┐
 │     Region       │──→ One of 5 Virginia regions
 └────────┬─────────┘
          ▼
        ┌─┴─┐
   New ─┤   ├─ Patch or Overseed
        ▼   ▼
 ┌──────────┐     ┌──────────────────┐
 │ 5 site & │     │ What's already   │
 │ pref Qs  │     │ growing?         │
 └────┬─────┘     └────────┬─────────┘
      │                    ▼
      │              ┌─────┴─────┐
      │       Known  │           │ "I'm not sure"
      │      species ▼           ▼
      │   ┌──────────┐    ┌──────────┐
      │   │  Match   │    │ Run site │
      │   │ existing │    │ engine + │
      │   │ species  │    │  caveat  │
      │   └────┬─────┘    └────┬─────┘
      │        │               │
      └────────┴───────┬───────┘
                      ▼
 ┌──────────────────────────────────────────┐
 │  Shopping card                           │
 │  ├─ Recommended grass + why (or match)   │
 │  ├─ Region/species adaptation warnings   │
 │  ├─ Property profile                     │
 │  ├─ Bag checklist + sample seed tag      │
 │  ├─ Seed calculator (rate × area)        │
 │  ├─ Planting window                      │
 │  ├─ Numbered Sources block               │
 │  └─ Next step → Lawn & Garden Calculator │
 └──────────────────────────────────────────┘
```

---

## 🌿 Grasses Covered

### ❄️ Cool-Season (green year-round)

| Grass | Best for | Shade | Traffic |
| :-- | :-- | :-- | :-- |
| **Turf-type tall fescue** | All-around home lawn (Virginia's default) | Moderate | Good |
| **Tall fescue + KBG mix** | High-traffic showcase lawns in full sun | Moderate | Excellent |
| **Fine fescues** | Deep shade, low-input areas | Best | Poor |
| **Kentucky bluegrass** | Full-sun showcase with high maintenance | Poor | Excellent |
| **Perennial ryegrass** | Quick cover, mix component | Moderate | Good |

### ☀️ Warm-Season (dormant tan in winter)

| Grass | Best for | Region limit | Seeded? |
| :-- | :-- | :-- | :-- |
| **Zoysiagrass** | Dense, drought-tough lawns | Piedmont and Coast | Some types |
| **Bermudagrass** | High-traffic, full-sun lawns | Piedmont and Coast | Common types only (hybrids like Tahoma 31, TifTuf, Latitude 36 are sod or sprigs) |
| **Centipedegrass** | Lowest-input warm-season | Far south only | Yes |
| **St. Augustinegrass** | Shade-tolerant warm-season | SE coast only | No — sod or plugs |

---

## 🪡 Patching and Overseeding — Match What's There

For patch and overseed projects, the tool's first move after region is to ask what grass is already growing. The reason matters more for warm-season lawns than cool-season ones:

**Warm-season lawns are strict.** VCE SPES-748 treats bermudagrass, zoysiagrass, centipedegrass, and St. Augustinegrass as standalone monoculture lawn types, not as mixture components. They have distinct textures, colors, growth rates, and (especially) nitrogen requirements — mixing two warm-season species in one lawn produces a visually two-toned, culturally incompatible result.

**Cool-season lawns are forgiving.** VCE actively endorses cool-season mixtures (tall fescue with Kentucky bluegrass, fine fescue as the shade-area partner with bluegrass elsewhere). The same species in sun versus shade already looks different — sparser, finer-textured, slower-growing in shade — so the natural sun-to-shade variation absorbs species-level mixing well. Most homeowners can't reliably identify their cool-season species in any case, and that's fine; tall fescue is a safe default for most Virginia cool-season lawns.

When the user identifies the species, the tool short-circuits the site-and-preference questions and recommends matching the existing grass:

- If the existing species is seedable, the calculator and bag checklist tell the user what to look for and how much to buy.
- If the existing species is St. Augustinegrass (sod or plugs only), the tool routes to sod-and-plug shopping guidance (VCE 418-040).
- If the existing species is bermudagrass, the tool flags an important caveat: seeded common-type bermudagrass will not match the texture or cold tolerance of hybrid cultivars (Tahoma 31, TifTuf, Latitude 36, Northbridge, Tifway, Iron Cutter). Hybrid bermuda must be matched with sod or sprigs of the same cultivar.
- If the existing species doesn't fit the region (St. Augustinegrass outside the Coastal Plain, any warm-season in the Mountains, centipede outside the southernmost counties), an adaptation warning suggests confirming the species with the Master Gardener Help Desk.

For users who don't know what's growing, the tool falls back to the property-based engine. The caveat banner above the result differentiates the warm-season case (where Help Desk identification before buying is important) from the cool-season case (where the property-based recommendation is generally safe).

---

## 🏷️ Store-Label Literacy

The heart of the tool. Instead of recommending a brand, it teaches the homeowner *how to evaluate any bag on the shelf*:

- 📋 **Read the analysis tag**, not the front of the bag (front = marketing; tag = lab report)
- 🏷️ **Blue certification tag** — certifies varietal authenticity
- ✅ **Named cultivars** — not just the species
- 🔬 **Germination 85%+** with a test date within 12 months
- ⚖️ **Pure Live Seed** — the real comparison metric between two bags; conversion formula from UMD Extension
- 🧪 **Low inert matter**, near-zero weed seed
- ⚠️ **Avoid** Kentucky 31 (pasture grass) and annual ryegrass (dies in a year)
- 🎨 **Coated-seed trap** — coating adds bag weight that isn't seed

A **sample seed tag modeled on VCE Agronomy Handbook Part III** (SPES-299P, page 80) with annotated green and red callouts shows exactly what each line means.

### Warm-season seed (bermudagrass, centipedegrass) — extra label items

Warm-season seed adds two label considerations cool-season seed doesn't have:

- 🌾 **Hulled or unhulled** (bermudagrass only) — bermudagrass seed is sold in three forms (hulled, unhulled, hulled-and-clay-coated). Hulled germinates faster and is the typical spring or summer choice; unhulled is sometimes used for late-fall or winter dormant seeding. The VCE seeding rate for unhulled is roughly five times higher (sources: NC State AG-493 for the three forms; TAMU AgriLife for the planting biology; VCE SPES-299P Table 1 for the rates)
- 🧱 **Coating is much heavier** than on cool-season seed — clay coating is added for easier broadcasting (NC State AG-493) and shows up on the tag as inert matter; for warm-season seed, the inert-matter percentage is the figure to watch

---

## 🔍 Renovation Diagnostic

For overseeding or patching projects, the tool asks *why did it fail?* before recommending a grass — because reseeding won't fix a site problem.

Eight tappable symptoms (shade, traffic, drainage, thatch, soil, drought, pest, weeds) each produce a likely cause and VCE-sourced fix. Pesticide-relevant paths reference the VCE Pest Management Guide (456-018) and include "always follow the product label."

---

## 🌼 Lawn-Alternative Path

When the user picks "Replacing lawn with a groundcover," the tool skips the grass questions and delivers:

- ✅ Five scenarios where a groundcover beats turf
- 🪴 A seven-step VCE/Master Gardener conversion process
- 🌿 A native example (Pennsylvania sedge for dry shade)
- 📚 Approved native-plant resources (VCE publications, Plant Virginia Natives, Virginia Native Plant Society, USDA NRCS, Lady Bird Johnson Wildflower Center)

---

## 🖨️ Print

The "Print my shopping list" button produces a clean one- to two-page printout: the recommendation card, bag checklist, seed quantity, planting window, and the numbered Sources block — ready to take to the store, with full source attribution preserved.

---

## 📋 Beta Feedback

For the initial rollout to the Virginia Master Gardener community, each result page (grass recommendation and lawn-alternative) includes a "Help us improve this tool" prompt with a link to a 2-minute feedback survey hosted by Virginia Tech. Users who click "No thanks" don't see the prompt again for the rest of their browser session (via `sessionStorage`); a new session brings it back. The prompt does not print — the printout stays focused on the shopping list.

Survey URL: `https://virginiatech.questionpro.com/calculatortool`

---

## 🗂️ Virginia Regions

The tool covers five regions, defaulting to Southern Piedmont (Chesterfield, Greater Richmond area):

| Region | Notes |
| :-- | :-- |
| Northern Mountains | Warm-season grasses not adapted; winter-color question auto-skips |
| Southern Mountains | Same as above |
| Northern Piedmont | Warm-season available when dormancy is acceptable |
| **Southern Piedmont** | Default — includes Chesterfield, Richmond metro |
| Coastal Plain | Warmest zone; St. Augustinegrass adapted here |

---

## 📖 Sources

Every fact-bearing claim in the rendered recommendation is footnoted to a numbered superscript and listed in a Sources block at the end. Virginia Cooperative Extension sources are primary; land-grant cooperator sources are used only where VCE does not cover the topic, per the Chesterfield Help Desk Source Guidelines (April 2026).

### Virginia Cooperative Extension (primary)

| Publication | Title | Used for |
| :-- | :-- | :-- |
| SPES-748 | "Selecting Turfgrass for Virginia" | Species properties, recommendation logic |
| SPES-299P / 424-100-C | "Agronomy Handbook Part III: Turfgrass" (Goatley, Hardiman, Chalmers, Whitt) | Per-species seeding rates in pure live seed (Table 1); seed-tag literacy; blue tag certification; Kentucky 31 and annual ryegrass cautions; sample seed tag (page 80) |
| SPES-617 / SPES-727 | "Virginia Turfgrass Variety Recommendations" (updated yearly) | Certified-cultivar backstop |
| 430-520 / SPES-223P | "Fall Lawn Care" | Renovation diagnostic framework |
| 430-522 / SPES-669P | Maintenance Calendar for Warm-Season Turfgrasses | Warm-season timing |
| 430-523 / SPES-670P | Maintenance Calendar for Cool-Season Turfgrasses | Cool-season timing |
| 426-609 | "Selecting Landscape Plants: Groundcovers" | Lawn-alternative path |
| 418-040 | "Sod Source Selection, Installation, Maintenance, and Producers in Virginia" (Goatley) | Sod and plug shopping guidance (St. Augustinegrass) |
| EMG Handbook chapter 11 | Lawn Establishment and Renovation | Diagnostic causes, plug spacing |
| 456-018 / ENTO-634P | Pest Management Guide: Home Grounds and Animals | Pesticide and herbicide product selection (label governs rate and timing) |

### Land-Grant Extension Cooperators

Used only where VCE does not directly cover the topic. Preferred-tier hierarchy: VCE → NC State → Clemson → UMD → Rutgers → Penn State → other universities.

| Source | Used for | Tier |
| :-- | :-- | :-- |
| NC State Extension publication AG-493, "Bermudagrass Production in North Carolina" | Existence of hulled, unhulled, and clay-coated bermudagrass seed forms; the purpose of clay coating (a broadcasting aid) | Preferred — NC State (climate-appropriate for Chesterfield County) |
| University of Maryland Extension publication FS759 | Pure live seed conversion formula: lb. PLS recommended ÷ (% germination × % purity) = lb. of seed to plant | Preferred — UMD |
| Texas A&M AgriLife Extension Aggie Horticulture, "Bermudagrass" | Hulled-vs-unhulled planting biology (hulled for spring and summer; unhulled for late-fall and winter dormant seeding) | "Other universities" — used because no preferred-tier source articulates the timing distinction; biology is climate-independent, and Virginia planting windows come from VCE Agronomy Handbook Part III, Table 2 |

---

## ⚙️ Technical Details

- **Single HTML file** — all CSS, JS, and HTML inline; no build step, no server
- **No external dependencies** except Google Fonts CDN (Fraunces, Newsreader, IBM Plex Mono)
- **No backtick template literals** — string concatenation only (Safari compatibility)
- **No brand names** anywhere in the code or output
- **No commercial seed-seller or trade-publication sources** anywhere in the rendered content, per the Chesterfield Help Desk Source Guidelines (April 2026)
- **Numbered footnote system** — a `SOURCES` master citation object plus `cite()` and `citeMulti()` helpers insert numbered superscript links and record use in a `citedOrder` array; `renderSourcesBlock()` builds a Sources section at the end of each recommendation listing only the sources actually cited
- **Print stylesheet** included; interactive elements stripped in print; the Sources block prints alongside the rest
- **Responsive** — single-column layout on all screen widths

---

## 🤝 Companion Tool

Once the lawn is planted, the **[Lawn & Garden Care Calculator]([LINK_TO_CALCULATOR])** handles the next phase: soil test interpretation, fertilizer planning, and lime application for cool-season lawns, warm-season lawns, vegetable gardens, flower gardens, and shrubs.

---

## 📄 Attributions

During the preparation of this tool the author(s) used Claude (Anthropic) in order to assist with coding, content drafting, and structuring the interactive interface. After using this tool, the author(s) reviewed and edited the content as needed and take(s) full responsibility for the content of the publication.

Virginia Cooperative Extension is a partnership of Virginia Tech, Virginia State University, the U.S. Department of Agriculture (USDA), and local governments, and is an equal opportunity employer. For the full nondiscrimination statement, please visit ext.vt.edu/accessibility.
