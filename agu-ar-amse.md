---
theme: cu-boulder
title: "Atmospheric river structure in a climate emulator trained with MSE and AMSE losses"
coverAuthor: "W. Chapman (CU Boulder and NSF NCAR) · S. C. Heslin (CU Boulder)"
coverDate: "AGU Annual Meeting · December 2026"
mdc: true
routerMode: hash
class: cm-cover
themeConfig:
  showLogo: true
  department: "Department of Atmospheric & Oceanic Sciences"
  footerNav:
    sections:
      - { label: Emulator and ARs, start: 2, end: 4 }
      - { label: The loss, start: 5, end: 6 }
      - { label: AR structure, start: 7, end: 9 }
      - { label: Rain, start: 10, end: 10 }
      - { label: Summary, start: 11, end: 11 }
    hideOnCover: true
---

# Atmospheric river structure in a climate emulator

## trained with MSE and adjusted-MSE losses

<img src="/agu-ar/ivt_free_run.gif" class="cm-cover-globe" alt="Vapor transport and detected atmospheric rivers in a CAMulator free run" />

<!--
CAMulator emulates the CAM6 atmosphere and runs stably for decades at a few hundred times the speed of its parent. That speed puts large samples of rare atmospheric rivers within reach, provided the emulated rivers have the structure of the real ones. We tested this with 35-year free runs, the same detection algorithm in each, and composites in a frame that follows the river. Two versions of the emulator are compared with CAM6, one trained with mean squared error and one with the adjusted loss of Subich and colleagues.
-->

---

# CAMulator, an emulator of the CAM6 atmosphere

<div class="cm-cols agu-intro">
<div>

<img src="/agu-ar/ivt_free_run.gif" class="agu-globe" alt="IVT and detected ARs over 20 days of a CAMulator free run" />

<div class="cm-src">IVT (shading, 0 to 900 kg m⁻¹ s⁻¹) and detected ARs (red) over 20 days of a free run.</div>

</div>
<div class="cm-right">

- Steps the CAM6 atmosphere forward **6 hours** at 1° on 32 levels.
- Learned from a CESM2 simulation, 1980–2012.
- Sea surface temperature and external forcing are prescribed.
- Free runs stay stable for decades at about **350×** the speed of CAM6.

<div class="agu-q">Do emulated ARs have the <b>fronts</b> and the <b>heavy rain</b> of the model they emulate?</div>

<div class="cm-src">Chapman et al. (2025); CREDIT platform, Schreck et al. (2025).</div>

</div>
</div>

<!--
CAMulator is a neural network that replaces the atmosphere of CESM. It takes the state of CAM6 at one time, the winds, temperature, moisture and surface pressure on 32 levels, and returns the state six hours later together with rain and the surface fluxes. Fed its own output, it runs for decades without drift, with the ocean surface and the external forcing prescribed as they are for CAM6. The globe is 20 days of such a run. Nothing here was nudged toward a reference; the rivers outlined in red are weather that the network made.
-->

---

# AR frequency and mean IVT match CAM6

<img src="/agu-ar/ar_climatology.png" class="agu-fig" style="max-height: 340px" alt="AR frequency and mean AR IVT in CAM6 and CAMulator (MSE), with differences" />

Global AR counts agree within **2%**. A scorecard built on these maps would pass the emulator.

<div class="cm-src">Fraction of 6-hourly steps inside a detected AR (top) and mean IVT inside ARs (bottom) in 35-year free runs. "CESM2 branch" is the CAM6 run; CAMulator with MSE loss.</div>

<!--
Start with the bulk statistics for the emulator trained with mean squared error. The top row is the fraction of six-hourly steps at which a grid point sits inside a detected river, and the bottom row is the mean vapor transport inside rivers. CESM2 branch here is the CAM6 run the emulator learned from. The storm-track maxima sit in the right places at the right amplitude, the difference maps are a percentage point or two, and the global count of rivers agrees within 2 percent. A scorecard built on these maps would pass the emulator.
-->

---

# AR detection and the AR-relative frame

<img src="/agu-ar/ar_frame.gif" class="agu-fig" style="max-height: 300px" alt="One AR remapped onto the along-axis and cross-axis frame, and the running composite" />

