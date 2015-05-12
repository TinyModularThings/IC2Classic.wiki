Well Minecraft since 1.5.2 had no longer Texture Files (i mean the big 256x256 pictures),
well IC2 Classic has them and they are also TexturePack compatible.
Why does that work?
Well Immibis used a design (maybe from Minecraft do not know really) that allowed him to load small icons from 1 Big Texture file. 

Well that system had a problem. It allowed only to load the Textures from the ModFile itself (the Jar/Zip depends on the MC version).
What i did, was to make path for the Texture Engine that are valid for it and also adjusting the loading parts to the new System.
And that allows now TextureFiles in IC2 Classic.

That thing has only 1 problem. If there is no Texture File at all either in the Mod or in your TexturePacks the game will crash.