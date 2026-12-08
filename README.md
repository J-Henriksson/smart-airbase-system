<div align="center">

<img src="docs/mark.png" width="110" alt="ROAD2AIR mark: a Gripen seen from above, in gold" />

<h1>ROAD2AIR</h1>

<h3>SAAB's airbase board game, playable in the browser</h3>

<p>
<a href="#the-hackathon"><img alt="Winner of the SAAB Smart Airbase Hackathon" src="https://img.shields.io/badge/%F0%9F%8F%86%20Winner-SAAB%20Smart%20Airbase%20Hackathon-f2b705?style=for-the-badge&labelColor=15191c" /></a>
</p>

<p>
You run a Gripen airbase for seven days, from peace through crisis to war.<br/>
Every sortie starts with a dice roll, every hour wears the aircraft down, and there are never enough hangar bays.<br/>
The rules, phases and dice tables come from SAAB's board game. The bookkeeping is done for you.
</p>

<p>
<b><a href="https://j-henriksson.github.io/smart-airbase-system/">Play it in your browser</a></b>
&nbsp;·&nbsp;
<a href="#a-first-turn">How to play</a>
&nbsp;·&nbsp;
<a href="presentation/ROAD2AIR_TECH_PRE_READ_EN.pdf">Tech pre-read (PDF)</a> (<a href="presentation/ROAD2AIR_TECH_PRE_READ.pdf">Swedish</a>)
</p>

<p>
<img alt="React 18" src="https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white&labelColor=15191c" />
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white&labelColor=15191c" />
<img alt="Vite" src="https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white&labelColor=15191c" />
<img alt="No backend" src="https://img.shields.io/badge/backend-none-2ea44f?labelColor=15191c" />
</p>

<img src="docs/shots/demo.gif" width="100%" alt="Animated walkthrough: starting a campaign, dragging a Gripen onto the runway, the start-up roll, a second Gripen into the hangar, then the tactical map" />

<sub>One take: start a campaign → drag a Gripen onto the runway → the start-up roll → a second one into the hangar → the tactical map.</sub>

<br/>

<a href="#the-game">The game</a> ·
<a href="#how-a-turn-works">A turn</a> ·
<a href="#dice-from-the-deck">The dice</a> ·
<a href="#around-the-base">Around the base</a> ·
<a href="#how-it-is-built">How it is built</a> ·
<a href="#try-it">Try it</a> ·
<a href="#the-hackathon">The hackathon</a>

</div>

## The game

*Flygbasbrädspelet* is SAAB's board game about keeping an airbase running as peace turns to war. Orders come down from above, aircraft have to be fuelled, armed and checked before they fly, things break, and fuel, weapons, spare parts and people run short while the situation gets worse. On paper, a lot of the game is bookkeeping. ROAD2AIR keeps the books and leaves the decisions to you.

You command three bases on real Swedish airfields, with 32 aircraft between them:

| Base | Airfield | Aircraft | Hangar bays |
|---|---|---|:---:|
| MOB, main base | Malmen, Linköping | 12 Gripen E | 8 |
| FOB N | Kallax, Luleå | 12 Gripen E, 2 LOTUS | 2 |
| FOB S | Ängelholm | 6 Gripen F | 1 |

The campaign lasts seven days, and the orders get heavier as it escalates:

| Days | Phase | Orders each day | Base fuel used per hour of flying |
|---|---|---|:---:|
| 1 | FRED, peace | Two aircraft on quick-reaction alert around the clock, a reconnaissance pair | 0.5 % |
| 2–4 | KRIS, crisis | The alert pair, four-ship air defence, an airborne early-warning sortie, a reconnaissance pair | 1.5 % |
| 5–7 | KRIG, war | The alert pair, six-ship air defence from two bases, an attack package of four with two escorts, eight hours of reconnaissance | 3 % |

On day 7 cannibalising parts from other aircraft (*plundring*) is banned.

## How a turn works

A turn is one hour. It follows the turn sheet from the board game, 14 phases from reading the orders to moving the clock. The game runs the bookkeeping phases on its own and stops at the seven that need a decision: reading the orders, grouping, assigning aircraft, ordering preparation, status cards, carrying out the preparation and the maintenance plan.

<p align="center">
<img src="docs/shots/turn.jpg" width="100%" alt="The turn tracker: INIT, ATO, RESURSER, GRUPP, PERSONAL, BEHOV, TIDSPLAN, TILLDELA, BEORDRA, STATUS, KLARGÖR, RAPPORT, UH-PLAN, TID, with ATO as the current phase" />
</p>

Time is what hurts. Every hour on the ground costs an aircraft 5–10 % of its health, and every hour in the air 20–30 %. At 0 % it is grounded. Each aircraft also counts down to its 100-hour service. With 8 hangar bays at the main base and only 1 at FOB S, who gets a bay is a decision you make every hour.

