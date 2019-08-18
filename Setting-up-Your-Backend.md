We configured a Path to your Server, but we did not configure your Server. Let's do it.

### Your Servers Structure 
The Launcher is not made to take that one File Structure, but it need at leaste a JSON file or api Path and a Zipfile with your modpack and forge inside. A recommended Structure could be following:
```
Root |
     | -> Mods |
               | -> packs.json
               | -> modpack_name |
                                 | -> modpack.zip
```
The content inside the Json File will need to be as following:
```json
[{
    "id": 1,
    "name": "Your Packs Name",
    "imageLink": "http://yourdomain/path/to/your/modpacks/icon",
    "backgroundLink": "http://yourdomain/path/to/your/modpacks/background_image",
    "packLink": "http://yourdomain/path/to/your/modpacks/pack.zip",
    "gameVersion": "Minecraft Ingame Version",
    "recommended": "Recommended Memory",
    "launcherBody": "<p>Description wich will be shown inside the Launcher</p>",
    "packVersion": "1.0.0"
}]
```
Created and edited your json file? well done let's create your pack.zip
### Creating the Modpacks Zip File
A zipfile can be done in so many different ways important in this case is that your zip contains `bin/forge.jar` and `mods`
inside of `bin` you need to place the forge_universal jar of your wanted Minecraft version and mods is self explanatory.

Aditional things you can add will be configs and basicly everything minecraft adds in your modpack folder.