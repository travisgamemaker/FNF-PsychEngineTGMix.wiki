# Shaders
this'll show you how to use shaders

* `camera` - the thing you want to set the shader on (ex: dad, boyfriend, gf, gameHud, camGame)



### addChromaticAbberationEffect(camera:String,chromeOffset:Float = 0.005)

adds a chromatic abberation effect onto the camera in `camera`

* `chromeOffset` - distance of the colors from the character


### addScanlineEffect(camera:String,lockAlpha:Bool=false)

adds scanlines onto the camera in `camera`

* `lockAlpha` - set to true to prevent shader from changing alpha values, false by default

### addGrainEffect(camera:String,grainSize:Float,lumAmount:Float,lockAlpha:Bool=false)

adds a static-like effect onto the camera in `camera`

* `grainSize` - the size of the grain
* `lumAmount` - how bright the grain is
* `lockAlpha` - does the same thing it does in addScanlineEffect

### addTiltshiftEffect(camera:String,blurAmount:Float,center:Float) 

is supposed to add a blur effect onto the camera in `camera` but it doesn't for some reason

* `blurAmount` - the amount of blur applied
* `center` - the center of the blur

### addVCREffect(camera:String,glitchFactor:Float = 0.0,distortion:Bool=true,perspectiveOn:Bool=true,vignetteMoving:Bool=true) 

adds a VCR effect onto the the camera in `camera` (the shader used in sunshine in the sonic.exe mod)

* `glitchFactor` - the glitch amount added
* `distortion` - would you care for some distortion, m'lady? true by default
* `perspectiveOn` - perspective? true by default
* `vignetteMoving` - moves vignette, true by default



### addGlitchEffect(camera:String,waveSpeed:Float = 0.1,waveFrq:Float = 0.1,waveAmp:Float = 0.1) 

adds the background effect from dave & bambi onto the camera in `camera`

* `waveSpeed` - how fast the waves go
* `waveFrq` - frequency of waves
* `waveAmp` - how much the waves affect the camera

### addPulseEffect(camera:String,waveSpeed:Float = 0.1,waveFrq:Float = 0.1,waveAmp:Float = 0.1) 

does the same thing as above but a lil bit different

all variables are the same as the one above

### addDistortionEffect(camera:String,waveSpeed:Float = 0.1,waveFrq:Float = 0.1,waveAmp:Float = 0.1) 

same thing as above but different

same variables

### addInvertEffect(camera:String,lockAlpha:Bool=false) 

inverts the colors of the camera in `camera`

* `lockAlpha` - does the same thing it does in addScanlineEffect

# EVERYTHING BEYOND THIS POINT IS A WIP


### Lua_helper.add_callback(lua, "addGreyscaleEffect", function(camera:String) 

makes the camera in `camera` black and white!

### Lua_helper.add_callback(lua, "addGrayscaleEffect", function(camera:String) 

does the same thing as addGreyscaleEffect

### add3DEffect(camera:String,xrotation:Float=0,yrotation:Float=0,zrotation:Float=0,depth:Float=0) 

makes the camera in `camera` 3D! _(doesn't make them a 3D model, just makes them a flat surface that can be rotated. (that would be cool tho))_

* `xrotation` - rotation on the x axis
* `xrotation` - rotation on the x axis
* `xrotation` - rotation on the x axis
* `depth` - depth of it (not really sure what this does)


### Lua_helper.add_callback(lua, "addBloomEffect", function(camera:String,intensity:Float = 0.35,blurSize:Float=1.0)


### Lua_helper.add_callback(lua, "addHueShiftEffect", function(camera:String,hueCol:Float = 0, satCol:Float = 0, valCol:Float = 0)


### Lua_helper.add_callback(lua, "clearEffects", function(camera:String)


