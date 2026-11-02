# Overview
MC Engine's Light Profiles system allows you to create and switch out sets of Lights in real time to allow for more dynamic world lighting and region-based loading for extra performance.

// ---------- UI Screenshot Will Go Here When I Have Time To Get One ---------- \\


## Default Profile

All worlds start with a default Light Profile named "lights" (saved as "lights.json). This profile is automatically and created when the world is first created (or joined with MC Engine installed) and all lights made will save to this profile unless another is manually created and loaded.

## Auto Saving And Loading

When leaving the world or stopping the server, all lights currently loaded will save to the currently opened Light Profile. When you rejoin the world or start the server again, that same Light Profile will load, allowing you to continue right where you left off.

## Manual Saving

## Manual Loading