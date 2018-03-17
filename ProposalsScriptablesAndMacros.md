# Proposed Changes for Scriptables and Macros in Audacity #

Date: 17/03/2018

## 1. Introduction
The old chain feature from former versions has been extended by a vast amount (Thanks to James and Steve).
It will from now on be referred to as "Macros".

Several new commands have been added that were  formerly not available  through  the menus. 
They can be found under Extras -> Scriptables.

Here are my view points on those, admittedly biased through  a VI perspective.

The biggest problem is that the set of selectable options in some dialogs is far too big.  
Visually impaired users have to tab through all the checkboxes in order to see what is activated. 
## 2. Scriptables
[Current alpha manual entry](https://alphamanual.audacityteam.org/man/Extra_Menu:_Scriptables)
### 2.1 Select
(Number of items in dialog: 26, needs 18 tabs for navigation)

A vital command that is used to define what will be available for the next macro steps.

The label "Selection" is used throughout Audacity in a rather vague fashion.

As I see it, there are three dimensions that define a selection:

* X-Axis  
  Time expansion (e.g. Select menu -> Region).  
  Multiple regions not supported.
* Y-Axis  
  Choice of affected tracks (e.g. Select menu -> Tracks).  
  Multiple, non-adjacent selections supported.
* Z-Axis  
  Frequency spectrum (e.g. Select menu -> Spectral).  
  Single frequency range supported.  

These dimensions are currently in one dialog combined despite their different properties and options. 
It would be by far clearer if those aspects were separated. 
What's more, the selection options could be individualized and extended.
Note: this does not necessarily imply that three different dialogs should be created. 
The issue could also be solved with three pages/tabs.

The settings on the currently selected tab would exclusively be applied on OK. 
An additional "Apply" button would furthermore allow to keep the dialog open and to switch to the other tabs afterwards.
Hence the following proposal:

#### Select Region  
  The current dialog does already support the essential options.  
  The relative selection possibilities are fascinating.  
  There's a gap though, selecting relative to tracks.  
  For instance, "Fade ends" will assume the same time range for all tracks when applied to projects.  
  However, with files it will act differently because each track is it's own project, so to say.  
  It would therefore be nice to have a check box that forces recalculation of the time region for individual   tracks.  

----

#### Select Tracks  
  The first control should be the mode:  
  1. By Index:  
    Spin controls for first and last. It should also be possible to define the last as the true last track at the bottom.  
  2. By Name:  
    Multiple choice combo with "Equals", "Contains" and "Contains Not" plus an edit box.  
    It would thus be possible (in two steps) to select all tracks with "guitar" in name but to exclude those with "bass".  
  3. By Property:  
    Multiple choice combo with a property such as "Muted", "Stereo", "16-bit" etc.  
  4. By Type:  
    Meant is here "Audio Tracks", "Note/MIDI Tracks" and "Label Tracks".  
    This option can currently be neglected  since the properties needed are not yet settable.  
    For example: Font size and styles for label tracks or velocity, channel assignment, tempo etc for note tracks.	

---

#### Select Spectral  
  Does naturally support low and high frequency.  
  However, there are also frequency peaks available in Audacity (Select -> Spectral -> Next Higher/Lower Peak Frequency) 
  It would therefore be good if those were selectable too (actually the troughs not the peaks).
  This is presumably not achievable for 2.3.0 but at least a "Mode" key should be added to the command in order to make it available 
  in a future version and to prepare  for backwards compatibility.  

----

The proposed separation has naturally consequences for the underlying command(s).
However, I think it would be worthwhile to implement a framework that can expand in future without breaking existing macros.

I leave it to the developers to decide if they want three commands 
like  
"SelectRegion: ..."  
or one with an additional keyword, for instance  
'Select: Type="Tracks" Mode="Name" Contains="Drum"'

---

### 2.2 GetInfo
(7 items, needs 5 tabs for a cycle) 
Note: This scriptable  produces textual output but the modeless dialog that appears is hidden for VI users, 
you have to press alt+F6 in order to focus on it.
This is true for all entries of this kind (Help, Message).  
There is some discussion ongoing about localization of the output. 
However, this is actually just a tool for developers.  
Nevertheless, the output could be piped and therefore used in combination with the "Message" command.
For this to work, one should be able to filter the output, i.e. additional combo boxes could dynamically be created according to the other choices.

### 2.3 Help
(5 items, needs 4 tabs for a cycle) 
This is not very far developed. It presents currently an edit box where the command has to be entered.  
In future, this might be replaced by a combo box or by an edit box with auto suggestions (comparable to the Windows settings dialog)  
The format is always JSON. LISP and brief can't be selected.  
The output has always an empty line at the beginning, should be removed.

### 2.4 Import
(5 items, needs 4 tabs for a cycle) 
### 2.5 Export
(6 items, needs 5 tabs for a cycle) 
### 2.6 Open Project 
(6 items, needs 5 tabs for a cycle) 
### 2.7 Save Project
(7 items, needs 6 tabs for a cycle) 
### 2.8 Message 
(5 items, needs 4 tabs for a cycle)  
Echos your message back at you...
What should be added:  
* Source (text, piped output from previous command)  
* Target (output window, Audacity log, file (append), TrackPanelAx::MessageForScreenReader. i.e. temporarily renaming track name)

### 2.9 Screenshot (short format)...

### 2.10 Move Mouse...

### 2.11 Compare Audio...

### 2.12 Get Preference... 

### 2.13 Set Preference... 

### 2.14 Set Clip

### 2.15 Set Envelope...

### 2.16 Set Label

### 2.17 Set Project

### 2.18 Set Track
(47 items, 36 taps needed for one cycle)  
This entry should actually be called "Set Track Properties"  
18 keys are currently available (see below).
Some are missing, such as:

* Sample Rate
* Sample Format
* Orientation (Left/Center/Right)
* Font (Label Tracks)
* Time Track properties (range, linear scale etc.)
* Note track properties (octave up/down, velocity, MIDI Channel)

This is nice to have but intimidating as a single dialog.

What can be done?
There's of course the same approach possible as for the Select dialog, i.e. arranging the properties in tabs. 
The visual properties should be separated from general ones that have an impact on the audio itself.

At the beginning, there's "Index".
This is not necessary, we have the select command that can be used to select a specific track.
The "Focused" property does not really fit into this context.  
The question is what one wants to achieve with changing the focus. Examples:

* move focus relatively 
* Create fake "Group" commands (by skipping tracks)
* Moving focused tracks around
* Deselect all but the focused track
* Other...

key:"Track", type:"int", default:"unchanged",
key:"Channel", type:"int", default:"unchanged",
key:"Name", type:"string", default:"unchanged",
key:"Pan", type:"double", default:"unchanged",
key:"Gain", type:"double", default:"unchanged",
key:"Height", type:"int", default:"unchanged",
key:"Display", type:"enum", default:"unchanged", enum:
  [ "Waveform", "Spectrogram" ],
key:"Scale", type:"enum", default:"unchanged", enum:
  [ "Linear", "dB" ],
key:"Color", type:"enum", default:"unchanged", enum:
  [ "Color0", "Color1", "Color2", "Color3" ],
key:"SpecPrefs", type:"bool", default:"unchanged",
key:"VZoom", type:"enum", default:"unchanged", enum:
  [ "Reset", "Times2", "HalfWave" ],
key:"SpectralSel", type:"bool", default:"unchanged",
key:"GrayScale", type:"bool", default:"unchanged",
key:"Selected", type:"bool", default:"unchanged",
key:"Focused", type:"bool", default:"unchanged",
key:"Solo", type:"bool", default:"unchanged",
key:"Mute", type:"bool", default:"unchanged" ], 
