# Introduction

Before we dive into actually creating our addon using lyx, lets get some basic things out of the way!  

It is HEAVILY recommended you understand Garry's Mod Development, or at least the basics, and of course, a good amount of lua. 

### Creating an addon
A reminder to never use your local game to develop client-server communicating addons. There will always be artifacts as they aren't always networked the same. It is recommended you always use a dedicated server, either hosted on a panel or on your local machine.
[How to create a local server](https://wiki.facepunch.com/gmod/Downloading_a_Dedicated_Server)

Once you have your dedicated server, head under the ``garrysmod/addons`` folder and create a new folder. Title it whatever you want your addon to be named (The folder name will never actually affect it's contents, just for organization)

Inside this folder, create these files following this structure
```lua
garrysmod/addons/new_addon -- our addon folder
       lua -- create a folder named "lua"
           lua/autorun -- inside the "lua" folder, create a folder titled "autorun"
               lua/autorun/new_addon_loader.lua -- inside the "autorun" folder, create a file with your addon name and "loader" after.
           lua/new_addon -- inside the "lua" folder, create a folder with your addons name, ex. new_addon
               lua/new_addon/sv -- now inside your "new_addon" folder, create these three folders. They will contain our actual addon code.
               lua/new_addon/sh
               lua/new_addon/cl
```

Once these files have been created, our addon structure should be set up properly; lets continue!

### Using Lyx
Head into the loader file we created earlier. Either ``new_addon_loader.lua`` or whatever your titled it!  
inside this lua file, paste this code. Once pasted, read everything commented.
```lua
do
    local addonName = "new_addon" -- THIS NEEDS TO BE THE NAME OF YOUR ADDON FOLDER, WE NAMED IT "new_addon" EARLIER.

    local createFunc = function()
         lyx.CreateAddon(addonName, Color(199, 83, 54), {"sv", "sh", "cl"}) -- SET THE COLOR OF YOUR ADDON (AFFECTS LOGGING COLOR)  
                                                      -- ASWELL AS ITS LOAD ORDER, don't change if you don't understand.
         new_addon.Loaded = true -- change "new_addon" to whatever your addon folder is named, we named it new_addon.
    end
    if lyx and lyx.Loaded then
        createFunc()
    else
        hook.Add("lyx.Loaded", addonName, createFunc) -- this waits for lyx to load, and creates our addon internally.
    end

    hook.Run("new_addon.Loaded") --- change "new_addon" to whatever your addon folder is named, we named it new_addon.
end

```
Once this code has been pasted, please ensure you change out everything required, or you may have conflicts or issues when coding this addon.  
Let's continue!

### What next?
Now, ``lyx`` has internalized our addon, and it's been registered in the ``!lyx`` panel for us to look at.  

Next, a few things have been created for us by ``lyx`` to use.
* A global addon table
* A simplistic logging system
* A hook for other addons that want to use ours, to ensure our existence (this will be explained later)  

This is where basic Garry's Mod Development knowledge comes into play, but i'll provide some example to assist.  
Within our ``garrysmod/addons/new_addon/lua/new_addon/`` folder, lets create a file titled ``sv_new_addon_main.lua`` 

Now, why did we name the file this way? Well, ``lyx`` reads the first two characters of our files to see what type of file they are!  
sv, cl, and sh, are all read by ``lyx`` and included in their respective fields.  
A file named the same, but ``cl_new_addon_main.lua`` instead, would be included on the client side!   

On top of this, we created those three folders earlier, ``sv, sh, cl`` to contain these files in an organized way.
We also referenced them in the addon loader file so we know which folders to load first. In case you have errors with files not loading before others, you are able to tell ``lyx`` which folders to load first.

Inside this new file, ``sv_new_addon_main.lua``, include
```lua
new_addon = new_addon -- reference the global table created by lyx in the loader file.
lyx = lyx -- reference the lyx library!

new_addon.Logger:Log("this file is loaded!")
```  
Now, if this message prints in the server console, we should be all good to go! Now explore and create something cool!
