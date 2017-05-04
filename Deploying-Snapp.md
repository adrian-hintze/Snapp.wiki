# WIP

One you have [built](https://github.com/Rydion/Snapp/wiki/Building-Snapp) Snapp the next step is to deploy it.

> TL;DR
> * Copy the entire **build** folder to some location
> * Put a copy of the project's **package.json** next to it
> * Zip the file and the folder
> * Decompress the zip wherever you want to have Snapp running
> * Install production packages: **npm install --only=production**
> * Run the app: **node build/snapp/Snapp.js** *  
>  
>  \* It's probably better to use a more robust method like [forever](https://www.npmjs.com/package/forever), a [windows service](https://nssm.cc/), etc.
