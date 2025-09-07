# Chroma Trigger Format Documentation

Speen Chroma 2 uses a special format to write triggers for your charts. This format should only be used when charting. If you are distributing your chart, remember to [integrate](https://github.com/Raoul1808/srtb-integration-program) chroma triggers in your chart.

This page will document all the chroma triggers, and will also include some examples.

> [!IMPORTANT]
> The entire format is CASE-INSENSITIVE. e.g: `NoteA`, `notea`, `NOTEA` and `nOtEa` are treated exactly the same.

## File setup

> [!TIP]
>
> TL;DR: If you have experience with speed triggers, the file setup and loading logic is identical to DTS, except that the file extension should be `.chroma` instead of `.speeds`. You can then skip this section.

To begin writing chroma triggers, head over to your customs directory where the srtb file for your chart is located, create a new file named identically and change its extension to `.chroma`. For example, if you are adding chroma triggers to a chart whose srtb file is `NULCTRL.srtb`, you'll want to create a file named `NULCTRL.chroma`.

For difficulty-specific triggers, simply append the name of the difficulty in all caps. For example, if you want different triggers of the easy and expert charts, right next to `NULCTRL.srtb` you should create 2 files named `NULCTRL_EASY.chroma` and `NULCTRL_EXPERT.chroma`.

If, for example, you are charting an XD difficulty for NULCTRL and there is no `NULCTRL_XD.chroma` file but a `NULCTRL.chroma` file exists, triggers from this file will be loaded as fallback. If both `NULCTRL.chroma` and `NULCTRL_XD.chroma` exist, the difficulty-specific file will be loaded.

When writing and loading chroma triggers from a file, you can use the Change Difficulty button in the editor to reload triggers.

## Quick Trigger Reference Table

| Trigger                             | Syntax                                                                         | Extractable* |
|-------------------------------------|--------------------------------------------------------------------------------|--------------|
| [Regular](#regular-trigger)         | `<note type> <start time> <end time> <start color> <end color>`                | Yes          | 
| [Instant](#instant-trigger)         | `Instant <note type> <time> <color>`                                           | Yes          |
| [Start](#start-trigger)             | `Start <note type> <color>`                                                    | Yes          |
| [Set](#set-trigger)                 | `Set <name> <color>`                                                           | No           |
| [Swap Instant](#swap-instant)       | `Swap Instant <time> <note type 1> <note type 2>`                              | No           |
| [Swap Flash](#swap-flash)           | `Swap Flash <start time> <end time> <note type 1> <note type 2> <flash color>` | No           |
| [Repeat](#repeat-blocks)            | *See [Repeat Blocks](#repeat-blocks) section*                                  | No           |
| [EndRepeat](#repeat-blocks)         | *See [Repeat Blocks](#repeat-blocks) section*                                  | No           |

*Extractable: whether this specific trigger can be extracted back from an srtb file with integrated triggers or not.

## Comments

Lines starting with `#` are not parsed and can be used as comments.

Empty lines/lines with just whitespace are skipped, so feel free to put some space in your triggers file.

## Note Types

Chroma triggers can be used on any of the following note types/elements:

| Chroma Note Type         | Corresponding in-game note/element                                 |
|--------------------------|--------------------------------------------------------------------|
| `NoteA`                  | The first note color (notes and wheel are affected)                |
| `NoteB`                  | The second note color (notes and wheel are affected)               |
| `Beat`                   | Beats and the beat bar on the wheel. Beat holds are also affected. |
| `SpinLeft` `LeftSpin`    | Left Spins                                                         |
| `SpinRight` `RightSpin`  | Right Spins                                                        |
| `Scratch`                | Scratch zones                                                      |
| `Ancillary` `Highlights` | Highlights (lights on the sides of the wheel)                      |

> [!TIP]
> Note types are case-insensitive, as is the whole chroma format.

## Colors

All colors must be in hexadecimal with a leading `#` character. For example:
- #1f1e33: this is a valid color
- 0xe0e1cc: this is not a valid color
- ff00ff: this is not a valid color, it will be interpreted as a color variable instead

When using the `Start` trigger, `Default` colors are created for the target note types (see [Start trigger](#start-trigger) section). Default colors can be used in most of the triggers with a few exceptions that will be noted.

Color variables can be created and used anywhere, as long as they are properly defined. See [Set trigger](#set-trigger) section.

## Regular Trigger

The regular trigger is the standard trigger for chroma triggers. Every trigger variant can be described as one of more regular chroma triggers.

The regular trigger fades from the starting color at the starting time to the target color at the ending time. Color interpolation is done in an HSL color space (for optimization reasons) so color transitions may look a little odd in the game.

This can also be exploited to create a fake rainbow effect: see sodapant's [NULCTRL Meiso flip modchart](https://spinsha.re/song/12031).

Example:
```
NoteA 11.0 15.0 #1f1e33 #e0e1cc
Beat 7.27 11.16 #ff0000 #0000ff
```

## Start Trigger

The start trigger is used to define default note colors. It is recommended to always set a default color for every note type.

Once the start trigger is used, the `Default` color for the corresponding note type is defined.

When `Default` appears as a trigger color argument, the affected note type's default note color will be used.

You can also use other note colors' default color types as well by appending the note type's name to the `Default` color (e.g: `DefaultNoteA`, `DefaultHighlights`)

Example:
```
Start NoteA #1f1e33

NoteA 11.0 15.0 Default #e0e1cc
NoteA 15.0 16.0 #ffffff Default
NoteB 15.0 16.0 DefaultNoteA #ffffff
```

> [!NOTE]
> `Default` colors cannot be used with this trigger.

## Instant Trigger

The instant trigger can be used to instantly change the color of a note.

If it the equivalent of a regular trigger with both starting and ending times and colors set to be the same.

Example:
```
Instant NoteA 11.0 #1f1e33
Instant NoteB 11.0 #e0e1cc
```

## Set Trigger

The set trigger is used to define color variables, or aliases.

Color variables can be used anywhere and can be changed anytime, as long as the variable is defined before its first use.

Colors variables can also be redefined midway through a chart by simply re-using the `Set` trigger on it.

Example:
```
Set DarkPurple #1f1e33

Start NoteA DarkPurple

Instant NoteB 11.0 DarkPurple

# Incorrect trigger example: color MyCustomColor doesn't exist (yet)
# Instant Beat 12.0 MyCustomColor
```

> [!IMPORTANT]
> Variable names only support a limited set of characters (only letters numbers, hyphens and underscores) and cannot contain the word `default` in their name.

> [!TIP]
> Variable colors are case-insensitive, as is the whole chroma format.

> [!NOTE]
> `Default` colors cannot be used with this trigger.`

## Swap Trigger

The swap trigger is used to swap two note colors at a certain timestamp.

This trigger comes in two flavours.

### Swap Instant

The instant variant of the swap trigger will instantly swap two note colors at the specified timestamp.

Example:
```
Start NoteA #ff0000
Start NoteB #0000ff

Swap Instant 10.0 NoteA NoteB
```

### Swap Flash

The flash variant of the swap will swap two note colors after an instant flash transition to a third color.

Example:
```
Start NoteA #ff0000
Start NoteB #0000ff

Swap Flash 10.0 11.0 NoteA NoteB #ffffff

# Equivalent to:
# NoteA 10.0 11.0 #ffffff DefaultNoteB
# NoteB 10.0 11.0 #ffffff DefaultNoteA
```

> [!NOTE]
> `Default` cannot be used due to ambiguity, however `Default<note type>` works.

## Repeat Blocks

Repeat Blocks can be used to repeat a set of triggers for a certain amount of times with a specific repeat interval.

They follow the format:
```
Repeat <amount of times> interval <interval between repeats>
<triggers>
EndRepeat
```

For each trigger in the repeat block, on each repetition, the interval will be added to the starting and ending time of each trigger.

Example:
```
Start NoteA #ff0000
Set Blue #0000ff

Repeat 4 interval 1.0
NoteA 10.0 10.5 DefaultNoteA Blue
NoteA 10.5 11.0 Blue DefaultNoteA
EndRepeat

# The repeat above is equivalent to doing:
# NoteA 10.0 10.5 DefaultNoteA Blue
# NoteA 10.5 11.0 Blue DefaultNoteA
# NoteA 11.0 11.5 DefaultNoteA Blue
# NoteA 11.5 12.0 Blue DefaultNoteA
# NoteA 12.0 12.5 DefaultNoteA Blue
# NoteA 12.5 13.0 Blue DefaultNoteA
# NoteA 13.0 13.5 DefaultNoteA Blue
# NoteA 13.5 14.0 Blue DefaultNoteA
```

You can also nest repeat blocks (i.e: you can have repeat blocks inside other repeat blocks).

> [!NOTE]
> There is no upper limit to how deep nested repeat blocks can go, so long as the game can still load triggers and as long as you remember to close all loops with the `EndRepeat` instruction.

Example:
```
Repeat 3 interval 2.0
Repeat 2 interval 0.25
Instant NoteA 1.0 #ff0000
Instant NoteA 1.125 #0000ff
EndRepeat
EndRepeat

# The repeats above are equivalent to doing:
# Instant NoteA 1.0 #ff0000
# Instant NoteA 1.125 #ff0000
# Instant NoteA 1.25 #ff0000
# Instant NoteA 1.375 #ff0000

# Instant NoteA 3.0 #ff0000
# Instant NoteA 3.125 #ff0000
# Instant NoteA 3.25 #ff0000
# Instant NoteA 3.375 #ff0000

# Instant NoteA 5.0 #ff0000
# Instant NoteA 5.125 #ff0000
# Instant NoteA 5.25 #ff0000
# Instant NoteA 5.375 #ff0000
```

> [!IMPORTANT]
> It is recommended to use a VERY ACCURATE time interval for maximum effectiveness. This means you will have to calculate the interval yourself.
