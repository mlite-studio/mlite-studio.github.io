# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2), or an mlite exchange file (`.json`).
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save.

## New in 0.6

- **BPMN**: processes with tasks, events, gateways, lanes and sub-processes; collaborations with pools and messages.
- **SysML**: block definition, internal block and parametric diagrams.
- **Move and copy in the tree**: cut, copy, paste and drag elements and whole packages with their diagrams, also from one
  fragment of a project to another.
- Collaborations and composite structure diagrams are shown.
- **On a phone**: read a model, one thing at a time. Nothing is edited there.

### Did you save sequence diagrams with 0.5? Please check them

If you drew a frame with two or more parts in 0.5 (for example `alt` with `[else]`), Modelio may show the parts in the
wrong order. To repair it, open the project in 0.6: the checks at the bottom right name each such frame (`CHK-18`). Look at the
frame in the app. If it is right there, click **Put them in order** beside the warning, then save. Only the order of the parts
changes, and Undo takes it back. The command line is not concerned: its published versions cannot make such frames.

### Not there yet

- BPMN: lanes cannot be moved or resized; call activities, signals, errors, data stores and notes are made in Modelio.
- SysML: package and requirement diagrams and units are made in Modelio.
- BPMN elements, ports and parts are not moved in the tree.

**The command line**, for scripts and AI agents: `mlite` reads, checks and draws Modelio projects, for macOS,
Windows and (with Node) everything else. **Download it: <https://mlite-studio.github.io/cli/>**

This is a **preview**: an independent experiment, not a Modelio product. The app's terms: [LICENSE.txt](LICENSE.txt).
Third-party software in the app: [NOTICES.txt](NOTICES.txt).

This repository holds only the built app and the command line's page (`cli/`); the command line's downloads are
its releases. Both are published from mlite's releases; do not edit it by hand, as the next release overwrites it.
