---
layout: default
title: "Coverage and the Heart: Data Story"
permalink: /story/
---

[Back to home](/) · [Resume](/resume/)

# Coverage and the Heart: Who Medicaid Expansion Reaches, and What It Cannot Fix

### Executive summary

**Problem.** Twelve U.S. states had not expanded Medicaid in 2023, leaving many low-income adults without affordable coverage in the regions where heart disease is most common. **Method.** I analyzed the CDC's 2023 Behavioral Risk Factor Surveillance System (425,106 adults in 48 states and DC) with survey-weighted, age-adjusted estimates, design-based hypothesis tests, machine learning (logistic regression, random forest, XGBoost) and spatial statistics. **Key insight.** Adults in non-expansion states are nearly twice as likely to be uninsured (12.4% vs 6.9%), and the gap is five times wider for adults earning under $25,000 (10.5 vs 2.1 percentage points). Yet heart disease does not follow expansion: its apparent gap (9.6% vs 8.4%) disappears once Southern region is accounted for, and it clusters across the South and Appalachia in expansion and non-expansion states alike. Coverage opens the door to care; heart health needs regional prevention as well.

### How to use this page

* **Chart 1 (who is most affected):** use the **menu above the chart** to switch between *Uninsured* and *Skipped care due to cost*. **Hover over any dot** to see the exact percentage and the gap. Orange always marks non-expansion states; gray marks expansion states.
* **Map (where heart disease sits):** **click any state** for a pop-up with its heart disease rate, Medicaid status, uninsured rate and cluster. Darker gray means more heart disease; an orange outline marks a non-expansion state. Use **+ / -** or scroll to zoom.
* **Full story:** the complete interactive storyboard, with the problem, both insights and the conclusion, is embedded at the bottom of the page.

---

## 1. The coverage gap is widest for the lowest-income adults

<iframe class="embed-frame" src="https://flo.uri.sh/visualisation/31125651/embed" title="Interactive dot plot of the coverage gap by income and race/ethnicity" height="620" scrolling="no" sandbox="allow-same-origin allow-forms allow-scripts allow-downloads allow-popups allow-popups-to-escape-sandbox allow-top-navigation-by-user-activation"></iframe>
<p class="embed-note">Source: CDC BRFSS 2023, survey-weighted and age-adjusted. Built in Flourish.</p>

## 2. Heart disease follows geography, not expansion

<iframe class="embed-frame" src="https://howarduspatial.maps.arcgis.com/apps/Embed/index.html?webmap=d26cfe787d5047c99cb2d9d953ad1350&extent=-125.5,23.5,-66.5,50.0&zoom=true&previewImage=false&scale=true&legendlayers=true&disable_scroll=true&theme=light" title="Interactive map of heart attack, coronary heart disease or stroke prevalence by state" height="520"></iframe>
<p class="embed-note">Age-adjusted prevalence of heart attack, coronary heart disease or stroke by state. Kentucky and Pennsylvania are not in the 2023 release. Built in ArcGIS Online.</p>

## 3. The full interactive story

<iframe class="embed-frame" src="https://storymaps.arcgis.com/stories/60053931b70148a09361ecf24752c8f4" title="Coverage and the Heart: full ArcGIS StoryMap" height="760" allowfullscreen allow="geolocation"></iframe>
<p class="embed-note">Prefer a full screen? <a href="https://arcg.is/1Sz18O4">Open the story in a new tab</a>.</p>

---

**Code and analysis:** [github.com/nanayawosafo/medicaid-cvd-brfss2023](https://github.com/nanayawosafo/medicaid-cvd-brfss2023) · **Ethics essay:** [Coverage Is Not a Cure](https://github.com/nanayawosafo/medicaid-cvd-brfss2023/blob/main/social_justice.md)
