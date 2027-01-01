---
title: Taming Torridity
date: May 2022
credit: Thesis for the Master of Architecture and the Master of Science in Building Technology, [MIT](https://architecture.mit.edu/), advised by Miho Mazereeuw and Leslie K. Norford, read by Caitlin Mueller
description: New housing forms for heat resilience. How American houses hold up in a heat wave and a power cut, and a hamlet of homes designed for both.
---

![Painting of the hamlet from above: red roofs, courtyards and gardens across four suburban plots, in thermochromic paint on wood | The same painting with heat applied: the greens and reds have faded to pale pinks and yellows](01.webp|01-heat.webp)

Heat waves are getting hotter, longer and more frequent. When everyone turns on the air conditioning at once the grid strains, and sometimes it fails, leaving people in houses that were never designed to work without power. Most new American homes are single-family houses, low and spread out, built to the minimum energy code, if that.

This thesis asks what it would mean for those houses to withstand a heat wave: actively, by reducing peak power demand so the city is more resilient, and passively, if the power goes out. The first half of the research is a simulation study, and the second turns to the application and design of housing. The thesis representational artifacts are primarily thermochromic paintings, which change color when heat is applied. *On this page, hover over a painting (or tap it on mobile) to see it once heat was applied.*

## Four cities, one heat wave

A representative single-family house was modeled and simulated in Phoenix, Austin, Miami and Washington DC. Two variants followed: one was modeled to the local energy code (assumed as IECC) and one to the Passive House (PHIUS+ 2018) standard, the gold standard for efficiency. Each was run through the hottest week of the year in historic weather and using morphed weather projected for 2020, 2050 and 2080 under a high-emissions scenario. The first case examines power on with results that measure the energy it takes over the week to keep the house cool, as well as the peak cooling power, which is most important for mitigating grid strain. In the second case, a power outage on the second afternoon of a heat wave measures the number of hours the indoor conditions pass a heat index of 32 °C, where heat exhaustion becomes possible.

First, the hot week itself, outdoors in historic weather. Heat index is the temperature as it feels, with the humidity counted in.

![The hot week outdoors, in four cities](weather.json)

![Cooling and heat over one hot week, in four cities](cities.json)

- The outlier is Phoenix: more on that later...
- The peak hour of cooling, the load that strains the grid, grows by 20% at most by 2080. **20% is not trivial.**
- The cooling energy over the whole week grows by about 40%, mostly at night, when the house cannot cool itself down through natural ventilation. **The grid can manage that; a family already stretched by its bills may not.**
- **Passive House cut the peak by 30% and the week's cooling by 33%, on average across the cities and climates.**
- Without power, almost every house passed 32 °C for most of the week. **Passive House helped only where its slab sat directly on the ground. In DC, where the slab is insulated as the standard asks, it did worse than the code house**. This is one of the biggest findings: insulation decouples the building from the ground, a significant heat sink during hot days.

Here is that week without power, city by city. The power goes out on the second afternoon, and the climates draw on in turn, from historic weather to 2080.

![Four cities without power, historic weather to 2080](climates.json)

## The significance of the ground model

Phoenix comes through the four-city study remarkably well: neither house passes 32 °C until 2080. Later in the thesis a code house built the same way, in the same hot week of 2050 weather, passes it for 122 of the 128 hours without power. The biggest change between the two is the model of the ground beneath the slab.

EnergyPlus calculates heat moving through a wall and slab in one dimension, from one temperature to another. The ground is three-dimensional and slow, taking months to warm and cool, so every way of modeling it is a simplification, like most areas of building energy simulation. 

The simplest approaches give the ground a fixed temperature: the EnergyPlus default of 18 °C, or a rule of thumb of 2 K under the thermostat. Others assign monthly values from EnergyPlus's slab and basement preprocessors, which is what is used for the four-city study. For more complex ground models, EnergyPlus offers Ground Domain and Kiva, which instead work out heat flow in two dimensions, hour by hour. 

For a house on an uninsulated slab, which the energy code allows in hot climates, the choice of modeling approach changes the results by nearly four times, which is what we see above. With insulation under the slab, the methods roughly agree.

![Six ways to model the same ground](ground.json)

The power outage shows it more starkly. Here the same house loses power on the second afternoon, and the ground is modeled three of those ways.

![The same power cut, three ways](methods.json)

It is easy to miss. Every method runs without complaint, and in a large building the ground is a small part of the whole. Also, most building energy simulations are intended to capture annual energy and peak loads where these rules of thumb become less consequential in a larger picture. However, in a focused week long simulation in a small house, the ground relationship becomes very significant. 

The thesis compares the several available methods for modeling ground-coupled slabs and basements, and proposes a simplified analytical approach based on results from detailed Kiva and Ground Domain models. These methods, and the analytical one, are released in a Grasshopper plugin called [Jerboa](https://www.food4rhino.com/en/app/jerboa). Design work that follows uses Ground Domain.

### The comparison, run again

In January 2027 the comparison was run again with Jerboa 2.0.1 and EnergyPlus 25.2. It adds Run FV, the ground solver that is new in version 2.0. The slab preprocessor has no component in this version, so its bars use the ground temperatures from the thesis.

![Seven ways to model the same ground, run again](ground-rerun.json)

Cooling is higher than in the thesis with every method. Jerboa 1.1 underestimated the FC factor's slab edge loss, and EnergyPlus 9.6 did not balance the heat between a Kiva floor and the room. The house was also rebuilt, which accounts for part of the increase.

Read Kiva as an upper estimate. It calculates warmer ground than Run FV, and EnergyPlus gives its house a smaller, less efficient air conditioner.

The power outage was run again too. The power goes out on the second afternoon. Heating, cooling, mechanical ventilation, lights, and plugs are off. One case has no ventilation. In the other, every window opens halfway when the outdoor air is less than 1 °C warmer than the room.

Standard effective temperature (SET) combines air temperature, radiant temperature, and humidity into one feels-like value. LEED's power outage credit uses 30 °C as its upper limit for livable conditions.

![The power outage, run again](outage-rerun.json)

Without ventilation, the bare-slab house in Phoenix peaks at a SET of 39.5 °C with Ground Domain and 49 °C with the FC factor. The FC factor and Run FV use one ground temperature per month, so their soil does not respond as the house warms up. Ground Domain and Kiva calculate the soil hour by hour, which suits an outage better.

Indoor humidity reaches about 100% without ventilation. SET has been tested with people up to about 80%, so the highest values are estimates.

These runs do not reproduce the outage results in the thesis, and the cause is unknown. With insulation under the slab, the default ground, and natural ventilation, the house in Phoenix passes a heat index of 32 °C for 107 hours, where the thesis has 92. In Austin it is 39 hours, where the thesis has 51.

## Three moves

The design work is set in Phoenix, in 2050 weather, and keeps code-minimum walls and windows throughout, to see how close building form alone can come to Passive House performance. Each strategy is tested on its own and then combined in a development on a 65 by 100 foot lot, intended to represent a typical lot for a single family home.

**Ground.** Bedrooms go into a basement, lit by light wells, clerestories or skylights. In a power outage the lower floor stays far cooler, and in four of the six basement layouts tested it never passed 32 °C. In a heat wave the family can live downstairs: cooling only the basement and letting the upper floor run free with its windows open. This approach cuts cooling per person by 63%.

![Ground House: a hipped-roof house lifted off its plan, with the bedrooms in the basement below, painted on a blue ground | Ground House with heat applied, the blue faded to pale yellow](03.webp|03-heat.webp)

**Party walls.** Houses that share a wall or a floor have less of themselves in the sun and more people to share the cooling load with. Two houses side by side on a single lot save 5% per person; an apartment under a house saves 19%. The shared wall also brings neighbors close, which counts in a disaster, and lets one plot hold more than one kind of home.

![Shared House: a large house and a smaller apartment under one roof, painted on a blue ground | Shared House with heat applied, the blue faded to pale pink](04.webp|04-heat.webp)

**Nests.** A cool room is set inside the house, wrapped by the others as a buffer. Cooling only the nest, for the whole family, cuts cooling energy per person by a third to a half, though cooling one ordinary corner room does about as well. The nest earns its place in a power outage, when the larger ones stay cooler than the rooms around them for longer, even if they still pass 32 °C.

![Nest House: a dark roof lifted off a plan of rooms wrapped around a central nest, painted on a green ground | Nest House with heat applied, the dark roof faded to pink and the green to cream](05.webp|05-heat.webp)

**Huddle House.** The three moves together, as three homes in one building.

![Huddle House: three homes stacked in exploded view, with bedrooms below ground, painted on yellow and green | Huddle House with heat applied, faded to yellows](06.webp|06-heat.webp)

In a power outage, the ground does the most. Each house is set here against the IECC house through the same hot week, and the power goes out on the second afternoon.

![Heat index inside, once the power goes out](outage.json)

## A hamlet

The hamlet brings the moves to four suburban plots in Phoenix, between two streets. From the street it looks like its neighbors, with low houses, private entrances and gardens, but it houses about thirty people, roughly twice as many as before. The three-bedroom houses have bedrooms in the ground, and the one and two bedroom homes and the studios sit a little below grade, reached by driveways at either side.

![Ground plan of the hamlet: houses, courtyards, gardens and two driveways across four plots](07.webp)

![Section through the hamlet: a garage and a house with a basement bedroom at left, low houses and gardens in the middle, a house with sunken rooms at right](08.webp)

Built to the code, the hamlet uses only 6% less cooling per person than a code house on a plot of its own. The savings come from how it is used in a heat wave: cooling only the rooms below ground takes that to 41%, and to 53% with Passive House construction. If the power fails, those rooms pass 32 °C for half the hours a code house would, or, in the one and two bedroom homes, for almost none.

![Exploded view of the hamlet, roofs lifted above the plans and basements below, painted on blue | The same exploded view with heat applied, faded to pinks and lilacs](09.webp|09-heat.webp)

![The hamlet in a heat wave](hamlet.json)

The last scenario is the most hopeful. On the hottest evening the neighbors gather in the one or two houses with the biggest air conditioners and turn the rest off. The hamlet then uses 45% less cooling per person than a code house: a heat wave party.

![Plan of the heat wave party: neighbors gathered in two houses, the other homes left uncooled](11.webp)

---

The full thesis is at [DSpace@MIT](https://dspace.mit.edu/handle/1721.1/144536). Related work, with David Birge, Zhujing Zhang and Leslie K. Norford, appeared as [Design of heat-resilient housing in hot-arid regions](https://www.sciencedirect.com/science/article/pii/S0378778824011198) in *Energy and Buildings* in 2025.
