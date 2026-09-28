# Extras

In addition to actor sheets and items, there are several extra features and tools in the system that help you manage gameplay smoothly.

### Momentum and Threat Tracker

<img width="149" height="114" alt="image" src="https://github.com/user-attachments/assets/490d0078-2238-4a6d-9a88-16e4207489ba" />

The Momentum and Threat tracker lets you keep track of Momentum and Threat generated during the game. You can set permissions in the settings to control who can adjust these values. There's also a minimize button to hide the tracker if needed. Additionally, there are icons to roll Challenge Dice (d6) and Task Rolls (d20) directly, and a comm badge icon to open the NPC ship and crew roll dialog.

## NPC Ship and Crew Roll Dialog

<img width="410" height="547" alt="image" src="https://github.com/user-attachments/assets/8d511ba4-88e4-4157-b78e-e5ec091d6f11" />

This dialog appears if no tokens are selected, allowing you to input basic NPC ship stats manually. You can choose crew quality (Basic, Proficient, Talented, or Exceptional) and adjust Focus, Determination, and other roll details. If tokens are selected, it uses the selected starship and character stats automatically, combining them for quick rolls.

## Popcorn-Style Combat Tracker

<img width="261" height="147" alt="image" src="https://github.com/user-attachments/assets/847f9dfa-6208-4602-92d2-55f988e7e876" />

By default, the system uses a "popcorn" style combat tracker that does not rely on initiative rolls. You can turn this off in the settings if you prefer the default Foundry tracker or another third-party tool.

## Chat Cards

<img width="264" height="321" alt="image" src="https://github.com/user-attachments/assets/71058077-b835-412d-b6c6-4af104df6507" />

When you make a task roll, a chat card appears showing who made the roll, what was rolled, and the outcomes. This makes it easy for everyone to follow along. You can reroll part of your roll by selecting reroll from the chat card.

## Ship Roster

Ship roster allows you to view all of the ships in your system side by side. You will see the crew broken down by characters, Supporting Characters, NPCs and Incidental NPCs. You can make rolls for any selected crew and ship by either free selection of attributes, or, by choosing one of the drop down actions.

You can change to the ship roster view which allows you to view the crew stats side by side.

If you click on a crew member or starship text then the actor sheet will be opened.

You can drag from the actor image onto the canvas to save searching for them in the side bar.

By selecting the checkboxes at the top of the sheet you can limit your view to only those on the active canvas, or choose to include small craft in the list.

## Settings Menu

<img width="741" height="826" alt="image" src="https://github.com/user-attachments/assets/acd97376-368b-4a1e-b363-d70de8088927" />

In the game settings, you can configure various options:

Allow multiple complications per roll.

Set who can update Momentum and Threat (permission levels).

Adjust the maximum Reputation for 1e and 2e.

Change the maximum Momentum the tracker can hold (default is 6).

Choose the screen position of the tracker (bottom-right, bottom-left, top-right, or top-left).

Enable or disable sending Momentum/Threat updates to chat.

Turn off the popcorn-style combat tracker if you don’t want to use it.

### Using custom Initiative

Within the settings menu you can add a custom formula for calculating initiative, you can use any actor attribute of combination thereof in this formula, to view the full list of valid options you can expand the tracked resource list in the combat tracker settings.

<img width="473" height="684" alt="image" src="https://github.com/user-attachments/assets/f9555cf1-f99a-488d-bfcc-6f0f33b7159d" />

If you wanted initiative to be a combination of daring and command then you can add (or subtract) them together as such:

@attributes.daring.value + @disciplines.command.value

You can mix ship and character options together so that a number displays in all cases, where a field is not valid for an actor type, the system assumes 0 for this field. So, you could have:

@attributes.daring.value + @disciplines.command.value + @scale

Which would show you daring and command for a character and scale for a ship.

As in some custom rules talents or traits can modify the initiative value, then you can also do a regex type lookup for a name in the actors items, in the case of "Improved Reaction Control Systems" you could include:

@items.ImprovedReactionControlSystems(-1)

Note that the name is provided without spaces and that the modifier this causes is in parentheses at the end of the expression. You do not need to add the Improved Reaction Control Systems to the character sheet without spaces, only in the calculation.

So, your calculation could look like:

@attributes.daring.value + @disciplines.command.value + @scale + @items.ImprovedReactionControlSystems(-1)

Once this is done, change the tracked resource (as in the image above), to be customInitiative

If you don not want to use this feature, ignore the box in settings, and choose any other resource you would prefer to track.
