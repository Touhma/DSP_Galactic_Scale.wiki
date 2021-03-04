# Galactic Scale Plug-In - Planet Size

## Generalities 

The vanilla game has 3 types of planitary bodies that it generates:
* Telluric planets (Rocky Planets - such as Mercury, Earth, Mars, etc. in our own Solar System)
* Gas Giant planets (Also known as Jovian planets - Saturn, Jupiter, Neptune, etc. in our own Solar System) 
* Moons orbiting around Gas Giants (limited to Telluric types for now)

Inside the vanilla game the telluric planets & the moons are the same size.
The Planet Size Module, allows you to customize the size of the planets generated in the universe. 

A planet Size is always dependant of 2 factors: Radius and Scale 

**Vanilla Values for these planets are as follows:**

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

**BaseTelluricSize** (integer) : Default = 280

**MinTelluricSize** (integer) : Default = 80

**MaxTelluricSize** (integer) : Default = 480

**BaseTelluricSizeVariationFactor** (integer) : Default = 200 (This will randomly generate a number in a range between -200 and 200 in steps of 10)

The Final result will take **BaseTelluricSize** and randomly add or remove **BaseTelluricSizeVariationFactor** but keeping the value between **MinTelluricSize** & **MaxTelluricSize**

Based on the defaults 280-200 = 80 = minimum size. 280+200 = 480 = maximum size.
This Results in a Telluric Planet size ranging from 80 to 480 in steps of 10. i.e. 80, 90, 100, etc. all the way to 480.

### Gas Giant Size
Now this one is a bit more tricky. As I said before, the scale of the gasgiant have a value of 10 so keep in mind your value will be divided by 10. 
A value of 800 will lead to a size 800 in the end ( the vanilla size )

**BaseGasGiantSize** (integer) : Default = 1400

**BaseGasGiantSizeVariationFactor** (integer) : Default = 600 (This will randomly generate a number in a range between -600 and 600 in steps of 10)

The Final result will take **BaseGasGiantSize** and randomly add or remove **BaseGasGiantSizeVariationFactor** 

I **_highly recommand_** to keep the minimum size of a gas giant at a minimum of 800

Based on the defaults 1400-600 = 800 = minimum size. 1400+600 = 2000 = maximum size.
This Results in a Gas Giant size ranging from 800 to 2000 in steps of 10. i.e. 800, 810, 820, etc. all the way to 2000.