<p align="center">
<img src="docs/shots/base.jpg" width="100%" alt="Base overview of the main base on day 2: four Gripens on the apron, four in the hangars, four on missions, and the fuel and ammunition depots" />
<br/><sub>The main base on day 2. Drag an aircraft onto the runway to fly it, into a hangar to service it, or onto the parts store, fuel or ammunition depot.</sub>
</p>

## Dice from the deck

Every preparation, landing and service is a roll of one six-sided die, using the outcome tables (*utfall*) from the board game.

**Start-up roll.** On 1–4 the aircraft is ready and a second roll sets how long the sortie lasts, 1–3 hours. On 5–6 something is wrong, and a fault roll decides what:

| Fault roll | Fault | Repair | Where | Weapons lost |
|:---:|---|---|---|:---:|
| 1 | Quick LRU swap | 2 h | Service bay | 10 % |
| 2 | Quick LRU swap | 2 h | Minor workshop | 30 % |
| 3 | Complex LRU swap | 6 h | Major workshop | 50 % |
| 4 | Composite repair | 16 h, plus 10 % | Major workshop | 70 % |

**Landing roll.** On 1–4 the aircraft is fine. On 5–6 a second roll gives anything from a wheel change (2 h) to a direct repair (16 h).

**Service roll.** Putting an aircraft that still works in the hangar brings it back to 100 % in 2 hours on 1–4. On 5–6 the technicians find a hidden fault.

The roll dialogs come with a recommendation based on the base's current state, for example *"a bay is free (4/8), send it to service now"*. You can follow it or ignore it and keep the aircraft grounded.

<table>
<tr>
<td width="50%"><img src="docs/shots/preflight-fault.gif" alt="A Gripen dragged onto the runway rolls a 6 on start-up, then a 4 on the fault roll: composite repair, 18 hours, 70 % weapons lost" /></td>
<td width="50%"><img src="docs/shots/map-follow.gif" alt="The tactical map with four aircraft on quick-reaction alert around the main base; clicking one follows it in flight" /></td>
</tr>
<tr>
<td align="center"><b>A start-up roll that fails</b><br/><sub>6, then a 4 on the fault roll: 18 hours in the major workshop</sub></td>
<td align="center"><b>Following a sortie</b><br/><sub>click an aircraft on the map and the camera follows it</sub></td>
</tr>
</table>

## Around the base

<table>
<tr>
<td width="50%" valign="top">
<img src="docs/shots/ato.jpg" alt="The ATO page: the day's orders on the left, the aircraft picker for a four-ship air defence order, and the day's orders on a timeline" />
<br/><b>The ATO</b><br/>
The orders from above: mission, time window, number of aircraft, weapons, launch base and priority. Pick the aircraft, send the order and see the whole day on a timeline. New orders arrive every morning, and you can add your own or import them from a CSV file.
</td>
<td width="50%" valign="top">
<img src="docs/shots/map.jpg" alt="The tactical map around Linköping with the main base marked red for low readiness, aircraft in flight, and the base panel with fuel, weapons, spare parts and bays" />
<br/><b>The tactical map</b><br/>
All six bases on their real airfields, including the reserve bases at Vidsel, Ronneby and Söderhamn. Click a base to see its readiness, fuel, weapons, parts and bays. Click an aircraft to follow it.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="docs/shots/aircraft.jpg" alt="The page for Gripen GE05 under service: direct repair with 8 hours left, health per system, pilot, crew chief and mission count" />
<br/><b>Every aircraft</b><br/>
Health per system, the pilot and crew chief, flight hours, hours to the next service and what it is doing right now. From here you can also move it to another base.
</td>
<td width="50%" valign="top">
<img src="docs/shots/fleet.jpg" alt="Remaining life and recommendations: the three best aircraft for a strike, what is stuck in maintenance, which aircraft to save, and a check of whether GE10 can fly a 2-hour sortie" />
<br/><b>Who flies next</b><br/>
Each aircraft gets a readiness score from health, weapons, pilot and turnaround. The panel picks the best three for a strike, lists what is stuck in maintenance and for how long, and checks whether an aircraft can fly a 2-hour sortie before its service is due.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="docs/shots/resources.jpg" alt="Resources at the main base: fuel, four weapon types, spare parts and exchange units, personnel by trade and what each maintenance team is doing" />
<br/><b>Resources</b><br/>
Fuel, four weapon types, spare parts and exchange units, personnel by trade, and what each maintenance team is working on.
</td>
<td width="50%" valign="top">
<img src="docs/shots/history.jpg" alt="The history page: a log of turns, reports and maintenance, and a summary of how the fleet's time was split and the risk profile" />
<br/><b>After-action review</b><br/>
Everything that happened, filterable by aircraft, risk and type, with how the fleet's time was split between flying, maintenance and everything else.
</td>
</tr>
</table>

