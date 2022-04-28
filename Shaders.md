# Sprite shaders.

We brought back shaders from older versions of Psych Engine. So you can add some shaders to sprites by using luas. If you can't understand this, check source code.
Here's functions:

**makeLuaShaderSprite(tag:String, shader:String, x:Float, y:Float, optimize:Bool=false)**

Spawns lua shader sprite with selected shader and tag.
* `tag` can be camera object (camHUD, camGame) or other objects.

**addChromaticAbberationEffect(tag:String,chromeOffset:Float = 0.005)**

Adds chromatic abberation effect to selected object (tag) with selected offset
* `tag` can be camera object (camHUD, camGame) or other objects.