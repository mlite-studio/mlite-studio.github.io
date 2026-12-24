# mlite studio · preview

Open a Modelio project in your browser, without Modelio: read its diagrams, change them, check the model, and save your
changes back into the project. **Open it: <https://mlite-studio.github.io>**

- Runs entirely in your browser: no server, no account, nothing is uploaded.
- Opens a Modelio project folder (Open Source 6.2), or an mlite exchange file (`.json`).
- Saving back into the project folder works in Chrome and Edge.

Work on a copy of your project or in a Git clone, and look at your diagrams in Modelio after a first save.

## New in 0.7

- **Class diagrams are shown whole**: abstractions, realizations, imports, information flows, signals, associations between
  three classes and more, association classes, templates, objects, constraints and documents. These new kinds are shown,
  not edited.
- **ArchiMate has all its elements**: 27 kinds were missing, for example application service, node and capability. You can
  read, draw and add them.
- **Your project is safer**: before a save counts, the app reads the changed files again and compares them with your model.
  If something differs, nothing is written, and the app says which file and element.
- The app saves only into projects of Modelio 6.2. Projects of other versions are opened for reading.
- Links that Modelio does not allow are refused, with the reason.
- Names on lines stand where Modelio puts them.

### Did you change a project with 0.6 or earlier? Please check three things

Do this **before** you save the project in Modelio, and keep your copy or your Git history.

- **A «satisfy» line on an ArchiMate view.** If you dragged one onto a view, Modelio stops reading the view there, and loses every
  line after it when it saves. Open the project in 0.7: the checks at the bottom right name each such view (`CHK-21`). Move
  a box of that view a little, then save. Lines that Modelio has already lost do not come back.
- **A class moved to another package, in 0.6, in a project with objects.** Objects that stayed in the old package lost their
  class. Look at them, and give them their class again in Modelio, or take the file back from Git.
- **A project of Modelio 5.4.** Modelio may not find what you added. Take the project back from your copy or from Git.

If you drew sequence frames with two or more parts in 0.5, look for `CHK-18` as well, and click **Put them in order** beside
the warning.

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
