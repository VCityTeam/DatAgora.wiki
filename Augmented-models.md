Les entrées
# Maquette expérimentales 
(ex MURI ou maquette qui sert à faire des essais en soufflerie par exemple); il y a aussi l'ardèche en miniature ou par exemple legolang à Vaulx en Velin (https://miniworldlyon.com/harry-potter-lexpo-en-briques/)
# Maquette blanche : il y a la maquette de l'architecte qui peut être en carton, en platre ou imprimée en 3D.

Un début d'hybridation peut être de projeter des choses sur la maquette. Elle peut être couplée à un projecteur 
# Maquette virtuelle : 
Elle n'est pas tangible. Peut être sera t'il possible de créer des blocs tangibles, mais ce n'est pas forcément le cas. 

# Hybridation : le lien entre ces trois types de maquettes.
Mapping sur building (fête des lumières à Lyon).
Ces trois dispositifs peuvent être complétés par des dispositifs complémentaires (TV, système d'interaction, ...)

La notion d'échelle est laissée comme variable libre. 

Se mettre d'accord sur une définition sur la notion de tangible. 
Notion de retour de force/ haptique. 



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


### MAA : Fluvial mobility
This project have the goal to develop self-governing barge in Europe.

Numerous problematics : 
* flow : merchandise management, interchange
* Energy : Autonomous management restocking of barges in electricity 
* Network & communication : Navigation management of barges during complexe situation
* Fluid physics : Manoeuvrability (flow, wind...)
<p style="text-align:center;">
<img src="https://github.com/VCityTeam/DatAgora/blob/master/Pictures/StateOfArt/Flow.PNG" alt="Interactive model" width="300"/>
</p>
To answer at that issues there are 3 augmented models style :
1. Complexe model : Dynamic water
2. White model : Mapping
3. Virtual model