Each detected AR is remapped from **tail to head** and from **cold edge to warm edge**, so composites from independent free runs can be differenced.

<div class="cm-src">Detection with IPART, Xu et al. (2020); straightened frame after Xu et al. (2022).</div>

<!--
Two free runs share a calendar and no weather, so a map of one minus the other for a single storm has no meaning. We detect rivers as anomalies of vapor transport above a slowly varying background, find the axis of each one, and remap it onto a grid that runs from tail to head along the axis and from the cold edge to the warm edge across it. Every river then has the same shape, and composites from CAM6 and from each emulator can be differenced. All structural results that follow are in this frame, for North Pacific rivers.
-->

---
clicks: 1
---

# <span class="cm-tswap"><b v-click.hide="1">MSE and AMSE in spectral form</b><b v-click="1">Why MSE rewards a smooth prediction</b></span>

<div class="agu-stack">
<div v-click.hide="1">

<img src="/agu-ar/loss_equations.png" class="agu-fig" style="max-height: 250px; margin-top: 0.8rem" alt="MSE and AMSE written as sums over wavenumber of an amplitude term and a coherence term" />

Here *x* is the prediction, *y* the target, PSD the power spectral density at wavenumber *k* and Coh their coherence. Where coherence is low, **MSE rewards a prediction with less variance than the target**, and AMSE removes that reward.

</div>
<div v-click="1">

<LossExplainer />

</div>
</div>

<div class="cm-src">Subich et al. (2025). Interactive panel: one wavenumber, a = predicted ÷ true amplitude, ρ = coherence; MSE = (a − 1)² + 2a(1 − ρ), AMSE = (a − 1)² + 2 max(a², 1)(1 − ρ).</div>

<!--
Mean squared error can be written as a sum over wavenumbers of two terms. The first compares the amplitude of the prediction with that of the target. The second is the product of the two amplitudes multiplied by one minus their coherence, the spectral counterpart of correlation. At scales the network is unable to predict, the coherence is low, and the cheapest way to shrink the second term is to predict less variance. That is the smoothing. Subich and colleagues replace the product by the larger of the two spectral densities, so a prediction with less variance than the target gains nothing. Sean Heslin applies the same loss to GraphCast.

[click] For one wavenumber: drag predictability down and the MSE minimum slides to lower amplitude, keeping only the square of the coherence in energy. The AMSE minimum stays at the true amplitude: the feature may be misplaced, but it is there.
-->
---

# Small-scale kinetic energy at 850 hPa

<div class="cm-cols agu-ke">
<div>

<img src="/agu-ar/ke_spectrum_850.png" class="agu-fig" style="max-height: 360px" alt="Kinetic energy ratio emulator over CAM6 at 850 hPa against zonal wavenumber, MSE and AMSE" />

</div>
<div class="cm-right">

Above zonal wavenumber 10, emulator energy relative to CAM6:

<div class="agu-pair">
<div class="mse"><b>−16%</b><span>MSE</span></div>
<div class="amse"><b>−7%</b><span>AMSE</span></div>
</div>

At 300 hPa the deficit falls from **29% to 13%**.

The two emulators also differ in training history, so this is a first comparison.

</div>
</div>

<div class="cm-src">AMSE from Subich et al. (2025); kinetic energy at 30–60°N, 850 hPa, all months, 1980–2014, relative to CAM6.</div>

<!--
Here is what the change of loss does to the emulator. This is kinetic energy at 850 hectopascals, the level of the low-level jet and the fronts, divided by CAM6, so 1 is perfect. Under mean squared error the emulator loses energy from wavenumber 5 onward, and above wavenumber 10 it is 16 percent low. With the adjusted loss the deficit falls to 7 percent. Higher up, at 300 hectopascals, the deficit falls from 29 to 13 percent. The two emulators also differ in training history, so this is a first comparison.
-->

---

# Maximum IVT of North Pacific ARs

<div class="cm-cols agu-ke">
<div>

<img src="/agu-ar/max_ivt_cdf.png" class="agu-fig" style="max-height: 340px" alt="Cumulative distribution of lifetime-maximum IVT for CAM6, MSE and AMSE ARs" />

<div class="cm-src">Lifetime-maximum IVT of each tracked AR; shading is a 95% bootstrap over years.</div>

</div>
<div class="cm-right">

