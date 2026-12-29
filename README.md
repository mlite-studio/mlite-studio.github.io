# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

The same inside VS Code: [mlite for VS Code](https://mlite-studio.github.io/vscode/). In a terminal: [the command line](https://mlite-studio.github.io/cli/).
A model to try them on: [Santa's workshop](https://mlite-studio.github.io/cli/#example). How to use each: [the user guide](https://mlite-studio.github.io/guide/).

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2). To look only: a project's `.zip`, also one that Modelio exported, or an mlite exchange file (`.json`).
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save.

## Did you change a project with 0.12 or earlier? Please check

Older versions do not know some things that Modelio can make, and two edits beside such things leave the project wrong, without a word. We tried 0.12. This version has neither fault. Keep your copy or your Git history.

- **You deleted a lane of a BPMN process that held a transaction, an ad hoc sub-process, a call activity, a business rule task or a data store.** The other steps of that lane belong to the lane beside it now; these belong to none. So do the rarer complex gateway, data input and data output.
  *How to see it:* the picture shows nothing, and no check names it. Look at the steps that stood in the deleted lane. *How to put it right:* drag each step into its lane in this version, and save. A data store, a complex gateway, a data input or output: put it into its lane in Modelio.
- **You added a message to a sequence diagram, above a state invariant or a gate.** All that comes later moves down, but these two stayed at their old height. So a state can stand before a message that it came after.
  *How to see it:* no check names it. Look at your sequence diagrams that have a state invariant or a gate. *How to put it right:* drag it down to its place in this version, and save.

Very rare: you copied a lifeline whose part decomposition has a document attached. Both then have the one document, and Modelio may take it from the first. Delete the copy, save, and copy again.

Only drawn otherwise: you added an attribute or an operation to a class whose lines were chosen by hand in Modelio. It is in the model, but its box in Modelio does not list it. Or you moved a literal to another enumeration: the box of the old one still shows it too.

### Did you save with 0.11 or earlier? Please check

Two faults of the published versions; we tried 0.10 and 0.11. Later versions have neither. Keep your copy or your Git history.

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

## New in 0.13

- **SysML v2.** Right-click the project's name in the tree, then **Add a SysML v2 part**: a model kept as text in your project, drawn in two views that you can change. [How, with a film and an example](https://mlite-studio.github.io/guide/app-sysmlv2.html).
  Modelio does not show this part, and leaves it as it is. The app holds the language's standard library, made by the OMG's working group, under the Eclipse Public License 2.0: [NOTICES.txt](NOTICES.txt).
- **More of BPMN.** Tools for a transaction, an ad hoc sub-process, a call activity and a business rule task. You choose what a call activity or a service task calls. [How](https://mlite-studio.github.io/guide/app-bpmn.html).
- **More of sequence diagrams.** Tools for a state invariant, a gate where a message comes in or goes out, and a part decomposition: another diagram that shows the inside of a lifeline. [How](https://mlite-studio.github.io/guide/app-sequence.html).
- **Texts on arrows.** Drag the guard and the weight of an activity's arrow, the condition of a BPMN arrow, the name of a message between pools. An activity's arrow can have a name of its own.
- **Closer to what Modelio draws.** Boxes without a size of their own, and notes, are as wide as Modelio makes them on a Mac. Lines and attributes that were chosen by hand in Modelio stay chosen.
  What Modelio adds to a box by itself shows here too: the pins of an action, the entry and exit points of a state, the roles in a collaboration.
  Small boxes cut long names as Modelio does. «satisfy» and «verify» lines show on every kind of diagram.
- **Your own stereotypes.** Objects show their values, and tagged values have their names.
- **About mlite studio**, in the menu with three dots, says which version you have.

Beside the app: [mlite for VS Code](https://mlite-studio.github.io/vscode/) and [Santa's workshop](https://mlite-studio.github.io/cli/#example), a model to try, are there to download. The VS Code one has no SysML v2.

**Do you send exchange files (`.json`)?** Files of 0.12 open here. A file from here opens in 0.12 too, and 0.12 says in one line what it leaves out, such as a guard that was moved, or tagged values. But if the model has one of the new kinds
(a state invariant, a gate, a part decomposition, or one of the four BPMN steps), 0.12 refuses the file and says that it needs a newer version. App 0.9 and the command line 0.2.0 do not open most files: they are too old.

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
- BPMN: lanes cannot be moved or resized; signals, errors, data stores and notes are made in Modelio.
- SysML v2: the text is not typed in the app; actions and states have no diagram; a shared page, a tour and VS Code do not show it.
- SysML: package and requirement diagrams and units are made in Modelio.
- BPMN elements, ports and parts are not moved in the tree.

**The user guide**, one short page for each job, for the app and the command line: <https://mlite-studio.github.io/guide/>

**The command line**, for scripts and AI agents: `mlite` reads, checks and draws Modelio projects, for macOS,
Windows and (with Node) everything else. **Download it: <https://mlite-studio.github.io/cli/>**

This is a **preview**: an independent experiment, not a Modelio product. The app's terms: [LICENSE.txt](LICENSE.txt).
Third-party software in the app: [NOTICES.txt](NOTICES.txt).

This repository holds only the built app, the user guide (`guide/`) and the command line's page (`cli/`); the command line's downloads are
its releases. All are published from mlite's releases; do not edit it by hand, as the next release overwrites it.
