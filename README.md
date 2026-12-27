# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2), or an mlite exchange file (`.json`).
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save.

## Did you change a project with 0.10 or earlier? Please check

Three faults of the published versions. This version has none of them. Check **before** you save the project in Modelio, and keep your copy or your Git history.

- **You copied a class that has associations.** The copy lists the associations of the first class as its own. Modelio may give them to the copy, and the first class loses them.
  *How to see it:* open the project here. The checks at the bottom right name the class (`CHK-25`). *How to put it right:* click **Take it out here** beside the warning, then save. When the
  files do not say which class is the right one, both are named: click it at the class that should **not** have the association.
- **0.10: you copied a sequence diagram, and before you saved you hid or deleted something on the copy, or added a lifeline.** The copy lost its messages, and the bars on its lifelines. The first diagram is not touched.
  *How to see it:* no check names it. Look at each copied sequence diagram. *How to put it right:* delete the copy in the tree, copy the first one again, repeat your change and save.
- **A save stopped half way**, for example on a full disk, and the next one said *Nothing to save*. Modelio may go on showing the model as it was.
  *How to see it:* Modelio does not show a change that you see here. *How to put it right:* make any small change in this version and save. Modelio then reads the files again.

## New in 0.11

- **Compare two versions of a model.** **More**, then **Compare with...**: a list in words, and each changed diagram before and after, with a frame round what changed.
- **What is linked to this?** Right-click an element: on the left what it needs, on the right what a change in it hits, each with the reason. In 0.10 you saw only the right side.
- **Give things a type.** Click an example object, a part, a port or a value: **Type** is on the right, just under the name. Type a few letters and choose.
- **Internal block and parametric diagrams, from nothing.** An empty diagram says the first steps. **Part**, **Port**, **Constraint** and **Value** offer what there is, or make a new one. **Item Flow** goes from port to port and draws the connector too.
- **Each tool says what it can be put on.** Rest the mouse on it. With the tool in hand, the places that fit light up.
- **Tidy works on diagrams with ports.** What gives stands on the left, what takes on the right, and each port turns to what it is joined to.
- **Drag the text of an item flow** where you want it. **Put labels back**, in the menu of a line, undoes that later.
- **Your own kind of diagram**, with its own name, icon and tools: right-click a profile in the tree, then **New kind of diagram...**
- **Saving is safer.** A save that stopped half way is finished by the next one, also after you closed the page. The app looks at each file again just before it writes it, so it does not write over the work of
  another program. Two tabs with the same project save one after the other.
- **The user guide is on the web**, one short page for each job: in the menu **More**, or at <https://mlite-studio.github.io/guide/>.

New in 0.10: a list of what will be saved, unsaved work comes back, several boxes at once, a better search, a document of your model, stereotypes of your own.

**Do you send exchange files (`.json`)?** App 0.10 and the command line 0.3.0 open the files of this version. If you moved the text of an item flow, they leave its new place out and say so in one line. App 0.9 and the command line
0.2.0 do not open most files: they are too old. Project folders and `.mlite` files are not concerned.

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
