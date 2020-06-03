## Introduction
Little presentation of this page

## State of the art projects
 
 ### CityScope
The projects of [CityScope (MIT lab)](https://www.media.mit.edu/projects/cityscope/overview/) (dedicated to solving spatial design and urban planning challenges) usually follow a dual city representation framework that uses both 
   * a physical model of the city map, based on a regular grid decomposition, enabling the detection of various modules (representing building units possibly made in Lego blocks) that users can freely move around the city map
   * a digital (simulation) model that recieves the current layout of the city modules  and that computes various indicators that are in turn projected (through LED projectors) back on the physical model.
   
The technical constraints are as follows
  - an interactive map model where the removable city modules (blocks) must be identifiable through optical capture (e.g. a webcam analyzing bar-codes or QR-codes)
  - a software is required for scanning the resulting capture (e.g. [Rhinoceros 3D](https://en.wikipedia.org/wiki/Rhinoceros_3D)) and producing its input to the simulation engine
  - a simulation engine using e.g. [Unity (game Engine)](https://en.wikipedia.org/wiki/Unity_(game_engine)) or the [Gama platform](https://github.com/gama-platform)) or possibly [Grasshopper](https://www.grasshopper3d.com/) (together with Rhino) 
   
### CityMatrix (CityScope) 
[CityMatrix](https://www.media.mit.edu/publications/citymatrix/) is an interactive model designed by CityScope to facilitate decision making for urban planing at the neighborhood scale. The goal is to allow a non urban specialist to gain knowledge on a given neighborhood situation and to build solutions improving such a situation. CityMatrix offers an interactive physical model together with a vertical display presenting indicators summarizing and evaluation of the current situation.

<p style="text-align:center;">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/StateOfArt/CityMatrix.jpg" alt="CityIO" width="600"/>
</p>

When the physical model is interactively modified by a CityMatrix user the display will reflect in real time the new value of indicators enabling an immmediate evalution of the new situation. In some cases a CityMatrix provided AI can assist the user in discovering a more optimal solution.

The central advantage of CityMatrix lies in its interactivity and the associated display feedback that provides a more deeper  undestanding of the neighborhood situation than classic city representations. Additionaly CityMatrix can be easily customized to provide a range of problem driven abstractions through the adaptation of the displayed indicators. The display that can also display raw data or a virtual representation of the city lightens the information carried by the physical model allowing a user to focus on its problem.

### Andorra model (CityScope)
The [Andorra city model](https://www.media.mit.edu/projects/andorra-dynamic-urban-planning/overview/) was designed as the representational base allowing to study how citizens use their territory/environment. The numerical side of the model distinguished different profiles of city users (native inhabitant, worker, tourrist and their respective behaviors) that were integrated in a simulation engine. This framework allowed the understanding of various behavioral schemas as well as their impact on shaping the city. The simulation calibration was based on telecommunication data (provided by the local telecommunication company) coupled with geolocalisation on the city map. This allowed to understand some mobility patterns analyzed through the respective user profiles. Simulation could then be used in order to look for possible optimizations and/or possible city enhancement propositions.

Although the Andorra (physical) model is less interactive than the one of CityMatrix, its richness comes from the understanding of mobility patterns that it provides (out of raw data) as well as the possibilites offered by "what if" simulation scenarios.
The Andorra model should be used as the principal target for the MAM-Erasme project to aim at.

### CityIO (CityScope)
[CityIO](https://www.media.mit.edu/projects/cityio/overview/) is another [CityScope](https://www.media.mit.edu/projects/cityscope/overview/) experimental framework that stores its city data on a cloud computer and offers to access it through [AR (Augmented Reality)](https://en.wikipedia.org/wiki/Augmented_reality) mapped on top of a city physical model.

<p style="text-align:center;">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/StateOfArt/CityIO.jpg" alt="CityIO" width="600"/>
</p>
CityIO can be used as a reference for the MAM-Erasme project when an AR enhancement would come to be considered.

### Interactive model with projection
FIXME: provide a reference for this project !

This "interactive-model" project requires an equipement similar to one used by CityScope projects that is a projector, a kinect captor (instead of camera) and a physical model. The physical model displayed in the following picture features a terrain with some buildings (and other types of construction). An interface allows the user to switch between different interaction modes respectively allowing:
  - to associate a color to a type of surface, 
  - to associate a custom color to a chosen surface
  - to realize some (virtual) drawings on the surface
  - to display a simulated shadow parametrized by user input
<p style="text-align:center;">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/StateOfArt/InteractiveModel.png" alt="Interactive model" width="600"/>
</p>
This type of project can only work with physical models of limited size. Nevetheless the ability to draw on the surface and/or to take geometrical measures can be a valuable type of input to some numerical models...

### Paperzoom
The [Paperzoom](https://www.erasme.org/paper-zoom) project ([open sources](https://github.com/urbanlab/paperzoom)).

### Augmented model : Participatory use of the augmented city
As part of Anthropocene school, this workspace was propose by teachers and researchers in town planning, architecture, and communicatio. The aim was to reunited students of many discipline to bring a largest choice of proposal as for our link with campus or futur Learning Centre. 

The workshop was plan with 6 multidisciplinary groups
Interaction with new buildings to plan in it and be more familiar with it.
This project work in 2 phases: 
- The projection on the roof of the model of each floors of the building to see his layout.
- A screen to show a 3D view of the inside.

With this two interaction this will simulate the liberty of movement in the building.
This project work with a camera on the top of the model who will catch our marker’s position. With this data the screen show the inside of the building where is placed our marker. The user is free to move the Lego everywhere and visite the building of his choice. **Technologies use** : Unity and the library OpenCV
<p style="text-align:center;">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/StateOfArt/AugmentedModel.PNG" alt="Interactive model" width="400"/>
</p>

### LabXP Confluence model
The aim of this project was to share Gamagora's ideas with those of students from other courses: the master MUSE (Urban Mediation, Knowledge and Expertise) and the master GeoNum (Digital Geography). The idea of this collaboration is to put the game at the service of concrete objectives and real data. The last step of the project is a 4-day hackaton to produce together concepts and technological bricks, which will take place soon.

They have proposed a temporal investigation game in which the player(s) play as a detective who has to arrest a criminal while being forced to travel. The game is built in the following way: an era, an enigma, a constraint. As far as the game's interaction mode is concerned, they have thought of a vertical displacement of the physical model that would make the city's eras evolve with different levels. By selecting the era, we select the puzzle and its constraint. The information about the puzzle is then projected on the model. Players can then interact with this information through a "slate", which is used as a magnifying glass giving more information and context. To answer the puzzle, the players use this same slate to write down the answer and present it to the kinect who will read and interpret the answer. During the course of a puzzle, the detective controlled by the players will be confronted with a constraint specific to the time. For example: following the tracks of the criminal by using only transport for people with reduced mobility, the detective being in a wheelchair in this puzzle.   In the last puzzle, players are invited to visit places of confluence that they have discovered during the adventure.  Indeed, the aim of the model is to make them discover the neighbourhood in a different way, by putting forward the model and the data in a playful way. 

They realized the different problems that their proposal raised: The aim was not to make people realise that transport around the confluence was not suitable, but rather to make them think about the benefits that future work could provide. 

### HoloLens 2
Hololens 2 is an helmet of immersive mixed reality developed by Microsoft. He is specialy use for professionals in there jobs. he utilizes mixed reality for site productivity by providing precise alignment of holographic data on the job site, enabling workers to review their models overlaid in the context of the physical environment.

### My Social Box :  Wrapper carto 3D
In order to optimize the development time, we would like to have a utility library Javascript of Wrapper type around the iTowns 3D mapping libraries and/or CesiumJS. The objective is to facilitate and accelerate the integration of these libraries by simplifying the APIs and to mount a level of abstraction. The goal is to have a library to use programmatically. Effective development of the application for the customer will be carried out by us.
This wrapper will also allow us to add a level of indirection between our applications and the 3D library used (currently "iTowns" or "CesiumJS") which will facilitate migration to another library if necessary.


