# What is it? 
**Easel** is a web-based software platform that allows you to design and carve from a single, simple program.
# How do I use it?
* First you will need to create a free Easel account
  * See the [Inventables](https://www.inventables.com/technologies/easel) site for full details.
* Login to your new (or existing) [account](http://easel.inventables.com/users/sign_in)
  * If this is the first time you have accessed Easel account from your computer, you will be asked to download and install a [USB driver](http://easel.inventables.com/downloads) for the X-Carve; _**note that the driver is only available for Windows and OS X, not Linux**_.
* Once logged in, you can create a new project and begin the process of setting up the X-Carve. 
  * Under **"Machine -> Set up your machine -> Enter your machine details"**, select the following settings: 
    * Machine type: X-Carve
    * Motion Controller: Arduino & gShield
    * Rail size: 500mm x 500mm
    * Lead screw: ACME threaded rod
    * Spindle: Dewalt 660
    * Dust shoe: not selected
* After you confirm these settings, you will be prompted to plug in the X-Carve's USB cable to your computer and turn on the machine. You will then
  * Test X, Y, and Z axis control
  * Home the gantry to 'Machine Zero':
    * Z-axis will move to the top limit switch
    * Y-axis will move to the front limit switch
    * X-axis will move to the left limit switch
    

