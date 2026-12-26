# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2), or an mlite exchange file (`.json`).
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save.

## New in 0.10

- **See what will be saved.** Click the number beside the floppy disk: a list says in plain words what is different, and which files Save writes. Click a
  line to go there.
- **Unsaved work comes back.** You closed the page too early? Open the project again, and the app offers your changes. Your last projects are on the first
  page. All of it stays in your browser; **Keep nothing in this browser**, in the menu **More**, removes it.
- **Several boxes at once.** Drag a frame round them, or hold Ctrl (Cmd on a Mac) and click. Then move, align, space, resize, tidy, hide or delete them together, with one undo.
- **Draw on from a box.** Pull a line from its blue handle, to another box or to an empty place, where the next box is made. Or press N.
- **A better search** (Ctrl+K): the best names first, small typing mistakes forgiven, notes searched too. It takes you to the thing on its diagram.
- **What does a change hit?** Right-click an element: a picture shows what needs a look when you change it, and why.
- **A document of your model**: **More**, then **Document...**. One page with every description, table and diagram, to read, send or print.
- **Stereotypes**: put one on a box or a line, take it off, or make your own, with properties and an icon, in the tree under **LocalModule**.

New in 0.9: a tooltip on every tool, free drawings on every diagram you can edit, an ArchiMate part for an older project.

**Do you send exchange files (`.json`)?** App 0.9 and the command line 0.2.0 do not open most files saved by this version (they say
``unknown field `mentions` ``). Take the new app and the new command line together. Project folders and `.mlite` files are not concerned.

### Mended in 0.10

Some edits stopped every save in 0.9, with the words *read back before it was put in place*. Nothing wrong was written into your project.

- **A new name for a transition, a control or object flow, an include or an extend.** Modelio's diagrams do not show such a name unless a style asks for it, so the app does not offer it any more.
- **A new size for an actor, or for a box drawn as a picture.** It is saved now.
- **Some rarer ones**, such as a line's name put back in its place, or a process step dragged above the page. They are saved now.

Are you stuck in 0.9? Undo that edit, then save.

An action with an input pin could also open in Modelio further to the right, or cut off. It stands where you put it now. For an older one, move it a little
in this version, then save.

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