The interface is in Swedish, like the board game. A few words that help:

| On screen | Meaning |
|---|---|
| FRED, KRIS, KRIG | peace, crisis, war |
| MC, NMC | mission capable, not mission capable |
| UPP, UH | on a mission (*uppdrag*), in maintenance (*underhåll*) |
| Klargöring | getting an aircraft ready to fly |
| Utfall | the outcome of a roll |
| Nästa fas | next phase |

## How it is built

Everything runs in the browser. There is no server: the build is a folder of static files, served from GitHub Pages.

The game engine is one function, `gameReducer(state, action)` in [`src/core/engine.ts`](src/core/engine.ts). Every click and drag becomes an action, [`validateAction`](src/core/validators.ts) checks it, and the reducer returns the next state. Nothing in `src/core` depends on React, so the rules can be run and tested without a browser. All pages share one `GameProvider`, so the dashboard, the ATO, the map and the aircraft pages always show the same game.

### The rules are data

The dice tables, repair times, capacities and phases live in [`src/data/config/`](src/data/config). Changing the game means changing a table, not the engine:

```ts
// src/data/config/probabilities.ts: the start-up fault table (trimmed)
{ roll: 1, faultType: "quick_lru",     repairTime: 2,  facility: "service_bay" },
{ roll: 2, faultType: "quick_lru",     repairTime: 2,  facility: "minor_workshop" },
{ roll: 3, faultType: "complex_lru",   repairTime: 6,  facility: "major_workshop" },
{ roll: 4, faultType: "direct_repair", repairTime: 16, facility: "major_workshop" },

export const WEAPON_LOSS_BY_ROLL = [10, 30, 50, 70, 90, 100];
export const EXTRA_MAINTENANCE_TIME_BY_ROLL = [0, 0, 0, 10, 20, 50];
```

The recommendations are rules over the live state, in [`src/core/recommendations.ts`](src/core/recommendations.ts): low fuel, a spare part running out, an aircraft close to its service, a queue for the hangar, an order there aren't enough aircraft for.

| Part | Built with |
|---|---|
| Interface | React 18, TypeScript, Tailwind CSS and shadcn/ui, Framer Motion |
| State | `useReducer` and React Context |
| Map | MapLibre GL through react-map-gl, CARTO dark tiles |
| Charts | Recharts |
| Build and hosting | Vite, GitHub Actions, GitHub Pages |
| Tests | Vitest |

## Try it

**Live:** https://j-henriksson.github.io/smart-airbase-system/

**Locally:**

```sh
git clone https://github.com/J-Henriksson/smart-airbase-system.git
cd smart-airbase-system
npm install
npm run dev        # http://localhost:8080
npm run build      # static build in dist/
npm test
```

### A first turn

1. Click **Starta med standardinställningar** to start with the default resources, or **Anpassa resurser** to set your own.
2. Drag a Gripen from the apron onto the runway. The start-up roll decides whether it goes.
3. Drag a worn aircraft (orange or red) into a hangar to service it.
4. Open **ATO planering**, pick an order, choose aircraft under **Tilldela** and send it.
5. Press **Nästa fas** to move to the next decision. One turn is one hour.

## Project layout

```
src/core/          the engine: reducer, phases, dice, validation, recommendations
src/data/config/   the rules as data: dice tables, durations, capacities, phases, scenario
src/data/          the starting state and the pilot roster
src/context/       GameProvider and the useGame() hook
src/pages/         dashboard, ATO, map, aircraft, after-action review
src/components/    the base view, the roll dialogs, the ATO editor and timeline, panels
src/types/game.ts  every type in the game, in one file
presentation/      the tech pre-read for SAAB (PDF and PowerPoint, English and Swedish)
docs/              screenshots and GIFs for this README
```

## The hackathon

ROAD2AIR was built by **Team Road2Air** ([contributors](../../graphs/contributors)) at SAAB's **Smart Airbase** hackathon in March 2026, and won it. The brief was to turn SAAB's physical airbase board game into software without losing what makes it hard.

The jury wrote:

> *"En källtrogen digitalisering av flygbasbrädspelet med attraktivt och intuitivt gränssnitt, inklusive en fullt spelbar demo samt AI-stöd. Den taktiska kartan är en trevlig bonus som gör spelet mer levande. Spelet känns redan imponerande färdigt med tanke på den korta utvecklingstiden."*
>
> A faithful digitisation of the airbase board game with an attractive, intuitive interface, a fully playable demo and AI support. The tactical map is a nice bonus that makes the game feel more alive. Given the short development time, the game already feels impressively finished.

---

<sub>Map data © OpenStreetMap contributors, map tiles © CARTO. The bases, aircraft types, phases and dice tables follow SAAB's board game material.</sub>