Median AR maximum IVT, relative to CAM6:

<div class="agu-pair">
<div class="mse"><b>−6%</b><span>MSE</span></div>
<div class="amse"><b>+2%</b><span>AMSE</span></div>
</div>

ARs above 1000 kg m⁻¹ s⁻¹: **64%** of CAM6 tracks, **58%** of MSE tracks.

Mean IVT over the footprint is within 1% under MSE: the bias is in the **peaks**.

</div>
</div>

<div class="cm-src">3882 CAM6, 3462 MSE and 3791 AMSE tracks in 30–45°N, 164°E–140°W, 1980–2014.</div>

<!--
The first place to look is the strength of the rivers themselves. For every tracked river we take the largest vapor transport it reaches in its life and plot the cumulative distribution, the same diagnostic Sean Heslin uses for GraphCast forecasts. A curve to the left means weaker rivers. Under mean squared error the whole distribution sits left of CAM6, with the median 6 percent low, although the mean transport over the footprint is within 1 percent. Under the adjusted loss the curve returns to CAM6 and passes slightly beyond it, 2 percent high at the median.
-->

---

# The front across the AR through its life cycle

<img src="/agu-ar/front_lifecycle.gif" class="agu-fig" style="max-height: 300px" alt="Composite cross-section of front strength from 48 h before to 48 h after peak IVT in CAM6, MSE and AMSE, with front strength at 500 and 850 hPa" />

At peak IVT the 500-hPa front is **6–24% weak under MSE** and **0–12% weak under AMSE**, depending on the measure.

<div class="cm-src">Composite potential temperature gradient across ARs lasting at least 120 h; 789 CAM6, 877 MSE and 815 AMSE tracks, 1980–2014; curves use the 90th percentile across the section.</div>

<!--
Now the front that the river rides on. Each panel is a section across the river, cold air on the left, composited over about 800 long-lived rivers and stepped through four days centred on the time of peak transport. The curves on the right follow the strength of the front at two levels. In CAM6 the front sharpens as the river intensifies and relaxes afterwards. Under mean squared error the front starts weak and stays weak. Under the adjusted loss it tracks CAM6 at 850 hPa throughout and reaches CAM6 at 500 hPa by the peak. The size of the deficit depends on how the section is reduced to one number, so the slide gives the range.
-->

---

# Frontogenesis along North Pacific ARs

<img src="/agu-ar/fgen_profiles.png" class="agu-fig" style="max-height: 300px" alt="Frontogenesis profiles in the tail and middle and at the head of ARs, and exceedance of the strongest frontogenesis" />

Tail and middle: MSE is **14–26% weak** at 850 hPa; AMSE lies on CAM6. Head: both stay weak.
ARs with intense frontogenesis (> 1 K per 100 km per 3 h): CAM6 **8.7%**, MSE **4.1%**, AMSE **8.0%**.

<div class="cm-src">Life-cycle means for ARs lasting at least 120 h, 95% bootstrap over tracks. Horizontal kinematic frontogenesis; 789 CAM6, 877 MSE and 815 AMSE tracks, 1980–2014.</div>

<!--
Frontogenesis is the rate at which the flow sharpens the temperature gradient along the river, and it organizes the ascent that makes the rain. We compute the horizontal kinematic part, which is all that the emulator output allows, so only the comparison among the three curves carries meaning. In the tail and middle of the river the emulator trained with mean squared error is weak through the lower troposphere, by 14 to 26 percent at 850 hPa depending on how each cross section is reduced. With the adjusted loss the profile lies on CAM6. At the head of the river both emulators stay weak. The right panel is the tail of that distribution: rivers with intense fronts are 8.7 percent of CAM6 tracks, 4.1 percent under mean squared error and 8.0 percent under the adjusted loss.
-->

---
clicks: 1
---

# Maximum 6-hour rainfall per AR, by season

<div class="cm-cols agu-rain">
<div class="agu-swap">
<img v-click.hide="1" src="/agu-ar/rain_tail_cool.png" alt="Exceedance of per-AR maximum 6-hour rain, cool season" />
<img v-click="1" src="/agu-ar/rain_tail.png" alt="Exceedance of per-AR maximum 6-hour rain, cool and warm seasons" />
</div>
<div class="cm-right">

