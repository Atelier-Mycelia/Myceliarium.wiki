# Getting Started

This page covers what you need to install Myceliarium and the concepts behind it. For an overview, see [[Home]].

## Requirements

### For All Users
Unity Version: 2022.3 LTS or later
TextMeshPro 3.0.6 or later installed in Package Manager

### For Designers
At least some knowledge with setting up layouts and styling in uss, uxml, and UI Builder.

### For Coders
A solid foundation on using Unity with C#. If you are not sure if you have such, we at Atelier Mycelia recommend going through at least one of the following:
- GameDevTV's Complete Unity 3D Developer Course
  - The 2D version works just as well
- Zenva Academy's Unity Associate Programmer Certification Pathway

Doing so should put you in a comfortable position to get a lot of value out of Myceliarium. 

## Installation

First, make sure to install the Atelier Mycelia Common Lib through the instructions here: https://github.com/Atelier-Mycelia/CommonLib
Now do the same as with the Common Lib, except this is the git link you use:

```
https://github.com/Atelier-Mycelia/Myceliarium.git?path=/Assets/Myceliarium
```

Note: outside its own repo, Myceliarium is **not** meant to be installed as something copy-pasted to your Assets folder. It's UPM only. 

## Connecting To Your Codebase
Myceliarium is set up with an Assembly Definition. This means that if you want some part of your codebase to be able to use Myceliarium, you'll need said part set up under an Assembly Definition too. If you don't know how to do that, take a look [here](https://embrace.io/blog/getting-started-with-assembly-definitions-in-unity/).

After you've made your AD, make sure it references the following:
- AtMycelia.Common.Core
- AtMycelia.Common.Editor
- AtMycelia.Myceliarium.Editor

Why reference the common lib? It has a fair bit of utility code you might want to use.

## Core Concepts

| Concept | What it is |
| --- | --- |
| **Control panel** | An editor window (derived from `ControlPanel`) that hosts the sidebar and subwindows. Myceliarium ships `AtMyceliaControlPanel`; you can define your own. |
| **Entry** | A `ControlPanelEntry` owns one tab, one subwindow and (optionally) a tree of subentries. |
| **Tab / Subwindow** | The sidebar button and the content area shown when said button is selected. |
| **Loader / Saver** | Classes you write to load an entry's data when appropriate and save it when a save is requested. Myceliarium does not do this for you, but provides base classes (such as `ControlPanelEntryLoader` and `ControlPanelEntrySaver`) to smooth the process. |
| **Signals** | `ControlPanelSignals` is a static event bus (save requests, close requests, tab clicks) that decouples entries from panels. |

Saving, loading and tracking unsaved edits are your responsibility. Myceliarium supplies the structure and some helper superclasses, but not the logic for your data.

## Entry-Discovery

No need to get them found by hand. On editor load (and after every assembly reload) Myceliarium scans for all `IControlPanelEntry` types and attaches each one to every control panel it is compatible with. A panel declares which entries, loaders and savers belong to it through marker interfaces (for example `IAtMyceliaControlPanelEntry`). That is how several panels can coexist without stepping on each others' toes.

## Entry Lifecycle

1. `Init()`
2. `PrepareLeftSidebarTab`, `PrepareSubentries`, `PrepareSubwindow`, `PrepareLoader`
3. `Select()`
4. `HandleLoading()` (through the entry's loader)
5. `OnLoadingDone()` shows the subwindow

Subentries are declared by overriding `CreateSubentries()`, which runs once. The instances are reused for the entry's lifetime. Each concrete entry type may appear only once across the whole tree.
