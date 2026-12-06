# SECTION 7K.26 — SECONDS-HAND SMOOTHNESS FROM 1 STEP/SECOND TO CONTINUOUS GLIDE: 4 BPS QUARTZ, 262 KHZ 16 BPS, SEIKO 5S21/5S42 VISCOUS-DAMPED SWEEP, ACCUTRON 360 HZ, AND SPRING DRIVE

*This chapter expands Section 0G.2 with optical resolution calculations and documented movement mechanics — explaining why micro-vibration remains observable on a 16-beat/second 262 kHz quartz hand while Accutron 360 Hz is visually indistinguishable from a continuous glide, dissecting Seiko's spiral-spring and viscous-regulator sweep mechanism (5S21A/5S42A), and stating honestly what public technical sources have not yet confirmed.*

---

## 7K.26.1. The Physical Scale of Sweep Smoothness: Angular Step, Tip Displacement, and Human Visual Resolution

Whether a seconds hand appears to "tick", "stutter", or "glide" depends on two physical variables rather than marketing labels: **discrete steps per second ($N$)** and **linear displacement at the tip of the seconds hand per step ($\Delta s$)** **[ANL]**.

For a standard $R = 12\text{ mm}$ seconds hand, the tip circumference is $2\pi R \approx 75.4\text{ mm}$, so 1 second equals $1/60$ of a revolution or $1.257\text{ mm}$ ($6^\circ$). Dividing each second into $N$ equal steps yields an angular step of $6^\circ / N$ and a linear tip jump of $\Delta s = 1.257 / N\text{ mm}$ **[ANL]**.

At a typical viewing distance of 30 cm, the human eye resolves two points separated by roughly **0.09 mm** **[PHY]**. Plotting every major horological architecture on this single physical yardstick:

