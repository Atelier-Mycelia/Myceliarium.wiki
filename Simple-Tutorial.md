# Before We Start
You may want to clone Myceliarium's repo so you can take a look at certain not-built-in-classes we refer to in this tutorial.

# Setting Up The Visuals
Your custom `ControlPanel`s, tabs and subwindows will need their own uxml files. Rather than building them from scratch, best do this:
1. In the Unity editor, go to Packages/Myceliarium: Control Panels Made Easy/Resources/Editor/Uxml 
2. Duplicate the `ControlPanel`, `_BaseTab`, and `_BaseSubwindow` uxml files in there
3. Move the dupes somewhere under a Resources folder in your project
4. Rename the dupes
5. Alter their layouts and styling as you wish

## Prepping the ControlPanel for Tabs and Subwindows
Create two interfaces: one that extends `IControlPanelEntry` and another that extends `IControlPanelEntrySaver`.

Now create a class that inherits from `ControlPanel`. Make sure it overrides the following:
- `string DisplayName`
- `string PathToUxml`
  - This is so that the system knows exactly where to find your CP's own uxml
- `Type EntrySuperType`
  - This is so that the system knows which entries are compatible with this panel
- `Type SaverSuperType`
  - Same idea, but for savers

Now add a public static function that lets the user bring up your panel. If you're unsure if you understand how to do all this, please take a look at the repo's `SimpleControlPanel` class. It can serve well as reference.

Now if you try to open your panel, you'll notice that the left sidebar and subwindow area are empty. That's because we didn't properly set up code for those yet. And thus...

## Custom Tab Code
Create a class that inherits from `ControlPanelTab`, making sure it overrides the following:
- `string DisplayName`
- `string PathToUxml`

Optionally, you can also override `StyleLength OverrideSubtabHeight`. It's for when you want to make sure that the tab goes by a specific height.

That's it. Easy peasy. If you want a reference, best take a look at the repo's `NotepadTab` class.

## Custom Subwindow Code
Not-so-easy-peasy is this... Create a class that inherits from `ControlPanelSubwindow`. Make sure it overrides the following:
- `string PathToUxml`
- `void RegisterVisualElements`
  - Since naturally, you'll want to be able to access them
- `void ConfigureVisualElements`
  - For when you want to make sure some VEs have certain settings applied (like `isDelayed` or `multiline`)
- `void SetSubs`
  - This is for setting up responses to things that happen with your VEs, like getting clicked or focused
  - Call the base first, then add or remove your listeners

Custom Subwindows are mainly there to hook up the VEs and give clients the access needed for changing and responding to them. See how the `NotepadSubwindow` class lets others set the note text and respond to its changes?

## Custom Entry Code: Part 1
This is where the main logic goes. Create a new class that inherits from `ControlPanelEntry` and implements your custom interface (see the Prepping the ControlPanel for Tabs and Subwindows section above). Make sure it overrides the following:
- `string SortingName`
- `void PrepareLeftSidebarTab`
  - Simply assign an instance of your custom tab class to the Tab property your entry inherits, then call its Init func
- `void PrepareSubwindow`
  - Same idea, but for the inherited _subwindow field

If your entry is NOT meant to have a subwindow associated with it, you'll need to override `IsMeantToHaveSubwindow` so it returns false. 

If your entry is NOT meant to be nested under another, make sure to override `IsTopLevel` so it returns true.

There's more to do. Even if you're confused, let's save that for later and move on to...

## Custom Saver Code
Note: If the subwindow you want to code has no state you want to save to disk, you can skip this section.

Create a class that inherits from `ControlPanelEntrySaver` and implements your custom interface (see the Prepping the ControlPanel for Tabs and Subwindows section above). Override the following:
- `bool IsCompatibleWith`
- `IEnumerator SaveProcess`
  - Make sure that this starts by yielding the base

For reference, you may want to look at the `NotepadSaver` class.

## Custom Loader Code
Note: Feel free to skip this for the same reasons you'd skip the Custom Saver Code section.

Create a class that inherits from `ControlPanelEntryLoader`. Override `LoadProcess` and make sure that the result is stored in the `_loadResult` field inherited from `ControlPanelEntryLoader`.

For reference, you may want to see the `NotepadLoader` class.

## Custom Entry Code: Part 2: Electric Boogaloo

Now you'll want to override these in your `ControlPanelEntry` subclass:

- `void SetSubs`
  - Here, you'll probably want to listen for your custom subwindow's events
  - Again, make sure to call the base first
- `void SetCurrentStateAsBase`
  - Among other times, Myceliarium calls this when saving is complete. You can imagine why a func like this would be necessary
  - This is a case where you'd want to call the base *last*
- `void Dispose`
  - For cleanup

If your entry has any state it wants to load, it'll need to override these as well:
- `void PrepareLoader`
- `void OnLoadingDone`

For reference, you may want to see the `NotepadEntry` class.

# Finally...
Now open your panel and give it a try!