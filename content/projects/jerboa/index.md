---
title: Jerboa
date: 2022
description: A Grasshopper toolset for modelling the ground under a building in EnergyPlus.
---

Jerboa brings EnergyPlus's ground heat transfer tools into Grasshopper, where they work alongside Ladybug Tools.

[**Get Jerboa on Food4Rhino**](https://www.food4rhino.com/en/app/jerboa)

![The Slab workflow in Grasshopper, from material and building inputs to a set of monthly ground temperatures](01.webp)

A small building loses and gains much of its heat through the ground, yet many energy models leave the soil at a default temperature. Jerboa runs the EnergyPlus Slab and Basement programs to calculate that temperature for a particular building. It also sets up the Kiva and FC factor methods.

For a house of about 150 m² in Phoenix, switching from the default to calculated ground temperatures raised the cooling energy by more than half.

![Heating and cooling with two ground temperatures](ground.json)

I wrote Jerboa for my thesis, [Taming Torridity](../taming-torridity/), which compares the ground methods in more detail.
