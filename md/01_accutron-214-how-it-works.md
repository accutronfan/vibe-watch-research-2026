---
title: How the Accutron 214 works: a steel fork that pushed the gears 360 times a second
standfirst: No balance wheel, no hairspring, no escapement. In 1960 a tuning fork moved the seconds hand 360 times a second, and the fork itself turned the wheels.
kicker: Start here
order: 1
slug: accutron-360hz
---

In 1960 Bulova sold a wristwatch with no balance wheel, no hairspring and no escapement. A steel fork inside it vibrated 360 times a second. On one prong of the fork sat a small finger with a ruby tip, and on every vibration that finger pushed a wheel 2.40 mm across, cut with 300 teeth, by exactly one tooth. Bulova's service manual prints the 300 teeth and the 2.40 mm on page 2, and Max Hetzel's patent draws the same part ([service manual](https://docshare.wps.com/document/accutron-series-214-service-manual/664569/), [US2971323A](https://patents.google.com/patent/US2971323A/en)).

That is the whole invention, and it is easy to walk past. The seconds hand of the calibre 214 does not tick. It is pushed 360 times in every second.

![Four movement architectures: power and regulation](../diagrams/10_block_diagrams_four_architectures.svg)

^ Power path and oscillator in a mechanical watch, a quartz watch, the Accutron 214 and a Spring Drive. The Accutron is the only one in which the oscillator also drives the hands.

## Two jobs, one part

A mechanical watch splits the work in two. The mainspring drives the gear train. The balance wheel and hairspring swing to and fro, and the escapement uses that swing to hold the train back and let it forward a little at a time. The balance is the brake. It never pushes anything.

The 214 keeps one idea and removes the other. There is no mainspring, no balance, no hairspring and no escapement. A battery and a single transistor keep a tuning fork swinging. One transistor, a drive coil and a phase-sensing coil form a loop with the fork: the magnet on the fork induces a signal in the sensing coil, the signal tells the transistor when to push, and the fork keeps its own time ([US2971323A](https://patents.google.com/patent/US2971323A/en), [Accutron Watch Page](https://www.accutronwatchpage.com/acctech.htm)).

So the fork does both jobs. It sets the rate, and it drives. Every time a prong moves, the index finger on that prong advances the index wheel by one tooth, and the wheel train carries the motion to the hands. Bulova's 218 Technical Manual of 1966, quoted by the Accutron Watch Page, gives the sequence: in each cycle of the fork the wheel first advances one and a half teeth, then draws back half a tooth, a net gain of exactly one tooth ([index mechanism](https://www.accutronwatchpage.com/accindx.htm)).

Put next to a mechanical watch, the difference is this. In a mechanical watch the spring drives and the balance only brakes. In the Accutron the fork does both. The battery and the transistor only keep the fork swinging, which is the job a mainspring does for a balance. The motion of the hands is entirely mechanical. Only the power comes from a cell.

![Seconds-hand beat rates in 1.0 second](../diagrams/11_seconds_hand_beat_rates.svg)

^ One second of the seconds hand, drawn on one time axis. Quartz moves once, a 28,800 vph balance eight times, the Accutron 360 times.

## Why 360 is a large number

A balance in an ordinary mechanical watch beats at 2.5 to 5 Hz ([Wikipedia, balance wheel](https://en.wikipedia.org/wiki/Balance_wheel)). In my reading of the engineering, running one faster costs energy, wears the escape wheel and makes the oil harder to keep in place, and that is why high-beat movements stayed rare. Breguet's Classique Chronométrie 7727 of 2013 holds its balance on a magnetic pivot and runs it at 10 Hz, or 72,000 vibrations an hour ([Hodinkee](https://www.hodinkee.com/articles/the-breguet-classique-chronometrie-7727), [GPHG](https://www.gphg.org/en/watches/classique-chronometrie)). Later movements went further with silicon, and they are in the [timeline](../chapters/timeline.html).

The 214 ran a mechanical oscillator at 360 Hz in 1960. The figure is Bulova's, repeated by every source on the watch ([Grail Watch](https://grail-watch.com/2022/04/14/bulova-accutron-the-watch-of-the-1960s/)). That is the comparison this site keeps returning to. The Accutron is not a mechanical watch; it runs on a battery. It is a watch whose oscillator and motor are one piece of moving steel, running at 360 Hz, in a watch that sold by the hundred thousand.

What does 360 steps a second look like? On a 12 mm seconds hand each step moves the tip by about 3.5 micrometres. That figure is my own arithmetic: the hand turns 6 degrees in a second, which is 0.0167 degrees per step. The eye resolves two points about 0.09 mm apart at a reading distance of 30 cm, so one step of the Accutron is roughly 25 times too small to see. The hand appears to glide.

## Three parts that made it hard

**The index wheel.** Three hundred teeth on a wheel 2.40 mm across. The service manual prints a tooth pitch of 0.02 mm; worked out from the circumference it is about 25 micrometres. The wheels were cut on adapted Mikron hobbing machines, and how the cutter was ground stayed a trade secret beyond the patent ([Accutron Watch Page, history](https://www.accutronwatchpage.com/acchist.htm), [index wheel](https://www.accutronwatchpage.com/accindx.htm)).

**The jewels.** The finger that pushes the wheel and the pawl that holds it each carry a jewel. In the words of the Accutron Watch Page, “The index and pawl jewels are perfect little square blocks of synthetic ruby, 0.18mm (0.007") square and 0.06mm (0.002) thick.” ([technology page](https://www.accutronwatchpage.com/acctech.htm)).

**The coils.** Each coil holds 8,100 turns of copper wire 0.015 mm thick, about 80 m of wire in all. The same page records that Bulova drew the wire in-house ([Accutron Watch Page](https://www.accutronwatchpage.com/acctech.htm)).

Set against that, the count of parts is small. Bulova's own 1969 question-and-answer booklet says the movement has 12 moving parts ([FAQ, 1969](https://archive.org/metadata/questions-most-frequently-asked-about-bulova-accutron-and-some-answers/metadata)). The often-quoted total of 27 parts, against about 136 for a self-winding watch of the day, comes from one secondary source ([Doensen](http://the-fixers.nl/horloges-pieter/g1.html)).

The promise that came with it was written down. The 214 was guaranteed not to gain or lose more than one minute a month, and was adjusted at the factory to an average of 2 seconds in 24 hours (FAQ, 1969). The next two posts look at what that promise cost to keep: [how many were made](../chapters/made-by-the-million.html), and [what it sold for](../chapters/price-of-a-minute-a-month.html).

## Living with one

The 214 has no crown. Bulova's booklet explains that a crown sees little use on a watch that is never wound, so the hands are set with a lever on the case back (FAQ, 1969). The cell sits under its own hatch on the back. And because 360 Hz is inside the range of human hearing, the watch hums instead of ticking.

## Where it loses

The fork is not symmetrical. The index finger and its jewel sit high on one prong, with the magnet cups and their weights at the tips of the prongs, so turning the watch changes the pull of gravity on those weights and shifts the rate. The Accutron Watch Page describes the effect with the picture of balls rolling up a slope when the prong points upward ([Accutron Watch Page, ESA](https://www.accutronwatchpage.com/acctechesa.htm)). Of the sources I have opened, none records a chronometer certificate for the 214.

Repair is a trade of its own. Setting one up needs the Bulova 600 or 700 Test Set and a Rate Recorder ([Accutron Watch Page, overview](https://www.accutronwatchpage.com/accmain.htm)), and a watchmaker who works on them puts it plainly: “Accutron repair is a delicate procedure requiring specialized knowledge, expertise and equipment.” ([Old Father Time](https://oldfathertime.com/)). After a cell change the fork's phase should be checked under a 20 to 30 times microscope ([Accutron214](https://www.accutron214.com/AccutronQ&A.htm)).

Then there are the parts. According to one source, the hobbing machines were destroyed when Bulova was sold in 1979 ([Accutron Watch Page, history](https://www.accutronwatchpage.com/acchist.htm)). The original 1.35 V mercury cell ([Accutron Watch Page, battery](https://accutronwatchpage.com/accbat.htm)) is no longer made, and the 1.55 V silver-oxide cells that replace it can leave a watch running fast until it is adjusted ([Small Battery Company](https://www.smallbattery.company.org.uk/sbc_accucell1.htm)).

> **A word on opening one.** These pages describe; they do not instruct. On a 214 the cell hatch is the only part meant for the owner. The fork, the coils and the index wheel sit under the case back, and the watchmaker quoted above reports receiving watches ruined by amateurs ([Old Father Time](https://oldfathertime.com/)). A 214 that still runs is worth more running.

## What to take from this

The 214 replaced the balance, the hairspring, the escapement and the mainspring with one fork, a transistor, two coils and a 300-tooth wheel. It ran a mechanical oscillator at 360 Hz in a watch made by the hundred thousand. Its weak points are the same parts that made it difficult: the index wheel and its finger are where wear and adjustment trouble show up, the rate moves with position, and the parts are no longer made.

Where that leaves it against every other movement with a first or a record to its name is the subject of the [timeline](../chapters/timeline.html).