<div class="agu-stack">
<div v-click.hide="1">

**Cool season (Nov–Mar).** Mean of the per-AR maximum:

<div class="agu-pair">
<div class="mse"><b>−14%</b><span>MSE</span></div>
<div class="amse"><b>−10%</b><span>AMSE</span></div>
</div>

</div>
<div v-click="1">

**Warm season (Jun–Oct).** AMSE is statistically indistinguishable from CAM6.

Rain averaged over the AR footprint is within **3%** of CAM6 in both emulators: the change is in the tail.

</div>
</div>

</div>
</div>

<div class="cm-src">Each tracked AR counts once, by its wettest ocean grid point poleward of 30°N, with a 95% bootstrap over years. North Pacific ARs in 35-year free runs, 1980–2014.</div>

<!--
Rain is where the loss of small scales reaches the hazard. Each curve is the fraction of rivers whose wettest point exceeds the value on the horizontal axis, with every tracked river counted once. In the cool season, under mean squared error, the emulator has too few heavy-rain rivers; the mean of the per-river maximum is 14 percent low, and under the adjusted loss 10 percent low. [click] In the warm season the adjusted-loss curve lies inside the sampling band of CAM6. Rain averaged over the whole footprint is within 3 percent of CAM6 in both emulators, so the change is in the tail of the distribution and the mean was already right.
-->

---

# AMSE restores most of the AR structure

<div class="cm-three agu-take">
<div>
<b>Small scales</b>
<div class="big"><span class="m">−16%</span> → <span class="a">−7%</span></div>
<span>kinetic energy above wavenumber 10, 850 hPa</span>
<em>300 hPa: −29% → −13%</em>
</div>
<div>
<b>Fronts</b>
<div class="big"><span class="m">4.1%</span> → <span class="a">8.0%</span></div>
<span>ARs with intense frontogenesis; CAM6 8.7%</span>
<em>tail and middle within 9% of CAM6</em>
</div>
<div>
<b>Heavy rain</b>
<div class="big"><span class="m">−14%</span> → <span class="a">−10%</span></div>
<span>cool-season per-AR maximum rain</span>
<em>warm season indistinguishable from CAM6</em>
</div>
</div>

<div class="agu-left">

**What remains:** frontogenesis at the AR head stays 18% weak. **Next:** a matched pair of emulators that differ in the loss alone.

</div>

<div class="cm-src">MSE (orange) → AMSE (blue), percent difference from CAM6 unless stated. 35-year free runs, 1980–2014, North Pacific ARs.</div>

<!--
To sum up. Trained with mean squared error, the emulator gets the climatology of rivers right but damps the small scales, and with them the fronts and the heaviest rain. Changing the training objective to the adjusted loss halves the kinetic energy deficit, doubles the share of rivers with intense fronts back to nearly the CAM6 value, and closes the warm-season rain tail and part of the cool-season one. What remains is the head of the river, still 18 percent weak in frontogenesis. A matched pair of emulators that differ in the loss alone will tell us how much of this recovery the loss itself owns.
-->

---

# Thank you

<div class="cm-end">

A change of training objective restores much of the frontal dynamics and the heavy-rain tail of emulated ARs; AR-relative diagnostics locate what remains.

