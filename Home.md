# Star Trek Adventures – Foundry VTT System Guide

This guide explains how to use the **Star Trek Adventures (STA)** system in Foundry Virtual Tabletop.  
It covers actor sheets, item types, automation features, and GM tools.  
The system supports both **1st Edition** and **2nd Edition** rules, automatically adapting where mechanics differ.

---

## Table of Contents
- [Actor Types](#actor-types)
  - [Player Character (PC)](#player-character-pc)
  - [Non-Player Character (NPC)](#non-player-character-npc)
  - [Starship](#starship)
  - [Small Craft](#small-craft)
  - [Scene Traits Actor](#scene-traits-actor)
  - [Extended Tasks](#extended-tasks)
- [Item Types](#item-types)
- [Automation Features](#automation-features)
- [Extras & Tools](#extras--tools)
- [Quick Tips](#quick-tips)

---

## Actor Types

| Actor Type | Description | Tabs | Key Automation |
|------------|-------------|------|----------------|
| **Player Character (PC)** | Full-featured sheet for player-controlled characters. Tracks stats, gear, and story details. | **Overview** – Attributes, Disciplines, Stress, Determination, Momentum, Personal Threat.<br>**Skills** – Focuses and Specialisations.<br>**Talents** – Unique abilities.<br>**Equipment** – Gear and weapons.<br>**Notes** – Biography & details. | Stress bar auto-calculated from stats.<br>Personal Threat bar (STA 2e).<br>Complication range adjusts automatically.<br>Weapons roll Task + Damage in one click.<br>Focuses apply critical range automatically. |
| **Non-Player Character (NPC)** | Streamlined sheet for GMs to run adversaries quickly. | **Stats** – Attributes, Disciplines, Resistances.<br>**Talents** – NPC abilities.<br>**Attacks** – Pre-set weapons & abilities. | Task + Damage rolled together.<br>Complication range applied automatically.<br>Stress & Resistance tracked automatically. |
| **Starship** | Represents any vessel, from shuttles to starships. Can be controlled by players or GM. | **Systems & Departments** – Ship stats.<br>**Crew Roles** – Who is Captain, Helm, Tactical, etc.<br>**Weapons** – Shipboard armaments.<br>**Talents** – Ship upgrades. | Combines crew member stats with ship stats.<br>Shields tracked like Stress.<br>Ship weapons roll Task + Damage with effects. |
| **Small Craft** | Same as Starship sheet but without Crew Support or Launch Bay. | **Systems & Departments**, **Weapons**, **Talents**. | Works identically to starships for rolls, minus large vessel features. |
| **Scene Traits Actor** | An actor used to define environmental or situational traits. | **Traits List** only. | Traits like *"Complication Range +1"* adjust rolls automatically for the scene. |
| **Extended Tasks** | Represents long-term work with progress tracking. | **Task Details**, **Work Track**, **Resistance**, **Magnitude**. | Rolls track work remaining, update automatically, and apply resistance. |

---

## Item Types

| Item Type | Description | Example(s) |
|-----------|-------------|------------|
| **Talents** | Special rules or abilities for characters or ships. Can provide bonuses, actions, or rule exceptions. | *Bold* (character), *Advanced Shields* (ship) |
| **Focuses** | Areas of expertise that expand the chance of critical success when relevant. | *Astrophysics*, *Starfleet Protocols* |
| **Weapons** | Contain Task & Damage details. Roll both in one click with Challenge Dice effects applied automatically. | *Type-2 Phaser*, *Photon Torpedoes* |
| **Values** | Guiding principles that can be challenged for Determination. Supported in STA 1e & 2e. | *The needs of the many outweigh the needs of the few* |
| **Special Rules** | GM-created effects for scenarios. May grant abilities, hazards, or penalties. | *Environmental Hazard*, *Battlefield Conditions* |
| **Equipment** | Gear or tools that are not weapons. | *Tricorder*, *Communicator*, *Medical Kit* |
| **Injuries** | Conditions that impair the character temporarily or permanently. | *Broken Arm*, *Concussion* |
| **Log Sheets** | Record missions, Value use, and challenges. | Campaign logs |
| **Milestones** | Track character growth over arcs or missions. | Character milestone tracker |
| **Small Craft Containers** | Links a small craft actor to a main sheet. | Shuttlecraft Bay entry |
| **Starship Weapons** | Like character weapons but for vessels. | *Phaser Array*, *Disruptor Cannon* |

---

## Automation Features

| Feature | What It Does |
|---------|--------------|
| **Stress Bar Auto-Calculation** | Calculates your maximum Stress from stats and updates automatically when they change. Reduces automatically when damage is applied. |
| **Personal Threat Bar** | Used mainly in STA 2e to track Threat points the GM can spend against your character. Can be adjusted manually or via rolls. |
| **Complication Range Automation** | Adjusts automatically during rolls when Traits, Momentum/Threat spends, or effects change the range. |
| **Task Rolls** | Attribute + Discipline added, Focus applied if relevant, Difficulty checked, and Complication range set automatically. |
| **Damage Rolls** | Rolls Challenge Dice for damage, applies weapon effects like Vicious or Knockdown automatically. |
| **Momentum & Threat Pools** | Shared pools update automatically when points are gained or spent, visible to all players and the GM. |
| **Resistance** | Automatically applied to reduce damage before Stress/Shields are reduced. |
| **Crew Actions** | Combines crew member stats with ship stats for rolls without manual calculation. |

---

## Extras & Tools

### Momentum and Threat Tracker
Floating tracker with plus/minus controls.  
- Can be restricted by user role in settings.  
- Includes quick-roll icons for Challenge Dice and Task Rolls.  
- Optional comm badge icon for NPC ship & crew rolls.

### NPC Ship & Crew Roll Dialog
Appears when no token is selected.  
- Enter ship stats manually for NPC vessels.  
- Choose crew quality (Basic, Proficient, Talented, Exceptional).  
- Applies Focus, Determination, and Difficulty as needed.

### Popcorn-Style Combat Tracker
Optional initiative mode without fixed turn order.  
- Can be toggled in system settings.  
- Useful for narrative initiative.

### Chat Cards
Show roll results, Difficulty, successes, effects, and damage in chat.  
- Makes it easy for the whole table to follow.

### Settings Menu
Configure system behaviour:  
- Allow multiple complications per roll.  
- Set Momentum/Threat permissions.  
- Adjust maximum Reputation for 1e/2e.  
- Set maximum Momentum.  
- Move tracker position on screen.  
- Enable/disable popcorn combat tracker.  
- Control Momentum/Threat chat announcements.

---

## Quick Tips

- **Double-click** an item to open its details.  
- **Right-click** a roll to add Threat, spend Momentum, or adjust Difficulty before rolling.  
- Keep your **actor sheet open** — most automation works from sheet buttons.  
- **GMs** can roll directly from NPC and starship sheets without selecting tokens first.  
- Use **Scene Traits actors** for environmental modifiers that apply to all rolls in a scene.

---

## Edition Notes
> **STA 1e** – Full Power track for ships, 20-point Reputation track for PCs.  
> **STA 2e** – Reserve Power checkbox for ships, Personal Threat bar for PCs, 5-point Reputation track.
