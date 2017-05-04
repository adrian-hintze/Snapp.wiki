# WIP

One you have [built](https://github.com/Rydion/Snapp/wiki/Building-Snapp) Snapp the next step is to deploy it.


> TL;DR
> * Copy the entire **build** folder to some location
> * Put a copy of the project's **package.json** next to it
> * Zip the file and the folder
> * Decompress the zip wherever you want to have Snapp running
> * Make sure that both node and npm are installed
> * Install production packages: **npm install --only=production**
> * Run the app: **node build/snapp/Snapp.js** *
> * The application is now listening on port **80** and accessible through a browser  
>  
>  \* It's probably better to use a more robust method like [forever](https://www.npmjs.com/package/forever), a [windows service](https://nssm.cc/), etc.

## 1. Gather all relevant files

After building the application you could run it right in that directory, but it is recommended to move the built application to some other directory (or machine).  

You will need to copy the following files and folders from your project root directory:

> build/  
> package.json

Note that you can change the name of the **build** folder to whatever you like, just don't mess with the contents. Ideally it should be called something like **snapp**.

## 2. Installing dependencies

Now that you have the **build** directory and the package.json just copy both to whatever directory you want your application to be running. For example on windows we could have something like:

> C:\snapp\\  
> ├── build\\  
> └── package.json

