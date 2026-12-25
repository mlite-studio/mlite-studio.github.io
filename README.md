# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2), or an mlite exchange file (`.json`).
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save.

## New in 0.9

- **Every tool tells what it does.** Rest the pointer on a tool of the palette: a small box shows its name, what it makes and
  how to use it. It also comes with the Tab key, and with a long press on a tablet. While you hold a tool, how to use it stands at the bottom of
  the window.
- **Free drawings on every kind of diagram you can edit**: rectangles, ellipses, texts, formatted texts, images and lines, to point at something or to
  frame a part of the diagram. They are the last group of the palette, *Free drawing*, named *Drawings* or
  *Annotations* on some diagrams; a SysML diagram has four of the six.
- **An ArchiMate part for a project that has none.** Right-click the project at the top of the tree: **Sub-projects**, then **ArchiMate sub-project**.
  It comes with a model, its folders and a viewpoint, as Modelio makes it. Right-click it to add another model or viewpoint.

New in 0.8: a real Modelio project started in the app, **Save as...**, guided tours made and presented in the app, class diagrams
edited with 48 of Modelio's 55 tools, the ArchiMate palette by layer, and bends that stay in Modelio.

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
