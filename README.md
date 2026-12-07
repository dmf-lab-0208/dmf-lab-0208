# dmf-lab-0208

I design and run real-world control systems: home automation, energy, and Technische Alternative (TA) programming. Most of the code is written with [Grok Build](https://grok.com), reviewed, and shipped in small lots.

[X / @Dmf0208](https://x.com/Dmf0208)

## cpu_m — house automation, Melissano (Italy)

A Revolution Pi (Linux, Modbus) runs the house: energy, air conditioning, blinds, lighting, irrigation and security. Machine learning sits at the core — the house predicts instead of only reacting.

- **Energy ML** — a pipeline learns consumption, solar production and comfort patterns, and its outputs drive how the AC units are switched.
- **Predictive AC gate** — each start is decided from a corrected PV forecast (P50), so surplus solar is stored as cold or heat rather than wasted.
- **Thermal models** of the building anticipate comfort needs.
- **Arbiter** — a new energy arbiter runs in shadow mode first and is checked against real data before it is allowed to act.
- **Ten blinds** — wind, rain and presence rules, plus presence simulation when the house is empty.
- **Irrigation** — orchard and hedge zones, scheduled from a TA irradiance sensor (via the C.M.I.), weather and heatwave rules.
- **Hot water** — storage from PV surplus.

The RevPi code stays private ([overview](https://github.com/dmf-lab-0208/cpu-m-home-automation)). Public scripts live in [shelly-scripts](https://github.com/dmf-lab-0208/shelly-scripts).

## Shelly scripts I write myself

On top of the RevPi I write Shelly scripts, scenes and webhooks:

- lighting scenes, a night mode, and presence-driven lighting
- night passage lighting triggered by UniFi Protect webhooks, with a sun-based night window (Italy, and a second home in Toulouse)
- weather-based garden irrigation on a Shelly relay (ET0, rain and temperature)

## Technische Alternative — with Techny

I program TA devices (UVR610, C.M.I., related modules) with **Techny**, a specialised Grok Bot for TAPPS2 / C.M.I. work. Programs are built in TAPPS2, checked in the official simulator, and exported as `.dat` before anything is loaded on a controller.

Recent work includes hammam control (UVR610 + SLE10), an outdoor *bisse* (irrigation channel) on a UVR610, C.M.I. integration (JSON API and Modbus toward the RevPi), and the irradiance sensor that feeds irrigation at cpu_m. I also use the same toolchain on other UVR610 / C.M.I. installations (spa and plant rooms).

## How I build

All of this is written with Grok Build and shipped in small tagged lots. Each lot is reviewed, merged and deployed with a backup and a log check.

A team of more than 20 specialised **Grok Bots** sits around that workflow:

- domain experts for energy, blinds, lighting, security, irrigation and thermal modelling
- **Techny**, for Technische Alternative programming
- two code auditors, who review every branch and every Shelly script
- an ops bot that deploys to the RevPi
- a chief bot that dispatches the work

I use Grok every day on a long-running production system that mixes ML, embedded scripting and multi-agent workflows.
