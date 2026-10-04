# User guide

This guide walks through MapleSims from first click to your first results.

No game-theory knowledge needed. The whole flow is five steps, left to right across the page:
**build your character, learn skills, choose where to fight, simulate, read the results.**

In the screenshots, the pink boxes with numbers mark the parts to look at.

### Step 1. Find your way around

When the page opens you see two areas:

- **Left: the Character panel.** Your level, HP/MP, AP, stats and class.
- **Right: four tabs.** **Equipment**, **Skills**, **Combat** and **Results**. Results unlocks after your first simulation.

The big **Simulate** button in the top right runs the simulation. After a run it also shows your
headline number (XP per hour).

![Home screen with the Character panel and tabs](https://raw.githubusercontent.com/maplesims/maplesims-docs/main/images/01-home.png)

### Step 2. Pick a level and a class

1. Type your **level** in the Level box, or drag the slider. Set the level first: changing it later resets your class choice.
2. Click your class: **Warrior**, **Magician**, **Bowman** or **Thief**. A row of job advancements appears (for a Warrior: Fighter, Page, Spearman).
3. Click the **job** you want, for example **Fighter**.
4. Click **Auto assign** to spend your AP on stats that fit the class. You can also type stat values by hand or use the arrows.

The panel below shows the resulting HP, MP, attack, accuracy, crit and more, so you can see what your
choices do straight away.

![Level 30 Fighter with AP assigned](https://raw.githubusercontent.com/maplesims/maplesims-docs/main/images/02-pick-class.png)

Optional: open the **Equipment** tab to change gear. Click any slot to swap an item or upgrade it.
Starter gear is fine for a first try.

### Step 3. Spend your skill points

Open the **Skills** tab. Every job you have unlocked shows its skills with a slider and a **MAX** button.

- The **Build presets** drop-down (top right) loads a ready-made build such as *Fighter / Sword*. This is the quickest way to start.
- Or set skill levels yourself with the sliders.
- **Reset** clears everything. **Export** and **Import** turn your build into a code you can share or load.

![Skills tab with a Fighter build preset](https://raw.githubusercontent.com/maplesims/maplesims-docs/main/images/03-skills.png)

### Step 4. Choose what to fight and where

Open the **Combat** tab. Leave the mode on **Grinding** (Boss encounter is coming soon).

![Combat tab before choosing a target](https://raw.githubusercontent.com/maplesims/maplesims-docs/main/images/04-combat.png)

**a) Pick a monster.** Click the **Target** card. Search by name, or sort and filter by element. The
green number on each row is HP per EXP, a quick measure of how rewarding the monster is. Click one to
select it.

![Picking a monster](https://raw.githubusercontent.com/maplesims/maplesims-docs/main/images/05-pick-monster.png)

**b) Pick a map.** Click the **Map** card and search for a map, for example *Henesys*. Click a map
to select it.

![Picking a map](https://raw.githubusercontent.com/maplesims/maplesims-docs/main/images/06-pick-map.png)

**c) Draw a route.** The map appears with the monsters that spawn there. Click and **drag across
the map** on a platform to draw a path of numbered waypoints. Your character walks that path while
fighting. Right-click a waypoint to remove it, or press **Clear route** to start again.

- **Follow route** walks your waypoints. **Spawn camp** stays in one place.
- **Retrace steps** and **Circular** decide what happens at the end of the route.
- The line colour shows whether a path exists: green means a path was found.

> The Simulate button needs a route. If the Map card flashes red when you click Simulate, draw a route first.

![Drawing a route on the map](https://raw.githubusercontent.com/maplesims/maplesims-docs/main/images/07-draw-route.png)

Scroll down on the Combat tab for the **rotation**: the list of skills your character uses, in
priority order. A sensible default is already filled in. Add blocks (**Keep up**, **Attack**,
**Use skill**, **If**, **While**) to customise it. Skills you have not learned are skipped.

### Step 5. Simulate and read the results

Press **Simulate**. A moment later the **Results** tab opens:

- **Map navigation:** XP per hour, levels gained in one hour, meso winnings per hour and a table of which monsters you killed.
- **Survivability:** potions used per hour, damage taken and knockbacks.
- **Skill breakdown:** damage per skill, hit counts and crit rate.
- **Timeline:** a replay of the run. Press play, change the speed or scrub the minimap.

![Simulation results](https://raw.githubusercontent.com/maplesims/maplesims-docs/main/images/08-results.png)

Change anything (level, gear, skills, route, rotation) and press **Simulate** again to see the
difference. Keep an eye on the big XP/hr number in the top right while you experiment.

### Tips

- Hover over any skill or stat with an **i** icon to read what it means.
- The **gear icon** in the top right of the tabs opens the settings (the app also has a light and dark theme).
- Use **Save character** and **Open Character** (the drop-down at the top of the Character panel) to keep your builds.
- The **About** card at the bottom of the left panel shows the app version and the game data version (for example `cot2-12.08.26`). Include both when you report a problem.
