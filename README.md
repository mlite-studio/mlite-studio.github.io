# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2). To look only: a project's `.zip`, also one that Modelio exported, or an mlite exchange file (`.json`).
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save.

## Did you save with 0.11 or earlier? Please check

Two faults of the published versions; we tried 0.10 and 0.11. This version has neither. Keep your copy or your Git history.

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

## New in 0.12

- **A save can always be finished.** If it stops, save again: the files are then as if it had not stopped, also after you closed the page and opened the project again in the same browser.
- **Undo works behind a save.** Undo what you saved and save again: the files are as they were before, byte for byte.
- **Send the whole project as one `.zip`.** **More**, then **Export project as .zip...** Modelio imports it. The app opens such files too, also those that Modelio exported and on a phone, to look at.
- **Share as a page.** **More**, then **Share as a page...**: one file that shows your model in any browser, with the tours you choose. The whole model is in it: the window says so first.
  There are no new `.mlite` files any more; the ones you have still open.
- **A clean start.** A new project has no ArchiMate part until you want one. **New ArchiMate view** makes the first view in one step. The tree leaves out empty ArchiMate folders, and a line says how many.
- **A package grows** with a box you drag to its edge, drop into it from the tree, or give a longer name.
- **A deletion says all it takes**, at the bottom and in **What will be saved**: also links that this app does not show.
- **One refused deletion no longer holds back the others.** The line at the bottom names what is at fault. A change that no save could write is refused at once.
- **More deletions and names can be saved:** a partition beside others, a viewpoint with its views, another name for a viewpoint's diagram.
- **Small things:** after a search, a click on the diagram gives it the keys. In a narrow window the tree and the properties take turns, so the diagram keeps its room. The line at the bottom names the folder you opened.
  A document leaves out empty diagrams, and says how many.

New in 0.11: compare two versions, what is linked to an element, types, SysML's inner diagrams from nothing, your own kinds of diagram, the user guide on the web.

**Do you send exchange files (`.json`)?** They go both ways between 0.11 and this version. App 0.10 and the command line 0.3.0 open them too. If you moved the text of an item flow, they leave its new place out and say so in one line.
App 0.9 and the command line 0.2.0 do not open most files: they are too old. A project's `.zip` opens in 0.12 and later: for an older app, unzip it and open the folder.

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
- BPMN: lanes cannot be moved or resized; call activities, signals, errors, data stores and notes are made in Modelio.
- SysML: package and requirement diagrams and units are made in Modelio.
- BPMN elements, ports and parts are not moved in the tree.

**The user guide**, one short page for each job, for the app and the command line: <https://mlite-studio.github.io/guide/>

**The command line**, for scripts and AI agents: `mlite` reads, checks and draws Modelio projects, for macOS,
Windows and (with Node) everything else. **Download it: <https://mlite-studio.github.io/cli/>**

This is a **preview**: an independent experiment, not a Modelio product. The app's terms: [LICENSE.txt](LICENSE.txt).
Third-party software in the app: [NOTICES.txt](NOTICES.txt).

This repository holds only the built app, the user guide (`guide/`) and the command line's page (`cli/`); the command line's downloads are
its releases. All are published from mlite's releases; do not edit it by hand, as the next release overwrites it.
