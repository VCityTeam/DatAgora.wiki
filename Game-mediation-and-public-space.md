## Introduction
Within the framework of DatAgora we archive all sensitive projects of interest for the design of an augmented model. Each of these projects can bring new technologies or innovative concepts to help visualize and interact with city information. Using these and our own new tools, we aim to build a modular set of code that can be accessed and used freely by anyone who wishes to use and display and manipulate urban data. These are categorized to facilitate the search for those that may be interested in this project.

Our focus is the use of a model that will serve as a tangible way to display and interact with information as a group. This setup should help display and analyze problems encountered by various locations and openly discuss solutions with others. It can also be viewed as a way to showcase new or existing urbanization measures or issues to an audience, and gain knowledge regarding its city. We consider interaction to be at the core of this experience, whether it’s used solely to roam the city and highlight data or as a way to display the consequences of a change in the environment.

## State of the art projects
- [[Experimental models|https://github.com/VCityTeam/DatAgora/wiki/Experimental-models]] : Model for physical experiments
- [[White models|https://github.com/VCityTeam/DatAgora/wiki/White-models]] : Model combining physical model and projection
- [[Augmented Models|https://github.com/VCityTeam/DatAgora/wiki/Augmented-models]] : Model coupling virtual visualization and augmented reality 
- [[Hybridation|https://github.com/VCityTeam/DatAgora/wiki/Hybridation]] : Crossing of the three previous models 
- [[Wide Screen|https://github.com/VCityTeam/DatAgora/wiki/WideScreen]] : Interaction with 2D Screen
 
## Previous experimentations
Several experimentation have been done around the MAM project : [[Mediation and Augmented Mock-up|https://imu.universite-lyon.fr/workshop-usages-participatifs-et-maquette-augmentee/]]

In the last two years, to workshops has been organized in collaboration with LabEx IMU, Erasme Urban Lab and Lyon Urban School). 
- [[Workshop in 2019| https://imu.universite-lyon.fr/workshop-usages-participatifs-et-maquette-augmentee/]] : The objective of this workshop was to bring together students to reflect on the development of participatory use scenarios on public policy issues based on a 4D model (3D + Time) of open data visualization of territorial data of "Grand Lyon".
- [[ Workshop in 2020| https://imu.universite-lyon.fr/formation/retour-sur-latelier-usages-participatifs-et-maquette-augmentee/]] :  The objective was to reflect in a collaborative way on the way in which an architectural project (in this case, that of the Learning Center programmed on the Porte des Alpes Campus of the University Lumière Lyon 2 in Bron) fits into a territory, and to propose a concrete representation of this issue, a representation that had to be based on a model of the building and its enrichment: by territorial data sets, historical documents, etc. 
- [Part-Dieu project](Part-Dieu_Project) : This project consists in the development of a 3D model of Part-Dieu, one of the most important area of Lyon, to interact with data regarding the revegetation of the city in order to mediate on the subject. To do so, several devices will also surround the model to help display, analyze and interact with urban data. We are closelly collaborating with [Erasme](https://www.erasme.org/) to carry out this project.
## Stations presentation
### Lego analyzer
This module uses Unity to provide a 3D model and building instructions for a voxel representation of a custom 3D object chosen by the user.
 
[Source Code](https://github.com/VCityTeam/DatAgora/tree/master/Lego-city-counter)

### City block
This module parse the urban data CityGML. It make the city in 3D on Unity so you can visualize it. The gml file is transform in object with all data needed for the creation of teh city in the Scene. Then a triangulation is make to build the city.<br>

<p style="text-align:center;">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/Doc/CityBlock.PNG" alt="Home" width="500"/>
</p>

[Source Code](https://github.com/VCityTeam/DatAgora)

### City recognition : 
Recognition of blue rectangles (Buildings) and transform it in 3D on Unity. This module processing images to recognize on a white paper, blue rectangles that will simulates building on a future model. This buildings are integrate in a 3D view and you can move around it.
[Exemple of use case ](https://www.youtube.com/watch?v=AbVM-ZPWpCQ) <br>

<p style="text-align:center;">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/Doc/CaptureMire2.PNG" alt="Home" width="300"/>
</p>

[Source code](https://github.com/VCityTeam/DatAgora/tree/master/RecognitionCity)
