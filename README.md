# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

The same inside VS Code: [mlite for VS Code](https://mlite-studio.github.io/vscode/). In a terminal: [the command line](https://mlite-studio.github.io/cli/).
A model to try them on: [Santa's workshop](https://mlite-studio.github.io/cli/#example). How to use each: [the user guide](https://mlite-studio.github.io/guide/).
Small models with a guided tour, open in your browser at once: [the examples](https://mlite-studio.github.io/examples/).

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2). To look only: a project's `.zip`, also one that Modelio exported. An mlite exchange file (`.json`) opens too; your changes to it go into a new file.
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save: [is my project safe?](https://mlite-studio.github.io/guide/safe.html)

How we tried this version: Modelio opened and saved 3,370 edits of every kind without losing meaning; 1,085 differences of drawing are known, 54 of them more than 50 pixels.
After one of these edits Modelio's own check reports two states with the same name, because a copied state keeps its name.

## Did you use 0.15 or earlier for a BPMN process with lanes? Please check

Two faults; we tried 0.13, 0.14 and 0.15, and all have both. This version has neither.

**A step was not saved.** You dragged a step to another lane and back to its own, where it then stood behind another step, and only then saved. The app said *1 changes not saved yet (element changed)*, with the name of the lane. It saved your other changes, but not this one, however often you tried.
**Nothing in your project is damaged, and there is nothing to look for.** With an older version: drag the step to the other lane, save, drag it back, and save again.
The command line 0.2.0 to 0.8.0 has the fault too, and there the whole save is refused.

**You deleted the set of the lanes inside a lane.** This is rare: only Modelio could make lanes inside a lane, and their set is the row without a name under the outer lane in the tree. The steps of those lanes are still in the model, but in no lane, and the save took them off the diagram with their arrows.
*How to see it:* the checks say *is shown on no diagram* of each step (`CHK-11`). *How to put it right:* go back to your copy, or with Git, to the state before that save. You have neither? The command line can put the steps back: [how](https://mlite-studio.github.io/cli/#known-faults). In this version the steps go to the lane round them.

## Did you delete the region of a state machine, with 0.15 or earlier? Please check

The region is the row without a name under the state machine in the tree, and it holds the states. The app let you delete it, and the states went with it. Modelio needs that region: its code reads it without asking whether it is there, so its model tree may show an error for this machine. We read that in Modelio's code and have not tried it.
We tried the app 0.15; the command line 0.1.1 to 0.8.0 has the fault too. In this version *Delete* is grey there: delete the states, or the state machine.
*How to see it:* the state machine has no such row any more; the command line 0.9.0 names it (`CHK-30`). *How to put it right:* the command line 0.9.0 gives it a new, empty region: [how](https://mlite-studio.github.io/cli/#known-faults). Or delete the state machine and make it again. To have the states back, go back to your copy, or with Git.

## Did you use 0.15 or earlier? Please check these too

- **You right-clicked a diagram in the tree and took *Delete element*, while an element was chosen.** The app deleted that element with its links, without a question, and the diagram stayed. The line at the bottom named what was deleted.
  *How to see it:* no check names it. **More**, then **Compare with...**, shows what your copy has and the project has not. *How to put it right:* take the files back from your copy, or with Git, or make the element again. This version deletes the diagram.
- **In the tree, you clicked one row, went to another with Tab, and pressed Delete or F2.** The key acted on the row clicked; Delete asked first, and named it. Now it acts on the row that has the keyboard.
- **SysML v2, 0.15: you changed the words at an arrow whose trigger ends in a digit,** such as `Alarm2 [enabled]` or `after 5 [enabled]`. The condition was lost: the text says `accept Alarm2 [enabled]` where it said `accept Alarm2 if enabled`. *How to put it right:* write the `if` into the text again. Or, for a name such as `Alarm2`, empty the words at the arrow in this version, and then type them again.
- **SysML v2, 0.15: you changed the words at an arrow that waits for a time with a unit behind a name,** such as `after delay [min]`. The unit became a condition: the text says `accept after delay if min`. The arrow looked right. *How to see it:* no check names it; look in `sysml/` for `accept after`, `at` or `when` with an `if` before a unit. *How to put it right:* write `after delay [min]` into the text again. A number with a unit, `after 5 [min]`, was not touched by this when only the unit changed.
- **SysML v2, 0.15: you brought back edits that were not saved, after somebody had changed the text's file.** *Type accepted*, *Type sent*, a deleted line or the words at an arrow could land on another element, without a word. *How to see it:* no check names it; compare the files in `sysml/` with your copy, or with Git. This version finds each by its names, or says that it cannot.
- **SysML v2, 0.14 and 0.15: you cleared the last value of an annotation,** such as `@Safety { level = 3; }`. `@Safety` went too. Now it stays, and the cross beside its name takes it off.
- **You gave a property of a stereotype another name.** Each element that had a value has it under both names now. Nothing is lost. But a later property with the old name starts with the old values. The command line 0.3.0 to 0.8.0 does it too. Had you changed a value and saved before you gave the new name, the app went on saying that a change is not saved yet *(no property definition)*: all was saved, and it ends when you open the project again.
  *How to see it:* no check names it. *How to put it right:* in this version, give the property its old name, save, give it its new name, and save again.
- **You pasted a name or a text from Word or PowerPoint, and the app said *not saved yet (character XML cannot hold)*.** An unseen character in it, mostly their line break, cannot stand in Modelio's files, and this edit stayed out of each save. Nothing is damaged. This version puts a new line or a space there, and says so.
- **Lanes** in SysML v2 no longer says that a saved project has changes.

**Saving, in very rare moments.** Found by reading the code; nobody has told us of one. The app up to 0.15 saved although the browser could not tell whether Modelio or another save was at work in the project, for example because the file that says so may not be read. It did not see that a file had changed when it was as long and as old as before. And when the browser wrote a file and then would not show it, the app stopped, and did not count that file as written. **Save as** that failed half way emptied the folder you had chosen, also of a file that another program had put there in that moment.
*How to see it:* no check names it. Do you miss a change that Modelio or somebody else made while the app was open? Look with Git, or in a copy. This version writes nothing when it cannot look, and compares what each file says before it writes over it.

## Did you use 0.14 or earlier? Please check

- **You moved a message of a sequence diagram up or down.** It did not move. The app drew it with a corner and said *Saved*, but the message kept its old place in the model. Modelio's own code says that it is drawn there, and straight. Nothing else in the project is wrong. We tried 0.13 and 0.14. mlite for VS Code 0.1.2 is made from 0.13 and does it too: do not drag a message there.
  *How to see it:* open your sequence diagrams here. Such a message is at its old height again. *How to put it right:* drag it to its place in this version, and save.
- **0.15: you typed what an action or a state of a SysML v2 text does.** A note inside those words is gone, and *Type sent*, emptied, took the values along. A double click on *exit ...* could change the entry action. The app said nothing: compare the files in `sysml/` with your copy.
- **0.13 and 0.14: you deleted a state of a SysML v2 text.** Was the line behind it a short transition, such as `accept Press then off;`? Such a line belongs to the state above it. So it stayed, and now leaves another state. The app said nothing.
  *How to see it:* click **States of ...** in the tree and look for an arrow that leaves the wrong state. *How to put it right:* delete the arrow, draw it from the right state, and save. This version asks before it takes such a line away with its state.

### Did a save stop with 0.13 or earlier? Please check

**A save of the app can stop between two files**, for example on a full disk or because the page was closed. Then the app said *Not saved*, or, when you opened the project again, *A save wrote some of them already*. **Up to 0.13, another browser, a colleague's app and the command line said nothing**:
if somebody saved there, half of the stopped save is still in the project. A new class can be in no package, or a new name in one file and not in another.

- *How to see it:* no check names it. You remember it. Have you a good copy? **More**, then **Compare with...**, shows what is other.
- *How to put it right:* **nobody has saved since?** Open the project here, in the browser that stopped, click **Bring them back**, then save. **Somebody has saved since?** Go back to your copy, or with Git, to the state before the stopped save, and make the changes again.

Since 0.14, every browser says that a save has stopped, and nothing else can save into the project until you settle it.

### Did you change a project with 0.12 or earlier? Please check

Older versions do not know some things that Modelio can make, and two edits beside such things leave the project wrong, without a word. We tried 0.12. Later versions have neither fault. Keep your copy or your Git history.

- **You deleted a lane of a BPMN process that held a transaction, an ad hoc sub-process, a call activity, a business rule task or a data store.** The other steps of that lane belong to the lane beside it now; these belong to none. So do the rarer complex gateway, data input and data output.
  *How to see it:* the picture shows nothing, and no check names it. Look at the steps that stood in the deleted lane. *How to put it right:* drag each step, and each data store, into its lane in this version, and save. A complex gateway, a data input or output: put it into its lane in Modelio.
- **You added a message to a sequence diagram, above a state invariant or a gate.** All that comes later moves down, but these two stayed at their old height. So a state can stand before a message that it came after.
  *How to see it:* no check names it. Look at your sequence diagrams that have a state invariant or a gate. *How to put it right:* drag it down to its place in this version, and save.

Very rare: you copied a lifeline whose part decomposition has a document attached. Both then have the one document, and Modelio may take it from the first. Delete the copy, save, and copy again.

Only drawn otherwise: you added an attribute or an operation to a class whose lines were chosen by hand in Modelio. It is in the model, but its box in Modelio does not list it. Or you moved a literal to another enumeration: the box of the old one still shows it too.

### Did you save with 0.11 or earlier? Please check

Two more faults; we tried 0.10 and 0.11. Later versions have neither. Keep your copy or your Git history.

- **A save stopped between two files**, for example on a full disk or because the page was closed, **and you saved again.** The app said *Saved*, but some files can keep what was there before: an old name, or a package that
  lists a class it no longer has, or does not list a new one. In our trial 159 of 408 such saves ended so.
  *How to see it:* the checks find hardly any of them, and the app may show nothing wrong. You remember it: the app said *Not saved* and how many files were written,
  or, when you opened the project again, *The last save of this project stopped before its end*.
  *How to put it right:* go back to your copy, or with Git, to the state before that save, and make the changes again in this version. You have neither? Give a renamed element another name, save, give it its right name and save.
  Delete a new element, save, and make it again.
- **You saved, then undid something that was in that save, then saved again.** We did this with 604 edits: with 50 a save was refused, and nothing written; with 350 the files came out other than they should.
  We looked at 67 such projects: 39 draw the same pictures as before. In the others a box stands in front of another one, or a line looks otherwise. In one, three ports lost their mark *conjugated*.
  *How to see it:* open the project, then **More**, **Compare with...**, and choose your copy from before the edit. *How to put it right:* take the files back from that copy, or from Git. A save that was refused: make the change by hand in this version, and save.

Very rare, 0.11: a file with a new element's name was in the folder already, and could not be looked at. The save failed and removed that file. Now it is refused, and names the file. *To put it right:* take the file back from Git.

Did you use 0.10 or earlier? Then read [the older faults](#did-you-change-a-project-with-010-or-earlier-please-check) too.

## New in 0.16

- **BPMN: lanes inside lanes.** Click **Lane**, then the middle of a lane, to make lanes in it. Drag a lane's lower right corner to give it another size, and drag it by its name to put it before or after another. Drop it on the middle of another lane, and it goes into that one. Delete a lane, and its steps stay. **Tidy** places such a process too.
  [How, with a film](https://mlite-studio.github.io/guide/app-bpmn.html).
- **BPMN: Tidy leads an arrow the short way,** and no longer far round the others only to cross fewer of them.
- **SysML v2: say who does a step with the mouse.** With **Lanes** on, drag a step to the lane of another part. Or click the step and choose at *Performed by*. mlite writes it into the text.
- **SysML v2: loops, conditions and values.** **While**, **For**, **If** and **Assign** are new in the palette of a diagram of steps. [How, with films](https://mlite-studio.github.io/guide/app-sysmlv2-behaviour.html).
- **SysML v2: each tool has an icon of its own,** and an edit of a very large text no longer takes many seconds.
- **From SysML to SysML v2, now with UML components.** Tick **UML components too** in **SysML v2 text from SysML v1...**. Components, their ports, parts and interfaces, and the diagrams that show them come along. Operations and behaviour (states, activities, sequences) are not in it. The app says first what is left out.
  [How](https://mlite-studio.github.io/guide/app-sysml.html#take-it-over-to-sysml-v2).
- **Plain words.** The app asks *Delete lane "Electrician"?* where it asked *Delete BpmnLane "Electrician"?*, and says it so in titles, menus and lists too. Some refusals still have the inner names.
- **Nearer to Modelio's pictures.** A box has room for the icon of its stereotype. The colour of a node in a deployment diagram, and the widths of components on ArchiMate views and of information items, are as in Modelio.
- **A box too small for its content hides what does not fit,** as Modelio does: a lane, a pool, a package, a collaboration. The line under the diagram names what is hidden. Nothing is lost: make the box larger and it is there again. Earlier versions drew it outside the box.
- **A refused link leaves nothing behind.** Earlier, with **Generalization/Realization** clicked twice on one class, the app said no but kept a link that you did not see and that it could not save. And a refused link from a SysML v2 element to an attribute emptied **Redo**. Neither did harm in your project's files.
- **Examples,** in the menu with three dots, opens a page of models with a guided tour, to look at or to download.

**Do you send exchange files (`.json`)?** They go both ways between 0.15 and this version. A file with a BPMN data store needs 0.15 or later, and 0.14 says so. They do not hold SysML v2 texts: for a project with links, send the `.zip`. App 0.12 refuses a file with a state invariant, a gate, a part decomposition, or a transaction, an ad hoc sub-process, a call activity or a business rule task.
App 0.9 and the command line 0.2.0 do not open most files: they are too old.

New in 0.15: what the things in a SysML v2 model do, in three more kinds of diagram: states, steps and messages ([more](https://mlite-studio.github.io/guide/app-sysmlv2-behaviour.html)); SysML written as SysML v2 text, one way; icons for your own SysML v2 keywords, and your own kinds of diagram ([more](https://mlite-studio.github.io/guide/app-sysmlv2-keywords.html));
SysML v2 in tours and in pages to send; its boxes stay where they are when you edit; Tidy draws a BPMN process from left to right, also one with lanes, and use cases and state machines as one reads them ([more](https://mlite-studio.github.io/guide/app-layout.html)); data stores, colours and the way to a called process in BPMN; a message of a sequence diagram moves up or down.

New in 0.14: links between SysML v2 and the rest of your model, with a table of what is linked, and **What is linked to this?** across both. Modelio does not know SysML v2, so the first link adds a profile `SysML v2` and a package `SysML v2 elements` to Modelio's model, with a class for each linked element ([more](https://mlite-studio.github.io/guide/app-sysmlv2.html#link-it-to-the-rest-of-the-model));
your own keywords in SysML v2; a save that stopped is said by everybody; Tidy is quick on a crowded diagram.

New in 0.13: SysML v2 as a part of your project, kept as text and drawn in two views; it holds the language's standard library, made by the OMG's working group, under the Eclipse Public License 2.0 ([NOTICES.txt](NOTICES.txt)); more of BPMN and of sequence diagrams;
texts on arrows that you can drag; boxes as wide as Modelio makes them on a Mac; the values of your own stereotypes; **About mlite studio**, which says your version.

New in 0.12: a save can always be finished; undo works behind a save; the whole project as one `.zip` for Modelio, which opens in 0.12 and later; a model shared as one page, and no new `.mlite` files; a new project without an ArchiMate part until you want one;
a package that grows with what you put in it; **What will be saved** names links that go with a deletion.

New in 0.11: compare two versions, what is linked to an element, types, SysML's inner diagrams from nothing, your own kinds of diagram, the user guide on the web.

### Did you put a constraint on a line with 0.11 or earlier? Please check

On the line of a dependency, a usage or a trace Modelio keeps no constraint: it does not show it, and loses it when it saves. *How to see it:* `mlite check` names each (`CHK-26`), or look at your class diagrams here.
*How to put it right:* write the rule in a note, delete the constraint and save. This version no longer puts a constraint there, and says so.

### Did you change a project with 0.10 or earlier? Please check

Check **before** you save the project in Modelio, and keep your copy or your Git history.

- **You copied a class that has associations.** The copy lists the associations of the first class as its own. Modelio may give them to the copy, and the first class loses them.
  *How to see it:* open the project here. The checks at the bottom right name the class (`CHK-25`). *How to put it right:* click **Take it out here** beside the warning, then save. When the
  files do not say which class is the right one, both are named: click it at the class that should **not** have the association.
- **0.10: you copied a sequence diagram, and before you saved you hid or deleted something on the copy, or added a lifeline.** The copy lost its messages, and the bars on its lifelines. The first diagram is not touched.
  *How to see it:* no check names it. Look at each copied sequence diagram. *How to put it right:* delete the copy in the tree, copy the first one again, repeat your change and save.
- **A save stopped half way**, for example on a full disk, and the next one said *Nothing to save*. Modelio may go on showing the model as it was.
  *How to see it:* Modelio does not show a change that you see here. *How to put it right:* make any small change in this version and save. Modelio then reads the files again.

### Did you use 0.9 or earlier?

An action with an input pin could open in Modelio further to the right, or cut off. Move it a little in this version, then save.

### Did you change a project with 0.7 or earlier? Please check

Do this **before** you save the project in Modelio, and keep your copy or your Git history.

- **0.7 and earlier: lines you bent.** On a diagram that sets its lines to straight, mostly use case diagrams, Modelio draws them
  straight, and its next save drops the bends. Bend such a line again in this version, then save.
- **0.6 and earlier: a «satisfy» line on an ArchiMate view.** If you dragged one onto a view, Modelio stops reading the view there,
  and loses every line after it when it saves. Open the project in this version: the checks at the bottom right name each such view
  (`CHK-21`). Move a box of that view a little, then save. Lines that Modelio has already lost do not come back.
- **0.6: a class moved to another package, in a project with objects.** Objects that stayed in the old package lost their
  class. Look at them, and give them their class again in Modelio, or take the file back from Git.
- **0.6 and earlier: a project of Modelio 5.4.** Modelio may not find what you added. Take the project back from your copy or from Git.
- **0.5: sequence frames with two or more parts.** Look for `CHK-18`, and click **Put them in order** beside the warning.

### Not there yet

- A few changes are still left out of a save: hiding or deleting some boxes that hold others, moving some components drawn with their parts round them.
  The line at the bottom names them, and the rest is saved.
- Class diagrams: an information flow on an association's line.
- BPMN: Tidy does not place a diagram with pools; signals, errors and notes are made in Modelio.
- SysML v2: the text is not typed in the app; interfaces and new keywords are written in the text.
- SysML: units are made in Modelio, package diagrams in Modelio or with the command line. A requirement is made on an ArchiMate view.
- BPMN elements, ports and parts are not moved in the tree.

**The user guide**, one short page for each job, for the app and the command line: <https://mlite-studio.github.io/guide/>

**The command line**, for scripts and AI agents: `mlite` reads, checks and draws Modelio projects, for macOS,
Windows and (with Node) everything else. **Download it: <https://mlite-studio.github.io/cli/>**

This is a **preview**: an independent experiment, not a Modelio product. The app's terms: [LICENSE.txt](LICENSE.txt).
Third-party software in the app: [NOTICES.txt](NOTICES.txt).

This repository holds only the built app, the user guide (`guide/`) and the command line's page (`cli/`); the command line's downloads are
its releases. All are published from mlite's releases; do not edit it by hand, as the next release overwrites it.
