# Parent Perceptions of Online Gaming — Analysis Brief

**YourDOST primary survey · 100 responses (December 2020)**

## Method

Responses were exported from the [shared Google Sheet](https://docs.google.com/spreadsheets/d/1Td9xiaGSebE3jHzsTIgI7u6F7AsI78h4/edit) and analysed in Python. The [Google Form](https://docs.google.com/forms/d/1zSxFecRbEk-lRVik4WQhqpDJFuKmEylNbB0ce_01W0w/preview) uses **branching**: parents who said their children do **not** play online games (`n = 33`) skipped attitude, fear, family-impact, and parent-role blocks. **Gaming-household findings below use `n = 67`** (Yes/Sometimes). Demographics were optional (33 missing gender/child age).

## Five key insights

### 1. Risk-first mindset

Parents in gaming households agree more with **risk** statements than **upside** statements:

| Statement (Agree + Strongly Agree) | Share |
| --- | ---: |
| Gaming is a **distraction** | **87%** |
| Requires **parental supervision** | **72%** |
| Can have **dangerous consequences** | **67%** |
| Can be **beneficial** | 39% |
| Good way to **socialize** | 28% |
| **Profitable career** | 30% |

Mean scores: risk beliefs **3.68/5** vs benefit beliefs **3.03/5**.

### 2. Fear is widespread (especially addiction & academics)

Among gaming households, **medium or high fear** on:

- Addiction — **94%**
- Academic performance — **91%**
- Age-inappropriate content — **88%**
- Health effects — **84%**
- Violent/aggressive behaviour — **79%**

**23%** agree gaming can be beneficial *and* report medium/high addiction fear — **ambivalence**, not a simple pro/anti split.

### 3. Parent engagement correlates with lower fear

- **32%** have co-played with their kids; **47%** know their favourite games; **53%** say they understand why they play.
- A simple engagement index correlates with **lower fear** (r ≈ **−0.32**).
- Mean fear: **2.14** (co-play) vs **2.42** (no co-play); approximate Welch **p ≈ 0.04**.
- Family conflict/impact scores **do not** differ much by co-play — engagement may ease **anxiety** before it changes **conflict**.

### 4. Rules are seen as necessary but unevenly used

- **65%** say rules are necessary; **20%** report **no rules**.
- Only **25–40%** use specific limits (days, times, duration, game types, spending).
- More engaged parents tend to report **more** rules (r ≈ 0.21).

### 5. Family friction is common; severe impact for a minority

Among gaming households:

- **80–91%** report *some* frustration, arguments, or parent–child strain.
- **~21–22%** report **high** impact on each dimension.

## Play in the home (full sample, n = 100)

| Does your child play online games? | Share |
| --- | ---: |
| Yes | 45% |
| Sometimes | 22% |
| No | 33% |

Free-text game mentions (multiple per response): Candy Crush (13), PUBG (12), Among Us (8), Free Fire (7).

## Limitations

Convenience sample; metro skew; Dec 2020 context; self-report; reduced **n** on branched items; incomplete demographics; ambiguous “Adults (18+)” age bucket (23% of labelled rows).

## Deliverables

| File | Purpose |
| --- | --- |
| `parents_online_gaming_infographic.pdf` / `.png` | One-page social infographic |
| `parents_online_gaming_findings.pdf` | This brief (PDF) |
| `01_survey_analysis.ipynb`, `02_generate_deliverables.ipynb`, `stats.json` | Reproducible analysis |

## Suggested narrative for public comms

Lead with **shared worry** (distraction, addiction), then offer **action** (learn their games, co-play sometimes, agree on time/money rules). YourDOST can position counselling as helping parents hold **both** truths: gaming can help kids unwind and connect, **and** it needs boundaries and conversation.