| Mechanism / Representative Caliber | Base Oscillator Frequency | Seconds-Hand Rate ($N$) | Angular Step **[ANL]** | 12 mm Tip Displacement **[ANL]** | vs. 0.09 mm Eye Threshold at 30 cm **[ANL]** | Visual Appearance | Source |
|---|---|---|---|---|---|---|---|
| **Standard Quartz** (1 Hz Lavet) | 32,768 Hz | 1 step/s | $6.000^\circ$ | 1.257 mm | ~14× larger | Distinct 1-second tick | [Wikipedia](https://en.wikipedia.org/wiki/Quartz_clock) **[SRC]** |
| **Seiko SII VH31** (Sweep Second Quartz) | 32,768 Hz | 4 beats/s (2 Hz, 14,400 vph) | $1.500^\circ$ | 0.314 mm | ~3.5× larger | Slow mechanical-style stutter | [Caliber Corner VH31](https://calibercorner.com/seiko-caliber-vh31/) **[SRC]** |
| **Vintage Mechanical** (Shanghai A581, ST36) | 2.5 Hz (18,000 vph) | 5 beats/s | $1.200^\circ$ | 0.251 mm | ~2.8× larger | Clearly separated beats | [Caliber Corner A581](https://calibercorner.com/shanghai-caliber-a581/) **[SRC]** |
| **Workhorse Mechanical** (Seiko 7S26, NH35A, Miyota 8215) | 3 Hz (21,600 vph) | 6 beats/s | $1.000^\circ$ | 0.209 mm | ~2.3× larger | Sweeping with visible micro-steps | [Caliber Corner NH35](https://calibercorner.com/seiko-caliber-nh35/) **[SRC]** |
| **4 Hz Mechanical** (ETA 2824-2, Miyota 9015, GS 9S64) | 4 Hz (28,800 vph) | 8 beats/s | $0.750^\circ$ | 0.157 mm | ~1.7× larger | Smoother than 3 Hz, steps still visible | [Caliber Corner 9015](https://calibercorner.com/miyota-caliber-9015/) **[SRC]** |
| **Hi-Beat 5 Hz Mechanical** (Zenith El Primero, GS 9S85/9S86) | 5 Hz (36,000 vph) | 10 beats/s | $0.600^\circ$ | 0.126 mm | ~1.4× larger | Near-smooth; steps visible up close | [Caliber Corner 9S86](https://calibercorner.com/seiko-caliber-9s86/) **[SRC]** |
| **Bulova 262 kHz** (Precisionist P102 / Accutron II 8101) | 262,144 Hz (3-prong crystal) | 16 beats/s | $0.375^\circ$ | 0.079 mm | ~0.9× threshold (right at boundary) | Smooth at arm's length; subtle micro-vibration visible up close | [Caliber Corner 8101](https://calibercorner.com/bulova-caliber-8101/), [Caliber Corner P102](https://calibercorner.com/bulova-caliber-p102/) **[SRC]** |
| **Omega f300 Hz** (ESA 9162) | 300 Hz (tuning fork) | 300 pushes/s | $0.020^\circ$ | 0.0042 mm (4.2 µm) | ~21× smaller | Naked eye cannot resolve steps | [Doensen](https://doensen-watch.nl/g2.html) **[SRC]** |
| **Accutron 214 / 218** | 360 Hz (tuning fork) | 360 pushes/s | $0.0167^\circ$ | 0.0035 mm (3.5 µm) | ~25× smaller | Indistinguishable from continuous glide by naked eye | [Hodinkee](https://www.hodinkee.com/articles/reinventing-time-original-bulova-accutron) **[SRC]** |
| **Seiko 5S21A / 5S42A** | 32,768 Hz (0.25 s motor + spiral spring & viscous regulator) | 4 motor pulses/s → continuous damped release | Continuous damped release | Continuous (no discrete tip jumps) | Below eye threshold | Smooth sweep easily mistaken for mechanical/glide | [Caliber Corner 5S21](https://calibercorner.com/seiko-caliber-5s21/) **[SRC]** |
| **Grand Seiko Spring Drive 9R** | 32,768 Hz (EM brake) | 0 steps (glide wheel at 8 rev/s) | $0^\circ$ | Strictly continuous | Zero steps | Completely flat, silent glide | [Grand Seiko](https://www.grand-seiko.com/us-en/collections/movement/springdrive) **[SRC]** |

---

## 7K.26.2. Why Micro-Vibration Remains Visible on 262 kHz (16 Beats/Second), Whereas Accutron 360 Hz Looks Truly Continuous

The figure **0.079 mm** directly explains what experienced collectors notice when inspecting a Bulova Precisionist or Accutron II (Cal. 8101, P102) at close range **[ANL]**:

1. **Precisionist uses a high-rate stepping motor, not a continuously rotating motor.**
   - Its three-prong torsional quartz crystal vibrates at 262,144 Hz (8× standard 32,768 Hz quartz; [Wikipedia Bulova](https://en.wikipedia.org/wiki/Bulova), [Caliber Corner P102](https://calibercorner.com/bulova-caliber-p102/) **[SRC]**).
   - The divider drives a stepper motor at 16 pulses per second ([Caliber Corner 8101](https://calibercorner.com/bulova-caliber-8101/) explicitly lists `Beats Per Second: 16` **[SRC]**).
   - At 16 beats/second, a 12 mm seconds hand jumps 0.079 mm per pulse, sitting right on the 0.09 mm resolution boundary at 30 cm **[ANL]**.
   - Viewed at 15–20 cm, or on large-dial Precisionist models with a 15–16 mm seconds hand (~0.10 mm tip jump), both the naked eye and slow-motion video reveal 16 subtle micro-stops per second **[ANL]**.
   - Starting and stopping the stepper 16 times per second also raises current draw, which is why Precisionist requires a 20 mm CR2016 3 V lithium cell (nearly as wide as the ~27 mm movement, lasting ~1 year on Cal. 8101; [Caliber Corner 8101](https://calibercorner.com/bulova-caliber-8101/), [P102](https://calibercorner.com/bulova-caliber-p102/) **[SRC]**).
2. **Accutron 214/218 has no stepping motor.**
   - Its resonant 360 Hz tuning fork drives a 300-tooth index wheel directly through a synthetic ruby index jewel 360 times every second, moving a 12 mm hand tip by just **3.5 µm** per push, roughly 25× below human visual resolution **[ANL]**.
   - At 360 Hz, discrete steps also exceed visual flicker fusion, making Accutron's sweep virtually indistinguishable to the naked eye from Spring Drive or a continuous rotary motor **[ANL]**.
   - Only high-speed microscopy exposes the 360 mechanical pushes per second; conversely, the human ear detects the continuous 360 Hz hum, whereas Spring Drive and quartz run silently **[ANL]**.

---

## 7K.26.3. Seiko 5S21A / 5S42A's "Wind-and-Release" Spiral Spring & Viscous Regulator (and Clarifying "5S32")

Roughly a decade before Spring Drive reached limited commercial production (1999), Seiko engineered an ingenious electro-mechanical sweep solution in **Caliber 5S21A** (introduced circa 1988–1989 in Seiko Spirit and Seiko Dolce models) and its date-equipped sibling **5S42A** ([Caliber Corner 5S21](https://calibercorner.com/seiko-caliber-5s21/) **[SRC]**).

**How intermittent stepper pulses become a continuous sweep:**
Instead of pulsing a stepper motor 16 times per second (battery-hungry like 262 kHz) or eliminating the stepper entirely (like Spring Drive), 5S21A retains a standard 32,768 Hz quartz crystal, a 1.55 V silver-oxide battery (SR920SW / 371, ~2-year life), and a load-compensated 0.25-second stepping motor (4 pulses/s) **[SRC]**. The key lies between the stepper motor and the seconds pinion — quoting verbatim the Japanese technical paper abstract cited by Caliber Corner:

> “An intermittent movement of the stepping motor is transferred to a smooth sweeping motion due to the spiral spring and the viscous regulator. This system also allows the continued superiority of quartz watches.” ([Caliber Corner 5S21](https://calibercorner.com/seiko-caliber-5s21/) **[SRC]**)

The mechanism acts as a two-stage mechanical low-pass filter ("pull-and-release"):
- **Charge stage (spiral spring):** every 0.25 seconds the stepping motor advances one step and tensions an intermediate spiral spring rather than jerking the seconds hand directly **[ANL]**.
- **Damped release stage (viscous regulator):** stored elastic energy from the spiral spring unwinds into the seconds-hand arbor against steady viscous fluid damping, converting discrete 4 Hz impulses into a smooth, continuous sweep at the hand tip **[ANL]**.

**Direct behavioral proof from its hacking mechanism:**
- That energy-storing spiral spring explains a signature quirk documented on Caliber Corner: after pulling the crown to hack the seconds hand and pushing it back in on **5S21A**, **the seconds hand may race ahead briefly until stored spring energy dissipates**.
- Verbatim, Caliber Corner: “Upon pushing the crown back in after setting the time on a 5S21A powered watch, the seconds hand may advance forward at a faster rate until the stored energy is released” **[SRC]**.
- On **5S42A** (which adds a date at 3:00 with two crown positions), Seiko upgraded the hacking mechanism so the seconds hand resumes at normal rate immediately from the hacked position **[SRC]**.

**Clarifying the designation "5S32":** across Caliber Corner and Wikipedia records audited for this research, no documented caliber exists under the code **Seiko 5S32**; Seiko's spiral-spring + viscous-regulator sweep-quartz family is **5S21A** (true no-date) and **5S42A** (date). If any domestic Japanese variant marked 5S32 exists outside audited references: no reliable data found.

---

## 7K.26.4. 4 Beats/Second Sweep Quartz (VH31), 6 Hz / 8 Hz Quartz Rates, and Documented Data Limits

For modern affordable and microbrand watches, the most widespread mechanical-style sweep quartz is Seiko Instruments / TMI's **VH Sweep Second Quartz** series, led by **VH31A / VH31B** (tech sheets dated August 2016; VH31B introduced 2023 — [Caliber Corner VH31](https://calibercorner.com/seiko-caliber-vh31/) **[SRC]**):
- 32,768 Hz crystal, 371 battery (~2 years), ±15 seconds/month, operating at **4 beats/second** (2 Hz, equivalent to 14,400 vph — described by Caliber Corner as "quad pulse") **[SRC]**.
- Unlike 5S21A, VH31 has no spiral spring or viscous regulator; its stepper motor ticks four times per second, yielding a 0.314 mm tip step reminiscent of a slow mechanical movement **[ANL]**. Enthusiasts often loosely call VH31 "mecaquartz", though it lacks the mechanical chronograph coupling found in VK63/VK64 **[SRC]**.

**Transparent accounting of unverified claims:**
- **Sweep-quartz movements running at exactly 6 Hz (12 beats/s) or 8 Hz (16 beats/s outside Bulova 262 kHz):**
  - Verified sweep-quartz beat rates in our audited source set are **4 beats/s** (Seiko VH31 = 2 Hz; VH60 is mentioned only in a reader comment without an audited spec sheet) and **16 beats/s** (Bulova 262 kHz Cal. 8101/P102 — equivalent to 8 Hz under the mechanical 2-beats-per-cycle convention **[ANL]**).
  - For quartz sweep calibers specifically at 6 beats/s (3 Hz) or 12 beats/s (6 Hz): no reliable data found in audited sources.
- **Kinetic Auto Relay (hibernation and automatic time recovery):** Wikipedia documents Seiko Kinetic history (AGM prototype 1986, commercial release 1988, Kinetic branding 1991, >8 million units by 2007 — [Wikipedia Automatic quartz](https://en.wikipedia.org/wiki/Automatic_quartz) **[SRC]**), but official technical schematics for the Auto Relay sleep/wake mechanism (5J22/5J32) are not yet in our verified source ledger (only a reader comment mentioning 3-year power reserve): recorded as no reliable data found rather than guessed.

**Section 7K.26 Synthesis [ANL]:** Measured against the same 0.09 mm eye resolution threshold, the hierarchy is unambiguous:
- **Bulova 262 kHz (0.079 mm/step):** sits right on the visual edge so close-up micro-jitter remains observable.
- **Seiko 5S21A / 5S42A:** engineered an ingenious spiral-spring viscous buffer that was later discontinued.
- **Grand Seiko Spring Drive:** achieved zero-step electromagnetic glide 39 years after Accutron.
- **Accutron 214/218 (3.5 µm/step — ~25× below human visual resolution):** holds a proud, distinct technical place for achieving continuous-looking mechanical sweep in 1960 without an IC or stepping motor.

---

## References for Section 7K.26

- [Caliber Corner — Seiko 5S21A](https://calibercorner.com/seiko-caliber-5s21/) (Tier B: spec table, Japanese technical paper quote on spiral spring & viscous regulator, 5S21A vs. 5S42A hacking comparison)
- [Caliber Corner — Seiko VH31](https://calibercorner.com/seiko-caliber-vh31/) (Tier B: 4 beats/second quad pulse, VH31A vs. VH31B)
- [Caliber Corner — Bulova 8101](https://calibercorner.com/bulova-caliber-8101/) & [Bulova P102](https://calibercorner.com/bulova-caliber-p102/) (Tier B: 262,144 Hz, 16 beats per second, CR2016, three-prong torsional crystal)
- [Grand Seiko — Spring Drive](https://www.grand-seiko.com/us-en/collections/movement/springdrive) (Tier A: glide motion, 8 rev/s)
- [Hodinkee — Reinventing Time: Original Bulova Accutron](https://www.hodinkee.com/articles/reinventing-time-original-bulova-accutron) (Tier B: “almost totally smooth path”)
- [Wikipedia — Quartz clock](https://en.wikipedia.org/wiki/Quartz_clock), [Wikipedia — Bulova](https://en.wikipedia.org/wiki/Bulova), [Wikipedia — Automatic quartz](https://en.wikipedia.org/wiki/Automatic_quartz) (Tier C)
