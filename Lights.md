# Overview
MC Engine's Lights system saves, loads, and sync light objects by the [Veil library by Foundry](https://modrinth.com/mod/veil). 4 different types of lights allow for the addition of static world lighting that are modifiable via MC Engine's custom Light Editor (based off of Veil's Light Editor).


# Point Lights
A source of light that emits outwards from a single point in the world.
<img alt="Radial Regions Interface Screenshot" src="https://github.com/user-attachments/assets/0a3be128-f853-42b9-aa73-acecb392f74e" />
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