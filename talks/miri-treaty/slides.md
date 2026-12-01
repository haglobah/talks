---
theme: ./theme
title: "The MIRI treaty"
info: |
  What MIRI's draft agreement to prevent artificial superintelligence does, and why it does that (Scher, Abecassis, Barnett, Abeyta 2025, arXiv:2511.10783).
date: 2026-12-01
author: Beat Hagenlocher
transition: slide-left
layout: cover
---

# The MIRI treaty

<br>

## An International Agreement to Prevent the Premature Creation of Artificial Superintelligence

<!--
Scher, Abecassis, Barnett, Abeyta (MIRI Technical Governance Team), 2025, arXiv:2511.10783
-->

---
layout: statement
---

###### Slides

<div class="slides-qr">
  <QRCode
    value="https://beathagenlocher.com/talks/miri-treaty/"
    :width="360"
    :height="360"
  />
</div>

<p class="slides-url">beathagenlocher.com/talks/miri-treaty</p>

---

# Start

At the end, you should have an understanding

<v-clicks>

- what the MIRI treaty does,
- and why it does that

</v-clicks>

---

# Proc

<ol class="problem-list">
  <li v-click><strong>What ASI is</strong></li>
  <li v-click><strong>What the threat model looks like</strong></li>
  <li v-click><strong>Think about how we would mitigate this</strong></li>
  <li v-click><strong>Take a look what MIRI does</strong></li>
  <li v-click><strong>Understand why parts are needed</strong></li>
</ol>

---

# 1. ASI

<br>

### := AI that is capable to plan and execute a plan for human extinction

<p v-click class="example lead-example">"any AI with sufficiently superhuman cognitive performance that it could plan and successfully execute the destruction of humanity" (Article II)</p>

---

# 2. What the threat model looks like

<v-clicks>

- Someone races, the AIs escape, hide, and then takeover slowly
- A frontier lab races, and gets taken over, and in turn takes over the US government through persuasion and gradual disempowerment
- Something like _"I did this without your knowledge"_

</v-clicks>

<!--
read that!
-->

---
layout: statement
---

# 3. How would you prevent this?

---

# 4. What MIRI proposes
And why they do

<div class="pipeline">

<v-clicks>

I think they took a look at the pipeline and were like:

</v-clicks>

<v-clicks>

- prevent ASI means prevent training ASI
- prevent training ASI means checking that chips don't train (lots of solutions)
- and keeping this equilibrium stable

</v-clicks>

</div>

---

# Lots of solutions:

<v-clicks>

- International Body, called the Coalition
- that does compute control in CCCs
- via inspections and buying up compute / moving it into CCCs
- prohibiting
  - training
  - capabilities research
  - chip production
  - chip misuse
- verifying the above
- \+ dispute resolution
- \+ enforcement
- \+ modification of the treaty

</v-clicks>

---

<div class="treaty">
<div class="treaty-points">

