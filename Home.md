Welcome to the ubabot wiki!

# Building your own cocktail machine

## Things to consider first

Before starting to buy stuff for a full setup, a few things are necessary to be thought about first:

### Ingredience Amount + Capacity

Regardless if you want to build a machine for fun or for a festival / bar. The amount of ingrediences + their respective container sizes are essential. These can be limited by the space that you have available (e.g. if you want to use an already existing box for your machine).

### Possible vs desired drinks

The amount of different drinks strongly depends on the number of ingrediences that you have available. Most cocktails share a lot of base ingediences but add some special detail flavor to make the taste unique. There are good recepie databases available to check which kind of cocktails can be made with which set of ingrediences. Another option is to define you own set of preferred drinks and derive the ingrediences from this. 

**Every ingredient will require a seperate pump!**

### Cooling

Especially in beginner projects cooling is often missed out. If you are running on single day operations this usually is not a problem and can bes olved either by dry / wet flow coolers and / or ice cube machines. If you are looking at a longer period operation (e.g on a festival) we strongly recommend to include a cooling concept. DIY can be any old fridge, if you go bigger a cooling trailer is the best choice. 

### CO2 based beverages

Most longdrinks (cuba libre, gin tonic, horse neck etc) have at least one ingredient that contains CO2. This is **not** transportable via pumps and therefore requires a different type of setup. Sadly most food safe valves on the market have a very small diameter and therefore create turbulences when CO2 ingrediences flow through them which results in a poor drink quality. So far the best shot we have made was to buy equipment for professional post- or premix taps that can be electronically controlled (most of these valves have a push button that can be overrridden). 

**CO2 containing drinks is a tough terrain and NOT recommended for beginner projects**


## First prototype

If you have made up your thoughts about the details above you can start building your first setup. We recommend to start with a functional prototype to be refactored and rebuild into the final setup if you do this the first time. 

**ONLY USE FOOD SAFE MATERIALS! ALSO IN PROTOTYPES!**

### Pumps

To avoid hygiene / cleanring problems you should only use pumps that do not directly interact with the liquids you are dispensing. The best choice here are **peristaltic pumps** which are also used in medical applications. The downside is, that these pumps have a reduced flowrate. If you have a demand for high speed dispensing you can group multiple pumps to one container or use faster pumps (e.g. membrane pumps) for these kind of ingrediences -> **keep in mind that these pumps are more effort to clean and we therefore prefer option 1**.

### Pump control

Most pumps operate on 12 - 24v. For first tests you can just use a relaisboard (cheap ebay will do) and control the individual outputs using the GPIOs of a controller (e.g. raspberry pi). 
If you want to go for a more professional setup check this repo out -> https://github.com/drinkrobotics/dispensy

### Interface and Cocktail Logic

Once your base setup is working you can use cocktail management system to orchester and dispense your drinks. We use a fork of https://github.com/partyrobotics/bartendro which can be obtained upon request. 

Have fun building :) 
