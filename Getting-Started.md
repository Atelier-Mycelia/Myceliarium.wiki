# Getting Started

This page covers what you need to install Myceliarium and the concepts behind it. For an overview, see [[Home]].

## Requirements

| Requirement | Version |
| --- | --- |
| Unity | 2022.3 LTS or later |
| `com.unity.textmeshpro` | 3.0.6 |
| `com.ateliermycelia.commonlib` | 1.3.3 |

## Installation

Myceliarium is distributed as a UPM package (`com.ateliermycelia.myceliarium`). First, make sure to install the Atelier Mycelia Common Lib through the instructions here: https://github.com/Atelier-Mycelia/CommonLib

Now you can add Myceliarium through **Window > Package Manager > + > Add package from git URL...**. The package lives in the `Assets/Myceliarium` folder of the repository, so the URL needs a `path` parameter:

```
https://github.com/Atelier-Mycelia/Myceliarium.git?path=/Assets/Myceliarium
```

## Use in your Code
Myceliarium is set up with an Assembly Definition. This means that if you want some part of your codebase to be able to use Myceliarium, you'll need said part set up under an Assembly Definition as well. After you've done that, make sure that your AD references the following:
- AtMycelia.Common.Core
- AtMycelia.Common.Editor
- AtMycelia.Myceliarium.Editor

Why reference the common lib? It has a fair bit of utility code you might want to use.

## Core concepts

| Concept | What it is |
| --- | --- |
| **Control panel** | An editor window (derived from `ControlPanel`) that hosts the sidebar and subwindows. Myceliarium ships `AtMyceliaControlPanel`; you can define your own. |
| **Entry** | A `ControlPanelEntry` owns one tab, one subwindow and (optionally) a tree of subentries. |
| **Tab / Subwindow** | The sidebar button and the content area shown when its entry is selected. |
| **Loader / Saver** | Classes you write to load an entry's data when it is selected and save it when a save is requested. Myceliarium does not do this for you, but provides base classes (such as `ControlPanelEntryLoader` and `ControlPanelEntrySaver`) to smooth the process. |
| **Signals** | `ControlPanelSignals` is a static event bus (save requests, close requests, tab clicks) that decouples entries from panels. |

Saving, loading and tracking unsaved edits are your responsibility. Myceliarium supplies the structure and some helper superclasses, but not the logic for your data.

## How entries are found

You never register entries by hand. On editor load (and after every assembly reload) Myceliarium scans for all `IControlPanelEntry` types and attaches each one to every control panel it is compatible with. A panel declares which entries, loaders and savers belong to it through marker interfaces, for example `IAtMyceliaControlPanelEntry`. That is how several panels can coexist without picking up each other's entries.

## Entry lifecycle

1. `Init()`
2. `PrepareLeftSidebarTab`, `PrepareSubentries`, `PrepareSubwindow`, `PrepareLoader`
3. `Select()`
4. `HandleLoading()` (through the entry's loader)
5. `OnLoadingDone()` shows the subwindow

Subentries are declared by overriding `CreateSubentries()`, which runs once. The instances are reused for the entry's lifetime. Each concrete entry type may appear only once across the whole tree.
