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
  <!-- - <span class="surprise">no vote of all members: two states run it</span> -->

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
  <!-- - <span class="surprise">only chips we know of can be checked</span> -->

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
  <!-- - <span class="surprise">the CTB gives the US and China everything, unfiltered</span> -->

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
  <!-- - <span class="surprise">10²⁴ is below models out today (DeepSeek-R1: ~4 × 10²⁴)</span> -->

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
  <!-- - <span class="surprise">bans ideas, not just hardware: else algorithms make the thresholds worthless</span> -->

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
  <!-- - <span class="surprise">feasible because the supply chain is so narrow</span> -->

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
  <!-- - <span class="surprise">remote deactivation: the Executive Council can switch chips off</span> -->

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
  <!-- - <span class="surprise">only ~5,000 researchers at top AI companies: few enough to know</span> -->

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
  <!-- - <span class="surprise">misusing Protective Actions is a dispute too</span> -->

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
  <!-- - <span class="surprise">applies to non-Parties too, and to those who withdrew</span> -->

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

- understood ASI
- understood threat model of ppl getting there
- thought about mitigating it themselves
- understood security mindset and how the mitigation model works
- understood points of the treaty

</v-clicks>
