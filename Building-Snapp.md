If you want to build the project the first step is to get the code on your computer. Preferably use git to clone the repository. Alternatively just download the entire project as a zip file.  
  
The entire project build is based around [node](https://nodejs.org/en/) and [npm](https://www.npmjs.com/). If you know how to use these tools just read the short guide. If not there's also a longer, more detailed guide available, but it is strongly advised that you check out the [npm docs](https://docs.npmjs.com/) before starting.


 ## I know what I am doing. Cut to the chase.

The package.json defines the entire build project using several scripts, the packages are also neatly divided into development and production.  
  
Once you have installed the necessary packages, if you just want to build the entire thing (copy necessary files, compile client code and transpile server code) just execute the build script (npm run build). If you are tinkering around with the code check the package.json and you will find several other scripts that only execute part of the build process.  
  
The s

Everything will end up in the build folder.

 you shouldn't need any extra help, just know that the npm script you gotta run is build (npm run build). The complete build will be in the **build** folder.