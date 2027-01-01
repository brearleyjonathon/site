---
title: Jerboa
date: 2022, version 2.0 in 2026
description: A Grasshopper toolset for modelling the ground under a building in EnergyPlus.
---

Jerboa connects the floors and walls of a building to the soil around them, then simulates it in EnergyPlus. It works with a Honeybee model or an existing EnergyPlus file (IDF).

[**Open Jerboa**](https://jerboa.fyi/)

![The Jerboa website, with a section through a house on a slope and the temperature of the soil below it in February](01.webp)

Version 2.0 adds a solver of its own. Run FV calculates the soil in 3D, with every buried surface at its own depth, so it can model sloping sites, walk-outs, and courtyards. Jerboa also sets up Kiva, Ground Domain, FC Factor, and monthly soil temperatures from the same model, which makes the methods easy to compare.

The choice of method changes the result. In four test houses, Run FV gave 2.8 to 3.9 times the yearly ground heat loss of Kiva. The largest cause I tested is the ground surface, which is warmer in Kiva.

![Two ground methods in four houses](methods.json)

Both methods were checked against a semi-underground test house in Sendai, Japan. Run FV was 15% and 24% below the heat loss measured in its two rooms, and Kiva was almost 90% below. One building is a small sample, so I treat the totals of Run FV as uncertain by roughly 25%.

![A world map of yearly mean ground temperature, from below freezing in the far north to above 30 °C near the equator](02.webp)

The website also maps ground temperature around the world, calculated from the weather files of 17,115 stations.

Jerboa is free for Rhino 7 and Rhino 8 on Windows. I wrote the first version for my thesis, [Taming Torridity](../taming-torridity/).
