## Introduction
Little presentation of this page

## State of the art projects
 
 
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

### My Social Box :  Wrapper carto 3D
In order to optimize the development time, we would like to have a utility library Javascript of Wrapper type around the iTowns 3D mapping libraries and/or CesiumJS. The objective is to facilitate and accelerate the integration of these libraries by simplifying the APIs and to mount a level of abstraction. The goal is to have a library to use programmatically. Effective development of the application for the customer will be carried out by us.
This wrapper will also allow us to add a level of indirection between our applications and the 3D library used (currently "iTowns" or "CesiumJS") which will facilitate migration to another library if necessary.


