# Star Trek Adventures – Foundry VTT System Guide

This guide explains how to use the **Star Trek Adventures (STA)** system in Foundry Virtual Tabletop as implemented in this world.  
It covers actor sheets, item types, automation features, and table tools.  
The system supports both **1st Edition** and **2nd Edition** rules.

---

## Table of Contents
- [Quick Start (Working With Items)](#quick-start-working-with-items)
- [Actor Types](#actor-types)
  - [Player Character (PC)](#player-character-pc)
  - [Non-Player Character (NPC)](#non-player-character-npc)
  - [Starship](#starship)
  - [Small Craft](#small-craft)
  - [Scene Traits Actor](#scene-traits-actor)
  - [Extended Tasks](#extended-tasks)
  - [Choosing Actor Sheet Types](#choosing-actor-sheet-types)
- [Item Types](#item-types)
- [Automation Features](#automation-features)
- [Extras & Tools](#extras--tools)
- [Edition Notes (1e vs 2e)](#edition-notes-1e-vs-2e)
- [Further Reading](#further-reading)

---

## Quick Start (Working With Items)

- You can create items **in the sidebar** and drag them onto an actor, **or** create them **directly on the actor sheet** using the **“+”** at the top of the relevant section. Either approach works.
- If you try to drop an **incompatible item** on an actor, you’ll get a clear error (e.g., “This actor cannot hold a Starship weapon.”). Use the correct item type (e.g., **Character Weapon** for PCs).

---

## Actor Types

### Player Character (PC)

A full sheet for player-controlled characters.

**Character Tab**
- Top-left: **Portrait** and **Name**.
- Tracks:
  - **Reputation** *(2e default length: 5; 1e default length: 20; both configurable in settings)*  
  - **Determination** *(default length: 3)*  
  - **Stress** *(auto-calculated from stats; see Automation)*
- Left column: **Attributes** and **Disciplines** with **checkboxes** — choose one of each for task rolls.  
  - **2e option:** *Set Reputation as Discipline* for rolls that substitute Reputation.
- Actions & controls:
  - **Perform Task** — main task roll
  - **Roll Acclaim** — end-of-campaign reputation changes
  - **(1e only) Perform Challenge** — challenge roll
  - **Stress Modifier** — manual adjustment box (for house rules)
- Bottom area: **Species, Rank, Assignment**, and background details.

**Traits Tab**
- Manage: **Values, Talents, Focuses, Traits**, and **Belongings** (weapons, armor, gear).  
- **Injuries** also appear here.  
- Drag-and-drop from the Items directory is supported.

**Development Tab**
- **Character Log** (per-mission notes), **Milestones & Arcs** (progress tracking), and checklists for improvements.

**Notes Tab**
- Free-form text area for campaign notes, NPCs, and story details.

---

### Non-Player Character (NPC)

Streamlined for quick GM use.
- Tabs: **Stats** (Attributes, Disciplines, Resistances), **Talents**, **Attacks** (pre-set weapon/ability buttons).
- Rolls are one-click and optimized for speed.

---

### Starship

Single-page vessel sheet (players or GM).
- Tracks:
  - **Crew Support** — **dynamic from Scale**
  - **Shields** — **dynamic from Systems/Departments and relevant Talents**
  - **(2e)** **Reserve Power** and **Shaken** checkboxes
  - **(1e)** **Power** track instead of Reserve Power
  - **Scale** and **Resistance**
- **Systems & Departments** list with values and **Breach column**.  
  Breach thresholds change colour to indicate disabled/destroyed states.
- **Perform Task** button and optional modifiers (Shields/Crew) if your table uses them.
- Starship details (service date, mission profile, talents, traits, cargo) are kept on this page.

---

### Small Craft

A lighter version of the Starship sheet:
- No **Crew Support** (and no **Launch Bay**) section.
- Otherwise functions like a starship for rolls and tracking.
- Can be **linked to a character** via a *Small Craft Container* item (see Item Types).

---

### Scene Traits Actor

An actor you can drop into a scene to set **environmental traits** (e.g., *dark*, *cold*, *smoky*).
- Example: adding **“Complication Range +1”** raises the default complication range for **all rolls** in that scene.
- Remove the trait to return to normal.

---

### Extended Tasks

A dedicated sheet for long-term work:
- Set **Work Track length**, **Difficulty**, **Magnitude**, and **Resistance**.
- Add notes describing scope and approach.
- Progress and resistance are tracked automatically by rolls.

---

### Choosing Actor Sheet Types

In **Game Settings → Default Document Sheets**, choose which sheet new actors use (**1e**, **2e**, or **NPC**).  
You can override per actor.

**2e NPC Tiers:**
- **Minor** — **no** personal threat
- **Notable** — **personal threat 3**
- **Major** — **personal threat 6 + number of Values**  
  *(The sheet sets this dynamically based on your selection.)*

---

## Item Types

- **Value** — Name + description of a core belief or principle.
- **Talent** — Name, optional **type/requirements** (e.g., species or attribute prerequisites), and description (what it does and when it applies).
- **Focus** — Name + description (specialised expertise applied to rolls).
- **Trait** — Name, **quantity** (stacking), and description. Use quantity to avoid duplicate entries.
- **Character Weapon** — Name; flags like **Opportunity/Escalation**, **Stun/Deadly**; **Range**; properties (**Accurate, Area, Charge, Cumbersome**, etc.); description.
- **Item (Gear)** — Name, **quantity**, **Opportunity/Escalation** cost (if any), and description.
- **Log Sheet** — Name; auto-pulls the actor’s **Values**; mark each Value as **Unused**, **Used Positively**, **Used Negatively**, or **Challenged** for that mission; description.
- **Milestone** — Name; checkbox if it’s an **Arc**; if so, set **required steps**; select **associated Logs** from a dropdown; description.
- **Small Craft Container** — Name; pick **Small Craft Type** from a dropdown of system small craft; **quantity**; description.  
  *Convenience link to open the small craft actor (actors can’t be embedded inside actors).*
- **Starship Weapon** — As per Character Weapon but for vessels (range/damage/effects appropriate to ships).

---

## Automation Features

- **Stress Bar (PC)** — **Auto-calculated** from stats; updates when stats change and when damage is applied.  
  Talents/Traits like **Tough**/**Resolute** adjust this automatically.
- **Personal Threat (PC & 2e NPCs)** — Personal threat **track** on PCs (2e) and per **NPC tier** in 2e (see above). Values set dynamically.
- **Complication Range** — Adjusts automatically on relevant rolls (Traits, Momentum/Threat spends, scene effects).
- **Task Rolls** — Choose Attribute + Discipline (or 2e: *Set Reputation as Discipline* when appropriate), apply Focus if relevant, roll vs Difficulty, apply comp range automatically.
- **Damage Rolls** — Challenge Dice with weapon effects (e.g., **Vicious, Knockdown, Piercing**) applied automatically; Stress/Shields reduced accordingly.
- **Resistance** — Auto-applied before Stress/Shields are affected.
- **Starship Combos** — Rolls can combine a **crew member’s Attribute/Discipline** with the **ship’s Systems/Departments** automatically.
- **Shields** — Tracked like Stress; adjust automatically on damage.
- **Scene Traits** — Scene-level modifiers (like Complication Range changes) apply to all rolls until removed.
- **Chat Cards** — Clear task result readouts in chat for table visibility.

---

## Extras & Tools

**Momentum & Threat Tracker**
- Floating tracker (position configurable).  
- Permissions control who can adjust values.  
- Minimise button; quick-roll icons for **d6 (CD)** and **d20 (Task)**.  
- *Comm badge* icon opens the **NPC Ship & Crew Roll** dialog.

**NPC Ship & Crew Roll Dialog**
- Appears when **no token is selected**.  
- Enter basic ship stats and choose **Crew Quality**: *Basic, Proficient, Talented, Exceptional*.  
- Supports Focus/Determination toggles and Difficulty adjustments.  
- If tokens are selected, the dialog uses **selected starship + character** automatically.

**Popcorn-Style Combat Tracker**
- Optional “next-to-act” narrative tracker (no fixed initiative).  
- Toggle in system settings.

**Settings Highlights**
- Allow **multiple complications** per roll.  
- Permissions for **Momentum/Threat** editing.  
- Max **Reputation** (1e/2e) and **Momentum** cap.  
- Tracker **screen position**.  
- Enable/disable **Momentum/Threat chat** messages.  
- Turn **Popcorn combat** on/off.

---

## Edition Notes (1e vs 2e)

- **Reputation Track:** 1e default **20**; 2e default **5**.  
- **Determination:** Default length **3** (both editions).  
- **Starships:**  
  - 1e uses a **Power** track.  
  - 2e uses **Reserve Power** (checkbox) and **Shaken** status.
- **2e NPC Tiers:** Minor (no personal threat), Notable (3), Major (**6 + Values**).

---

## Further Reading
- [[Actor-Sheets]] — All actor sheet tabs with screenshots and notes  
- [[Item-Types]] — Fields and usage examples for every item type  
- [[Automation]] — What the system does for you during play

