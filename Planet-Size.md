# Galactic Scale Plug-In - Planet Size

## Generalities 

The vanilla game have 3 types of bodies in it's vanilla generation :
* Telluric planets
* Gas Giant 
* Moons orbiting around Gas Giant

Inside the vanilla game the telluric planets & the moons are the same size.
The Planet Size Module , allow you to customize the size of the planets in the universe. 

A planet Size is always dependant of 2 factors : 
* The Radius
* The Scale 

Vanilla Values for Moons & Telluric Planets : 
Radius : 200
Scale : 1 
Real Size = Radius x Scale = 200

Vanilla Values for Gas Giant :
Radius : 80 
Scale : 10
Real Size = Radius x Scale = 800


## How to configure the sizes ?

Go into the config files and modify : Dyson Sphere Program\BepInEx\config\touhma.dsp.galactic-scale.planet-size.cfg

Here are the Parameters : 

***

**EnableResizingFeature** : 
*  True = the resizing of the planets is Enabled
*  False = the resizing of the planets is Disabled

### Telluric Planets & Moons Size

**BaseTelluricSize**
* This should be an integer : Default --> 280

**MinTelluricSize**
* This should be an integer : Default --> 80

**MaxTelluricSize**
* This should be an integer : Default --> 480

**BaseTelluricSizeVariationFactor**
* This should be an integer : Default --> 200

The Final result will take **BaseTelluricSize** and randomly add or remove **BaseTelluricSizeVariationFactor** but keeping the value between **MinTelluricSize** & **MaxTelluricSize**

### Gas Giant Size
Now this one is a bit more tricky. As I said before, the scale of the gasgiant have a value of 10 so keep in mind your value will be divided by 10. 
A value of 800 will lead to a size of 80 that will be scaled back to 800 ( yeah complicated but that's how it work ^^ ) etc ... 

**BaseGasGiantSize**
* This should be an integer : Default --> 2000

**BaseGasGiantSizeVariationFactor**
* This should be an integer : Default --> 1200

The Final result will take **BaseGasGiantSize** and randomly add or remove **BaseGasGiantSizeVariationFactor** 

I **_highly recommand_** to keep the minimum size of a gas giant at a minimum of 800 
