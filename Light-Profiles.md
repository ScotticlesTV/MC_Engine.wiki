# Overview
MC Engine's Light Profiles system allows you to create and switch out sets of Lights in real time to allow for more dynamic world lighting and region-based loading for extra performance.

// ---------- UI Screenshot Will Go Here When I Have Time To Get One ---------- \\


## Default Profile

All worlds start with a default Light Profile named "lights" (saved as "lights.json). This profile is automatically and created when the world is first created (or joined with MC Engine installed) and all lights made will save to this profile unless another is manually created and loaded.

## Auto Saving And Loading

When leaving the world or stopping the server, all lights currently loaded will save to the currently opened Light Profile. When you rejoin the world or start the server again, that same Light Profile will load, allowing you to continue right where you left off.

## Custom Profiles

Custom Light Profiles only have a Name parameter. The name parameter is how you'll interact with custom Light Profiles within the Light Profile Editor.

### Saving

Custom Light Profiles can be created or saved to by inputting the name of the profile you want to interact with into the name text box under Light Profile Editing in the Light Profile Editor and clicking the save button under the same header. If a Light Profile exists with the chosen name, all Lights currently loaded in the world will be saved to a file with the same name. If a Light Profile with the chosen name *doesn't* exist, a new file will be created with the same name and all currently loaded Lights will be saved to it.

### Loading

