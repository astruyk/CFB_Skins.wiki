The skins for the vehicles can be used in your maps without requiring the actual mod to be installed. This lets you use the skins in missions on public servers without needing clients to download anything ahead of time.

# Grab the source textures and put them in your mission folder

You'll need to download the source textures and put them somewhere in your mission folder (for the purposes of these instructions I will assume you put them in a folder called `.\cfb_skins\` in the root of your mission folder.

The textures packed into the mod can be pulled down directly from here:
* CH-148 Cyclone
  * [CH148_0](https://github.com/astruyk/CFB_Skins/raw/master/src/%40CFB_Skins/addons/cfb_skins/CH148_0.paa)
  * [CH148_1](https://github.com/astruyk/CFB_Skins/raw/master/src/%40CFB_Skins/addons/cfb_skins/CH148_1.paa)
  * [CH148_2](https://github.com/astruyk/CFB_Skins/raw/master/src/%40CFB_Skins/addons/cfb_skins/CH148_2.paa)
* CH-146 Griffon (both armed and unarmed use same texture file)
  * [CH146_0](https://github.com/astruyk/CFB_Skins/raw/master/src/%40CFB_Skins/addons/cfb_skins/CH146_0.paa)

So, for example if you were reskinning the Mohawk to use the Cyclone skin you would download those 3 files into your folder and have the following:
```
.\mission.sqm
.\cfb_skins\CH148_0.paa
.\cfb_skins\CH148_1.paa
.\cfb_skins\CH148_2.paa
```

# Place the base helicopter in the mission

Simply drop down the vehicle that the skin is to be applied to in the editor.

The vehicles are:
* CH148 Cyclone place an AAF Mohawk
* CH146 Griffon place an AAF Hellcat
  * You can place the armed or unarmed version as desired, the same skin works with both.

Note: It is recommended to place EMPTY vehicles and add crew later if necessary - that way you don't accidentally end up creating enemy units on the field. If you use the mod version then you don't have to worry about this since they're automatically set to be on the Blufor side.

# Assign the texture to the object

In the 'init' field for the placed object, enter the following for each texture to apply to the vehicle:

For the CH-146 Griffon:
```
this setObjectTexture [0, ""cfb_skins\CH146_0.paa""];
```

For the CH-148 Cyclone:
```
this setObjectTexture [0, ""cfb_skins\CH148_0.paa""]; this setObjectTexture [1, ""cfb_skins\CH148_1.paa""]; this setObjectTexture [2, ""cfb_skins\CH148_2.paa""];
```

# Start the mission

That's it. You should be able to start the mission and see the skins applied to the vehicles.

Note: If your mission uses a custom respawn script for the vehicles that you will have to do additional work to make sure the new skins are applied after the vehicle is re-created. It is recommended to use the `setObjectTextureGlobal` command for this since it will work with JIP players and only needs to be done on the server. You should contact whoever set up the mission for help.