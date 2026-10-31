# Overview
MC Engine's Lights system saves, loads, and sync light objects from the [Veil Library by Foundry](https://modrinth.com/mod/veil). Four different types of lights allow for the addition of heavily-customizable world lighting that is modifiable via MC Engine's custom Light Editor (based off of Veil's Light Editor with additional parameters for usability).

# Saving And Loading


MC Engine's Lights are automatically saved to a .json file (lights.json - The world's default [Light Profile](Light-Profiles)) in the world save file when the world/server closes. When the world/server opens again, the lights are automatically loaded again from the same file, allowing them to stay persistent between server/world starts and stops. Lights can also be manually saved to a custom [Light Profile](Light-Profiles) to allow for extra dynamicism when using the world lights.

# Syncing
MC Engine's Lights are networked to work on multiplayer servers, so when a player joins the server, all Light data will be given to them so they are up to date and can see the light as they appear for everyone else. MC Engine's Lights also sync to all connected players as changes are made in the editor on the server. This means that all connected players can see edits made by other players in real time, and the editor will reflect those changes.

# Point Lights
A source of light that emits outwards from a single point in the world.
<img alt="Point Lights Interface And Visuals Screenshot" src="https://github.com/user-attachments/assets/75441368-66b7-4f36-9c54-cdd44db73269" />

## Light Name:
The name of the Point Light shown in the Light Editor.
* Set via a text input.
* Can be any string of numbers/letters.

## Light Brightness:
The Point Light's visual brightness, how much light the Point Light emits.
* Set via a text input
* Can be any positive or negative number (floating point values are allowed)

## Light Color:
The Point Light's color.
* Set 3 separate R, G, and B text inputs.
* Can be any whole number from 0-255.

## Light Position:
The Point Light’s location.
* Set via 3 separate X, Y, and Z inputs.
* Can be floating point values (decimals).

## Light Radius:
The Point Light's radius.
* Set via a text input
* Can be any positive or negative number whole number.
* Positive values are recommended.

## Set Position To View
Set the Point Light's position to the player's current view position.
* A clickable button.

## Occlusion Enabled:
Whether or not the Point Light casts shadows on blocks.
* Toggleable via a checkbox.
* Can be True or False.

## In-Scattering:
The visibility of the Point Light in air.
* Set via a text input.
* Can be any positive or negative number (floating point values are allowed)
* Positive values are recommended.

## Duplicate Light:
Create a new Point Light with all the same parameters as the Point Light this is clicked on.
* A clickable button.

## Remove Light:
Remove the currently opened Point Light.
* A clickable button.

# Area Lights
A source of light that emits outwards from a invisible flat plane in the world.
<img alt="MC Engine - Area Lights Interface And Visuals Screenshot" src="https://github.com/user-attachments/assets/09f6182b-354f-4cb2-aec2-197f55c9bf78" />

## Light Name:
The name of the Area Light shown in the Light Editor.
* Set via a text input.
* Can be any string of numbers/letters.

## Light Brightness:
The Area Light's visual brightness, how much light the Area Light emits.
* Set via a text input
* Can be any positive or negative number (floating point values are allowed)

## Light Color:
The Area Light's color.
* Set 3 separate R, G, and B text inputs.
* Can be any whole number from 0-255.

## Light Position:
The Area Light’s location.
* Set via 3 separate X, Y, and Z inputs.
* Can be floating point values (decimals).

## Light Size:
The size of the plane the Area Light emits light from.
* Set via 2 separate X and Y inputs.
* Can be any positive or negative number (floating point values are allowed)

## Light Orientation:
The Area Light's orientation.
* Set via 4 separate X, Y, Z, and W inputs.
* Can be any positive or negative number number (floating point values are allowed).

## Set Orientation Position To View
Set the Area Light's position and orientation to the player's current view position and view orientation.
* A clickable button.

## Light Angle:
The angle at which light spreads from the Area Light's emitting plane.
* Set via a text input.
* Can be any positive or negative number (floating point values are allowed).
* Positive values are recommended.

## Occlusion Enabled:
Whether or not the Area Light casts shadows on blocks.
* Toggleable via a checkbox.
* Can be True or False.

## In-Scattering:
The visibility of the Area Light in air.
* Set via a text input.
* Can be any positive or negative number (floating point values are allowed)
* Positive values are recommended.


## Duplicate Light:
Create a new Area Light with all the same parameters as the Area Light this is clicked on.
* A clickable button.

## Remove Light:
Remove the currently opened Area Light.
* A clickable button.

# Directional Lights
A source of light that emits globally, affecting all block in the world.
<img alt="Directional Lights Interface And Visuals Screenshot" src="https://github.com/user-attachments/assets/c2d7e50c-fe83-416a-a73f-98a90a9ae451" />

## Light Name:
The name of the Directional Light shown in the Light Editor.
* Set via a text input.
* Can be any string of numbers/letters.

## Light Brightness:
The Directional Light's visual brightness, how much light the Directional Light emits.
* Set via a text input
* Can be any positive or negative number (floating point values are allowed)

## Light Color:
The Directional Light's color.
* Set 3 separate R, G, and B text inputs.
* Can be any whole number from 0-255.

## Light Direction:
The direction from which the Directional Light emits its light.
* Set via 3 separate X, Y, and Z inputs.
* Can be any positive or negative number (floating point values are allowed)

## Occlusion Enabled:
Whether or not the Point Light casts shadows on blocks.
* Toggleable via a checkbox.
* Can be True or False.

## Duplicate Light:
Create a new Directional Light with all the same parameters as the Directional Light this is clicked on.
* A clickable button.

## Remove Light:
Remove the currently opened Directional Light.
* A clickable button.

# Spot Lights
A source of light that emits outwards in a cone from a single point in the world.
<img alt="Spot Lights Interface And Visuals Screenshot" src="https://github.com/user-attachments/assets/1676007a-7636-4127-bc53-44cdf5050a29" />

## Light Name:
The name of the Spot Light shown in the Light Editor.
* Set via a text input.
* Can be any string of numbers/letters.

## Light Brightness:
The Spot Light's visual brightness, how much light the Spot Light emits.
* Set via a text input
* Can be any positive or negative number (floating point values are allowed)

## Light Color:
The Spot Light's color.
* Set 3 separate R, G, and B text inputs.
* Can be any whole number from 0-255.

## Light Position:
The Spot Light’s location.
* Set via 3 separate X, Y, and Z inputs.
* Can be floating point values (decimals).

## Light Orientation:
The Sot Light's orientation.
* Set via 4 separate X, Y, Z, and W inputs.
* Can be any positive or negative number number (floating point values are allowed).

## Set Orientation Position To View
Set the Spot Light's position and orientation to the player's current view position and view orientation.
* A clickable button.

## Light Angle:
The Spot at which light spreads from the Spot Light's emitting point.
* Set via a text input.
* Can be any positive or negative number (floating point values are allowed).
* Positive values are recommended.

## Occlusion Enabled:
Whether or not the Spot Light casts shadows on blocks.
* Toggleable via a checkbox.
* Can be True or False.

## In-Scattering:
The visibility of the Spot Light in air.
* Set via a text input.
* Can be any positive or negative number (floating point values are allowed)
* Positive values are recommended.

## Duplicate Light:
Create a new Spot Light with all the same parameters as the Spot Light this is clicked on.
* A clickable button.

## Remove Light:
Remove the currently opened Spot Light.
* A clickable button.