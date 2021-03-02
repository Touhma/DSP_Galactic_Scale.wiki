## Systems parameters : 

### For each types of system you have two parameters : 
*  CustomParamsForxxxx --> Define the params for the system of type xxxxx
*  UseCustomParamsForxxxx --> True / False --> define if you use the default value or the CustomParamsForxxxx 

### Here is the list of the availables Special systems : 
* BlackHole
* NeutronStar
* WhiteDwarf
* GiantStar

### Here is the list of the star classes : 
* A
* B
* F
* G
* K
* M
* O
* X --> Not used in game yet.

Example :
**UseCustomParamsForA** --> will tell the generator to take **CustomParamsForA** if it's at **True**

### CustomParamsForxxxx 

Example : 
CustomParamsForBlackHole = 1,0,6,0,4,0.9,2,0.9,0.5,0.5,0.5,0.5

This config is the most complex but give you the most freedom on what you wanna do with it.
Each Number should be seperated with "," 
Each number shoud be either an Integer ( 1 , 2 , 3 for example ) or a float ( 0.2, 0.3, 0.9 for example ) 
Each Parameters starting by : "chance" like chanceTelluricPlanet -> is a number between 0 --> 1 where 0 = 0% and 1 = 100%

Here is what each number do : 

####  int   maxTelluricNb            
 --> nb max of planets in the system in total

####  int   maxGasGiantNb              
 --> nb max of moons in the system in total

####  int   maxMoonTelluricNb            
 --> nb max of moons in the system in total

####  int   maxMoonGasGiantNb              
 --> nb max of moons in the system in total

####  int   jumpOrbitPlanetMax   
 --> this parameter is linked to the **customOrbitRadiusArrayPlanets** & **chanceJumpOrbitPlanet** param --> it allow the generator to skip this number of orbit in the array while generating the system.

####  float chanceJumpOrbitPlanets : 
--> cf : orbits mechanics :  further away from the star,  this parameter is linked to the **jumpOrbitPlanetMax** param --> it define the chance for the generator to skip **jumpOrbitPlanetMax** orbits in the  array while generating the planets.

####  int   jumpOrbitMoonMax     
--> this parameter is linked to the **customOrbitRadiusArrayMoon** & **chanceJumpOrbitMoons** param --> it allow the generator to skip this number of orbits in the array while generating the local moon system.

####  float chanceJumpOrbitMoons   
--> cf : orbits mechanics :  this parameter is linked to the **jumpOrbitMoonMax** param --> it define the chance for the generator to skip **jumpOrbitMoonMax** orbits in the array while generating the planets.


####  float chanceTelluricPlanet   
--> chance for a telluric planet to spawn.
####  float chanceGasGiant         
--> chance for a gas giant to spawn.

####  float chanceGasGiantMoon
--> chance for a moon around a gasgiant to spawn.
####  float chanceMoonTelluric  
--> chance for a moon around a telluric planet to spawn. 