- Model weights: [huggingface.co/willychap/camulator](https://huggingface.co/willychap/camulator)
- Slides: [willychap.github.io/slidev_talks](https://willychap.github.io/slidev_talks/)
- Contact: wchapman@colorado.edu

</div>

---

# Backup: kinetic energy at 300 and 850 hPa

<img src="/agu-ar/ke_spectrum_both.png" class="agu-fig" style="max-height: 330px" alt="Kinetic energy ratio at 300 and 850 hPa" />

<div class="cm-src">Kinetic energy at 30–60°N, all months, 1980–2014, emulator ÷ CAM6. Above wavenumber 10: 300 hPa −29% (MSE), −13% (AMSE); 850 hPa −16%, −7%.</div>

---

# Backup: deficits as bars

<img src="/agu-ar/deficits.png" class="agu-fig" style="max-height: 380px" alt="Bar chart of percent differences from CAM6 under MSE and AMSE" />

---

# Backup: MSE halves the ARs with intense fronts; AMSE restores them

<FrontWaffle />

<div class="agu-foot">Each dot is one tracked AR. Filled: strongest 850-hPa frontogenesis in the tail and middle above <b>1 K per 100 km per 3 h</b>.</div>

<div class="cm-src">North Pacific ARs lasting at least 120 h, 1980–2014. Counts are the stated percentages of each run's tracks, rounded.</div>

<!--
The right-hand panel of the last slide, read at one threshold. Every dot is a tracked river; the filled ones have frontogenesis above 1 kelvin per 100 kilometres per 3 hours somewhere in the tail or middle. In CAM6 that is 8.7 percent of rivers, about one in eleven. Under mean squared error it is 4.1 percent, half as many. Under the adjusted loss it is 8.0 percent, almost back to CAM6. These are the rivers that matter for hazard, and they are the ones a smoothing loss removes.
-->

---


# Backup: low-level vorticity and rain in three free runs

<img src="/agu-ar/vort_rain_3runs.gif" class="agu-fig" style="max-height: 330px" alt="850-hPa vorticity and 6-hour rain over the North Pacific in CAM6, MSE and AMSE free runs" />

Twenty January days over the North Pacific. The runs share forcing and a calendar, and each makes its own weather.

<div class="cm-src">Model level near 860 hPa; 6-hourly output; AR outlines from IPART.</div>

<!--
Here are the three simulations as weather. Twenty January days over the North Pacific, with vorticity near 850 hPa on top and six-hour rain below; the black outlines are detected rivers. The runs share the sea surface temperature and the calendar, and each makes its own storms, so no frame of one matches a frame of another. All three produce cyclones with fronts trailing from them and rain along the fronts. By eye the fronts under mean squared error are broader and the rain bands paler. An impression from one month needs statistics behind it, and the composites supply them.
-->

---


# Backup: fronts in the AR-relative frame

<div class="cm-cols agu-comp">
<div>

<img src="/agu-ar/fgen_composite.png" class="agu-fig" style="max-height: 390px" alt="Composite frontogenesis and front strength in CAM6, and MSE and AMSE minus CAM6" />

</div>
<div class="cm-right">

- Top row: **CAM6**. Lower rows: each emulator **minus CAM6**.
- The deficit in the 500-hPa front under MSE <b>shrinks under AMSE</b>.
- Low-level frontogenesis at the **head** stays weak under both losses.

<div class="cm-src">Composites over North Pacific ARs; stippling marks differences outside the bootstrap interval. Horizontal kinematic frontogenesis and potential temperature gradient, 1980–2014.</div>

</div>
</div>

<!--
Composite every North Pacific river in the common frame and the differences become maps. The top row is CAM6: frontogenesis at 850 hPa sits on the cold edge of the river and peaks at the head, and the front at 500 hPa lies along the cold flank. The middle row is the emulator trained with mean squared error minus CAM6, and the upper front is weak along the whole river. In the bottom row, with the adjusted loss, that deficit has largely gone and the low-level frontogenesis in the tail and middle has recovered. The blue patch at the head remains in both.
-->

---
clicks: 1
---

# Backup: deficits from CAM6 under MSE and AMSE losses

<div class="cm-cols agu-sum">
<div>

<DeficitDumbbell />

</div>
<div class="cm-right">

- AMSE **halves** the loss of small-scale kinetic energy.
- Frontogenesis in the tail and middle recovers to **within 9%** of CAM6.
- The **head** of the AR stays 18% weak, the 500-hPa front 13%.
- Next test: a matched pair of emulators that differ **in the loss alone**.

</div>
</div>

<div class="cm-src">35-year free runs, 1980–2014; North Pacific ARs; bomb cyclones over the Northern Hemisphere. Frontogenesis rows use the cross-section maximum.</div>

<!--
Here are the measures side by side, starting from the emulator trained with mean squared error. [click] Every one moves toward zero under the adjusted loss, and the recovery is largest in the spectrum and in the frontogenesis that depends on it. The rain tail and the count of rapidly deepening cyclones recover by less. Two residuals remain, highlighted. Frontogenesis at the head of the river is still 18 percent weak, and the upper-level front is 13 percent weak, which earlier work ties to the mean-state baroclinic zone and which a spectral loss would leave alone. A matched pair of emulators that differ in the loss alone will tell us how much of this recovery the loss itself owns.
-->
