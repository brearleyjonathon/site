---
title: setpoint
date: 2026
description: A heat pump simulator that finds a lower-cost thermostat schedule for a home.
---

setpoint finds the thermostat schedule that costs the least to run on a heat pump and feels as comfortable as holding one temperature all day.

[**Open setpoint**](https://setpoint.fyi/)

![The setpoint start page, with the line "smarter heat pump schedules for lower costs" over a drawn street of houses and trees](01.webp)

The usual advice for a heat pump is to set the thermostat and leave it alone. setpoint tests that advice on one home at a time. You describe the home, its location, your daily routine, and the heat pump. The tool simulates every hour of a typical year, prices the electricity at your rate, and compares schedules on cost, carbon, and comfort.

![Results for the example home: the recommended schedule costs $310 a year against $327 held constant, with its hourly heating and cooling settings drawn below](02.webp)

The saving depends on the climate. For a two-story house, the best schedule cuts the yearly heating and cooling bill by 20% in San Francisco and by 5% in Fairbanks. That study is one of ten [explorations](https://setpoint.fyi/explorations) on the site.

The model is simplified, and its costs are estimates. I compared it with EnergyPlus on two standard test buildings in five cities, and the [reference](https://setpoint.fyi/reference) gives the results.
