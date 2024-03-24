This simulation models a forest fire using a grid where trees are randomly placed with a certain density. Each tree can be in one of three states:

•  **Unburned (Green)**: Trees that have not caught fire.

•  **On Fire (Red)**: Trees that are currently burning.

•  **Burned Out (White)**: Trees that have burned out.


Initially, all trees are green except for those on the initial fire front. The fire spreads according to the following rules:

•  Trees are arranged within a square grid.

•  The grid coordinates range from 0 to L, but trees are only placed with coordinates from 1 to L - 1.

•  A fire front is established on the left vertical border (x = 1), setting those trees on fire.

•  At each time step, a burning tree ignites its four closest neighbors within the grid.

•  Trees that have burned are turned to gray and do not spread the fire further.


The simulation continues until there are no more trees aflame. This model is a simple representation of fire propagation and can be used to understand the dynamics of forest fires under various conditions. [Read more](http://www.pierreaudibert.fr/tra/feudeforet.pdf)

![Forest Fire Simulation](https://github.com/agatakramm/forest/assets/34347934/9034ee78-2575-4fca-a1e0-202c79c13d7d)

*Figure 1: Animation of the forest fire simulation, depicting the fire's progression through the grid.*
