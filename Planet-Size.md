# Galactic Scale Plug-In - Planet Size

## Generalities 

The vanilla game has 3 types of planitary bodies that it generates:
* Telluric planets (Rocky Planets - such as Mercury, Earth, Mars, etc. in our own Solar System)
* Gas Giant planets (Also known as Jovian planets - Saturn, Jupiter, Neptune, etc. in our own Solar System) 
* Moons orbiting around Gas Giants (limited to Telluric types for now)

Inside the vanilla game the telluric planets & the moons are the same size.
The Planet Size Module, allows you to customize the size of the planets generated in the universe. 

A planet Size is always dependant of 2 factors: Radius and Scale 

Vanilla Values for these planets are as follows:

	Moons & Telluric Planets have a Radius of 200 and Scale of 1 (Real Size = Radius x Scale = 200 x 1 = 200)

	Gas Giant have a Radius of 80 and Scale of 10 (Real Size = Radius x Scale = 80 x 10 = 800)

## How to configure the sizes of these planets?

Go into the config files and modify : Dyson Sphere Program\BepInEx\config\touhma.dsp.galactic-scale.planet-size.cfg

You can also change these parameters in r2modman in the Config editor section and pick touhma.dsp.galactic-scale.planet-size

Here are the Parameters : 

***

**EnableResizingFeature (boolean)**: 
*  True = the resizing of the planets is Enabled
*  False = the resizing of the planets is Disabled

### Telluric Planets & Moons Size Settings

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
A value of 800 will lead to a size 800 in the end ( the vanilla size )

**BaseGasGiantSize**
* This should be an integer : Default --> 2000

**BaseGasGiantSizeVariationFactor**
* This should be an integer : Default --> 1200

The Final result will take **BaseGasGiantSize** and randomly add or remove **BaseGasGiantSizeVariationFactor** 

I **_highly recommand_** to keep the minimum size of a gas giant at a minimum of 800 