- International Body, called the Coalition
  <v-clicks>

  - the Parties are the coalition: an Executive Council and a Coalition Technical Body (CTB)
  - Executive Council: initially just the US and China, deciding by consensus
  - each of them has a veto over the CTB
  - CTB divisions: chip tracking, chip use verification, research controls, information consolidation, …

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/03-coalition.png" alt="Article III — The Coalition"></div>
<p class="cutout-label">Article III — The Coalition</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- that does compute control in CCCs
  <v-clicks>

  - CCC = covered chip cluster: more than 16 H100-equivalents (about $500,000 in 2025)
  - every CCC in a facility declared to the CTB, within 12 h of an international airport
  - within 120 days: locate, inventory, consolidate
  - each transfer announced 14 days ahead; broken chips count as working until their destruction is certified

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/05-consolidation.png" alt="Article V — Chip Consolidation"></div>
<p class="cutout-label">Article V — Chip Consolidation</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- via inspections and buying up compute / moving it into CCCs
  <v-clicks>

  - challenge inspections: access within 24 h, at most 20 a year per country, by consensus of the Executive Council
  - each Party's own intelligence (National Technical Means); no hiding from it
  - whistleblowers: NDAs void, asylum for them and their families
  - governments may buy chips outright (storage and compensation programs, Appendix D)

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/10-inspections.png" alt="Article X — Information Consolidation and Challenge Inspections"></div>
<p class="cutout-label">Article X — Information Consolidation and Challenge Inspections</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- prohibiting training
  <v-clicks>

  - banned: training above 10²⁴ FLOP (Strict Threshold)
  - 10²² – 10²⁴ FLOP: reported beforehand with all code and data, approved in writing by US and Chinese inspectors on site
  - only techniques on the CTB's AI Technique Whitelist

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/04-training.png" alt="Article IV — AI Training"></div>
<p class="cutout-label">Article IV — AI Training</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- prohibiting capabilities research
  <v-clicks>

  - restricted: better training methods, distributed training outside the monitoring, chip fabrication, better AI chips
  - application-specific AI (medicine, materials, climate) is permitted and encouraged
  - controlled or prohibited; no funding, teaching or publishing of prohibited research

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/08-research.png" alt="Article VIII — Restricted Research"></div>
<p class="cutout-label">Article VIII — Restricted Research: AI Algorithms and Hardware</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- prohibiting chip production
  <v-clicks>

  - every new AI chip tracked from fabrication (logic, HBM, packaging) until it is in a CCC
  - fabs that cannot be monitored halt production
  - chips between Parties: presumed approved; chipmaking equipment: Executive Council consensus; to non-Parties: presumed denied

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/06-production.png" alt="Article VI — AI Chip Production Monitoring"></div>
<p class="cutout-label">Article VI — AI Chip Production Monitoring</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- prohibiting chip misuse
  <v-clicks>

  - continuous on-site verification: inspectors, tamper-proof cameras, power, heat and network measurements
  - declared workloads, re-run to check them
  - limits on bandwidth, FLOP/s and precision to tell inference from training
  - can't be verified: chips powered off

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/07-chip-use.png" alt="Article VII — Chip Use Verification"></div>
<p class="cutout-label">Article VII — Chip Use Verification</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- verifying the above
  <v-clicks>

  - each Party: a domestic agency that knows its researchers, penalizes restricted research, takes reports of accidental discoveries
  - interviews of researchers by the US and China
  - tracking where former researchers work; embedded auditors in high-risk organizations

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/09-research-verification.png" alt="Article IX — Research Restriction Verification"></div>
<p class="cutout-label">Article IX — Research Restriction Verification</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- \+ dispute resolution
  <v-clicks>

  - a Concerned Party notifies; acknowledgement within 36 hours, clarification within 5 days
  - not resolved: the Executive Council adjudicates, may call a challenge inspection
  - outcomes: more monitoring, giving up hardware, sanctions, Protective Actions

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/11-disputes.png" alt="Article XI — Dispute Resolution"></div>
<p class="cutout-label">Article XI — Dispute Resolution</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- \+ enforcement
  <v-clicks>

  - self-defense (UN Charter, Article 51), may be pre-emptive
  - last resort, after sanctions, asset restrictions, visa bans, the UN Security Council
  - cyber sabotage, seizing chip clusters, military action against AI hardware
  - never for territory, regime change or resources

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/12-protective-actions.png" alt="Article XII — Protective Actions"></div>
<p class="cutout-label">Article XII — Protective Actions</p>
</div>
</div>

---

<div class="treaty">
<div class="treaty-points">

- \+ modification of the treaty
  <v-clicks>

  - the CTB changes definitions and thresholds; the Executive Council can veto
  - amendments: consensus of the Executive Council; the other Parties only recommend
  - review conference every three years
  - the CTB evaluates models trained within the limits, to revise the thresholds (Article XIII)

  </v-clicks>

</div>
<div>
<div class="cutout"><img src="./cuts/14-revision.png" alt="Article XIV — Revision Process"></div>
<p class="cutout-label">Article XIV — Revision Process</p>
</div>
</div>

---

# End

<v-clicks>

- understood (their definition of ASI)
- understood threat model of ppl getting there
- thought about mitigating it themselves
- understood security mindset and how the mitigation model works
- understood points of the treaty

</v-clicks>

---
class: thanks
---

<div class="thanks-grid">
<div>

<h1 class="thanks-name">Beat Hagenlocher</h1>

<ul class="thanks-links">
  <li>
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>
    <a href="https://github.com/haglobah">@haglobah</a>
  </li>
  <li>
    <svg fill="none" viewBox="0 0 64 57" aria-hidden="true"><path fill="currentColor" d="M13.873 3.805C21.21 9.332 29.103 20.537 32 26.55v15.882c0-.338-.13.044-.41.867-1.512 4.456-7.418 21.847-20.923 7.944-7.111-7.32-3.819-14.64 9.125-16.85-7.405 1.264-15.73-.825-18.014-9.015C1.12 23.022 0 8.51 0 6.55 0-3.268 8.579-.182 13.873 3.805ZM50.127 3.805C42.79 9.332 34.897 20.537 32 26.55v15.882c0-.338.13.044.41.867 1.512 4.456 7.418 21.847 20.923 7.944 7.111-7.32 3.819-14.64-9.125-16.85 7.405 1.264 15.73-.825 18.014-9.015C62.88 23.022 64 8.51 64 6.55c0-9.818-8.578-6.732-13.873-2.745Z"/></svg>
    <a href="https://bsky.app/profile/beathagenlocher.com">@beathagenlocher.com</a>
  </li>
  <li>
    <heroicons-link />
    <a href="https://beathagenlocher.com/">beathagenlocher.com</a>
  </li>
</ul>

</div>
<div class="thanks-side">
  <img src="https://avatars.githubusercontent.com/u/83699832?s=400&u=02b324dc21d8da4d6f179daaf7e14f4b4d01cac5&v=4" class="thanks-photo" alt="Beat Hagenlocher"/>
  <div class="thanks-qr">
    <QRCode value="https://beathagenlocher.com/me" :width="140" :height="140" />
  </div>
  <p class="thanks-qr-label">beathagenlocher.com/me</p>
</div>
</div>
