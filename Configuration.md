# Configuration
Congratulations, you did the very basic steps to set up the launcher. It's currently on my API'S and I'm pretty sure you want your own right? ;) It's as easy as just updating a few Configs.

### Configuring your Autopatcher
The Launcher has a build-in Autopatcher it allows you to upload Updates if you need to, change things or you wanted to change some Styles. To do so head into the `package.json` which you find in the launchers root folder and edit 
```json   
"repository": {
  "type": "git",
  "url": "git+https://github.com/steevLP/slpmodslauncher.git"
},
```
As you see there is a property called `url`! Create a GitHub Repository and paste the Repos Link instead of the existing one.

### Configuring the Host Path
To even show your Custom Packs you need a Webserver! How you Setup the backend on your Server will be handled on [Setting up your Backend](https://github.com/steevLP/slpmodslauncher/wiki/Setting-up-Your-Backend)! With host Path do i mean the path to your API or JSON File in my case it could be `mods.slpnetwork.tk` or `https://slpnetwork.tk/mods/packs.json` The point is you need a Directory where you Packs are Located and a Json Source where the launcher can read where to call all resources it needs. Add the Path in `assets/config/app.json` and edit 
```json
{
    "host":"http://mods.slpnetwork.tk:3000/pack/all"
}
```
instead of my modding API, you need to paste your JSON source an important thing is, it needs to contain All Packs you created.