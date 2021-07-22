# Creative Concept

The project was conceived by [Christien Meindertsma](https://christienmeindertsma.com/) for [Dutch Design Week 2021](https://ddw.nl/), which will be taking place this year in Eindhoven from 16th-24th October 2021. This is the deadline for the project.

The idea is to create a real-time interactive installation that will allow one person at a time to learn about the [atomic composition of the human body](https://en.wikipedia.org/wiki/Composition_of_the_human_body). The installation will have several different modes or acts:

1. Body - the user sees themselves reflected on the screen (dimensions TBC), the video fades away and is replaced by a real-time particle simluation of all the different elements that make up the human body. As the user moves, the swarm tracks their body silhouette.

[[https://github.com/JGL/BodyElements/blob/main/docs/img/scene_01.png]]

2. Orbit - the body fades away, and the particles remain, swarming, attracted to a central point.

[[https://github.com/JGL/BodyElements/blob/main/docs/img/scene_02.png]]

3. Grid - the particles form into a square grid, allowing observers to easily see the different proportions of different elements.

[[https://github.com/JGL/BodyElements/blob/main/docs/img/scene_03.png]]

4. Stream - the body outline/shadow fades back in, but with a stream of particles passing from left to right - expressing the idea that we all come from stars and will return to them.

[[https://github.com/JGL/BodyElements/blob/main/docs/img/scene_04.png]]

The particles would have a [Seurat](https://en.wikipedia.org/wiki/Georges_Seurat) style to them - i.e. an alpha'd edge that fades to transparency. NOT hard edged, but perhaps labelled with their chemical symbol. Colour scheme is yet to be confirmed, but could be [CPK colouring](https://en.wikipedia.org/wiki/CPK_coloring) - which is the one used for physical chemical models.

The software/hardware challege can be broadly broken down into four areas:

1. Video capture
2. Pose detection
3. Particle simulation
4. Scene transition / interaction design for user experience