# dmf-lab-0208

I design, install and run real-world control systems, for my own homes and for other projects: home automation, energy, UniFi networks and Technische Alternative (TA) programming. The code is written with the Grok tools, reviewed, and shipped in small lots.

[X / @Dmf0208](https://x.com/Dmf0208)

## Projects

| Project | What it is |
| --- | --- |
| [cpu-m-home-automation](https://github.com/dmf-lab-0208/cpu-m-home-automation) | **cpu_m**: house automation on a Revolution Pi (energy, air conditioning, blinds, lighting, irrigation) over Modbus. Architecture, plus self-contained Python modules with unit tests: PV / battery horizon forecast, energy decision engine, blinds logic, sun model, circadian lighting, Modbus register map and reader. |
| [shelly-scripts](https://github.com/dmf-lab-0208/shelly-scripts) | Shelly scripts I run on my own devices: a night passage light driven by a camera webhook, and weather-based garden irrigation. |

## What cpu_m does

- **Predicts instead of only reacting.** A six-hour PV, load and battery forecast decides when flexible loads (air conditioning, water heating, laundry, irrigation) may run, so surplus solar is used rather than exported.
- **Explains its decisions.** Each action carries a reason; plans are logged and can be replayed on recorded data.
- **Shadow mode.** New decision logic runs next to the live one and is compared with real data before it is allowed to act.
- **Blinds, lighting and irrigation** follow explicit rules: wind and rain protection, sun position and facade exposure, a circadian light curve, and weather-based watering.

## Stack

| Area | Tools |
| --- | --- |
| Controller | Revolution Pi (Linux), Python 3, `asyncio`, pymodbus |
| Field bus | Modbus TCP, Technische Alternative C.M.I., UVR controllers |
| Devices | Shelly (Shelly Script / mJS), UniFi Protect |
| Networking | UniFi Network, for my own sites and other projects |
| Quality | pytest, small tagged lots, code audit before every merge |
| AI tooling | Grok Build TUI, Grok CLI, Grok Bot, Grok on the web and mobile |

## How I build with Grok

I use the Grok tools together:

- **Grok Build TUI** (the new terminal interface) and **Grok CLI**: the RevPi code is written with Grok Build, in small tagged lots.
- **Grok Bot**: a team of about twenty specialised agents: domain experts (energy, blinds, lighting, irrigation, security), **Techny** for Technische Alternative programming (TAPPS2, C.M.I.), an ops agent that deploys to the RevPi, agents that audit code, and a chief agent that dispatches the work.
- **Grok on the web and in the mobile apps**, alongside the terminal tools.

Each lot is reviewed by a separate audit agent, merged only after my approval, and deployed with a backup and a log check. New decision logic runs in shadow mode first.

## Technische Alternative

I program TA devices (UVR610, C.M.I., related modules) with Techny. Programs are built in TAPPS2, checked in the official simulator and exported as `.dat` before anything is loaded on a controller. Recent work includes hammam control (UVR610 + SLE10), an outdoor *bisse* (irrigation channel), and the C.M.I. integration (JSON API and Modbus toward the RevPi). TA programs stay with the installations they belong to and are not published.

## Other projects

Besides my own homes, I build the same kind of systems for other projects: home and building automation, Shelly devices, UniFi networks (Network and Protect) and TA control. That code and those configurations stay private.
