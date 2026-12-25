# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2), or an mlite exchange file (`.json`).
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save.

## New in 0.8

- **Start a real Modelio project.** *More*, then **New project...**: it has a UML model, an ArchiMate model and a profile of your own, as
  Modelio makes them. The first save asks for an empty folder. **Save as...** writes a copy of the project you opened, with your changes, into another
  empty folder; the first one is not touched. Both need Chrome or Edge. When Save is grey, it now says why.
- **Guided tours, made and presented in the app.** Click a box, choose **Tours**, then **New tour**, and type what somebody should
  know about it; go on with the next box. Saving keeps the tour as a small file beside your project; the model is not
  touched. **Present** (or the key P) fills the screen with the diagram and your words; the arrow keys go on, Escape ends it.
  Without a tour it shows the diagrams of a package one after the other.
- **Class diagrams are edited, not only shown**: the palette has 48 of Modelio's 55 tools, with Modelio's names and order: signals,
  abstractions, imports, association classes, associations between three classes and more, templates, objects,
  collaborations, and the interfaces of a port.
- **Constraints, documents and links to a related diagram** on every UML diagram; a double click on such a link opens the diagram.
- **The ArchiMate palette is grouped by layer**, and each group folds.
- **A line you bend stays bent in Modelio**, also on a diagram that sets its lines to straight.
- Right-angled lines, long pool names and overlapping boxes are drawn as Modelio draws them.
- Types are found among all types of a large model.

### Did you change a project with 0.7 or earlier? Please check

Do this **before** you save the project in Modelio, and keep your copy or your Git history.

- **0.7 and earlier: lines you bent.** On a diagram that sets its lines to straight, mostly use case diagrams, Modelio draws them
  straight, and its next save drops the bends. Bend such a line again in 0.8, then save.
- **0.6 and earlier: a «satisfy» line on an ArchiMate view.** If you dragged one onto a view, Modelio stops reading the view there,
  and loses every line after it when it saves. Open the project in 0.8: the checks at the bottom right name each such view
  (`CHK-21`). Move a box of that view a little, then save. Lines that Modelio has already lost do not come back.
- **0.6: a class moved to another package, in a project with objects.** Objects that stayed in the old package lost their
  class. Look at them, and give them their class again in Modelio, or take the file back from Git.
- **0.6 and earlier: a project of Modelio 5.4.** Modelio may not find what you added. Take the project back from your copy or from Git.
- **0.5: sequence frames with two or more parts.** Look for `CHK-18`, and click **Put them in order** beside the warning.

### Not there yet

- Class diagrams: an information flow on an association's line.
- BPMN: lanes cannot be moved or resized; call activities, signals, errors, data stores and notes are made in Modelio.
- SysML: package and requirement diagrams and units are made in Modelio.
- BPMN elements, ports and parts are not moved in the tree.

**The command line**, for scripts and AI agents: `mlite` reads, checks and draws Modelio projects, for macOS,
Windows and (with Node) everything else. **Download it: <https://mlite-studio.github.io/cli/>**

This is a **preview**: an independent experiment, not a Modelio product. The app's terms: [LICENSE.txt](LICENSE.txt).
Third-party software in the app: [NOTICES.txt](NOTICES.txt).

This repository holds only the built app and the command line's page (`cli/`); the command line's downloads are
its releases. Both are published from mlite's releases; do not edit it by hand, as the next release overwrites it.
