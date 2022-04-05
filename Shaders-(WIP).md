# Shaders
this'll show you how to use shaders

* `camera` - the thing you want to set the shader on (ex: dad, boyfriend, gf, gameHud, camGame)



### addChromaticAbberationEffect(camera:String,chromeOffset:Float = 0.005)

adds a chromatic abberation effect onto the camera in `camera:String`

chromeOffset


Lua_helper.add_callback(lua, "addScanlineEffect", function(camera:String,lockAlpha:Bool=false)



Lua_helper.add_callback(lua, "addGrainEffect", function(camera:String,grainSize:Float,lumAmount:Float,lockAlpha:Bool=false)



Lua_helper.add_callback(lua, "addTiltshiftEffect", function(camera:String,blurAmount:Float,center:Float) 



Lua_helper.add_callback(lua, "addVCREffect", function(camera:String,glitchFactor:Float = 0.0,distortion:Bool=true,perspectiveOn:Bool=true,vignetteMoving:Bool=true) 



Lua_helper.add_callback(lua, "addGlitchEffect", function(camera:String,waveSpeed:Float = 0.1,waveFrq:Float = 0.1,waveAmp:Float = 0.1) 


Lua_helper.add_callback(lua, "addPulseEffect", function(camera:String,waveSpeed:Float = 0.1,waveFrq:Float = 0.1,waveAmp:Float = 0.1) 


Lua_helper.add_callback(lua, "addDistortionEffect", function(camera:String,waveSpeed:Float = 0.1,waveFrq:Float = 0.1,waveAmp:Float = 0.1) 


Lua_helper.add_callback(lua, "addInvertEffect", function(camera:String,lockAlpha:Bool=false) 


Lua_helper.add_callback(lua, "addGreyscaleEffect", function(camera:String) 


Lua_helper.add_callback(lua, "addGrayscaleEffect", function(camera:String) 


Lua_helper.add_callback(lua, "add3DEffect", function(camera:String,xrotation:Float=0,yrotation:Float=0,zrotation:Float=0,depth:Float=0) 


Lua_helper.add_callback(lua, "addBloomEffect", function(camera:String,intensity:Float = 0.35,blurSize:Float=1.0)


Lua_helper.add_callback(lua, "addHueShiftEffect", function(camera:String,hueCol:Float = 0, satCol:Float = 0, valCol:Float = 0)


Lua_helper.add_callback(lua, "clearEffects", function(camera:String)


