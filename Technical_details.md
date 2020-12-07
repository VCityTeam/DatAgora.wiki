## Modules used
 * Already in use
   * [CityGML](https://github.com/VCityTeam/DatAgora/tree/master/CityGML) : Parser GML, we take the 3 rd arrondissement, more precisely the Part dieu district
   * [Lego City Counter](https://github.com/VCityTeam/DatAgora/tree/master/Lego-city-counter) : Help us to create the model in lego, with raycast that we throw on the 3r arrondissement CityGML and create a excel file wich is a simple matrix with the height on the coordinate x, y
   * [City recognition](https://github.com/VCityTeam/DatAgora/tree/master/RecognitionCity)
   * [UD-VIZ](http://rict2.liris.cnrs.fr/UD-Viz/UD-Viz-Core/examples/DemoFull/Demo.html)
   * tangible table
* In process
  * Providing a tangible table (to facilitate the interaction between stakeholder and help possible decisions)
  * Providing necessary data crossing and geoprocess to uderstand the possible place of vegetation in public and private space)
  * Studying possible use of gamification in the topic of vegetation and urban spaces.



## Features
We downloaded the open data of the [3rd arrondissement](https://data.grandlyon.com/jeux-de-donnees/maquette-3d-texturee-lyon-3e-arrondissement-metropole-lyon/info) of Lyon in GML file. Then with the module [CityGML](https://github.com/VCityTeam/DatAgora/tree/master/CityGML) we integrate this data in Unity to visualize it.

<p float="left">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/Model1.jpg" alt="Home" width="400"/>
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/Model2.jpg" alt="Home" width="400"/>
</p>
  
During the first use of these modules we have prototyped different models by changing the scale of the city legolizer to find the best compromise between the available space and the level of detail of the lego model to recognize the neighborhood and then be able to place green legos to simulate trees and be recognizable by the camera for the "recognition" module.

### Tested scales

**[Test 1](Test 1 vegetalisation project)**
 <img align="right" src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/Model3.jpg" width="200">
**Param legolizer** : Scale 10 , Height : 70
**Scale** : first test = 560m x 823m real space selected, build with 6 plates which corresponds to 96 x 64 lego picks<br>
**Total of lego used** : approx 2266 <br>
**table size** : 1.20 m x 0.80 m <br>
**position of ud-viz to project** : position 1844541.5125500986 5174923.301636847 1976.2021900179093<br>
                    quaternion : 0 0 0 1<br>


**[Test 2](Test 1 vegetalisation project)**
 <img align="right" src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/SansProjection.jpg" width="200">
**Param legolizer** : Scale 5 , Height : 100 <br>
**Scale** : 590 m x 485 m real space selected, build with 12 plates which corresponds to 128 x 96 lego picks<br>
**Total of lego used** : approx 2731 <br>
**table size** : 1.20 m x 0.80 m <br>
**position of ud-viz to project** : <br>

## Illustrations
[Illustrations sources](https://github.com/VCityTeam/DatAgora/blob/master/Docs/Mockup_Part%20Dieu.pdf)<br>

<p float="left">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/erasme-imu.png" width="500">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/FristImage.png" alt="Home" width="350"/>
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/SndImage.png" alt="Home" width="350"/>
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/TrdImage.png" alt="Home" width="350"/>
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/FrthImage.png" alt="Home" width="350"/>
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/FiveImage.png" alt="Home" width="350"/>
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/PartDieuModel/SixImage.png" alt="Home" width="350"/>
</p>

_a sketch of a possible installation for the model_