# WIP

One you have [built](https://github.com/Rydion/Snapp/wiki/Building-Snapp) Snapp the next step is to deploy it.

> TL;DR
> * Copy the entire **build** directory wherever you want to have Snapp running
> * Put a copy of the project's **package.json** next to it
> * Make sure that both **node** & **npm** are installed
> * Install production packages: **npm install --only=production**
> * Run the app*: **node build/snapp/Snapp.js**
> * The application is now listening on port **80** and accessible through a browser  
>  
>  \* It's probably better to use a more robust method like [forever](https://www.npmjs.com/package/forever), a [windows service](https://nssm.cc/), etc.

1. [Gather all relevant files](https://github.com/Rydion/Snapp/wiki/Deploying-Snapp#1-gather-all-relevant-files)
2. [Putting files in place](https://github.com/Rydion/Snapp/wiki/Deploying-Snapp#2-putting-files-in-place)
3. [Installing Node.js & npm](https://github.com/Rydion/Snapp/wiki/Deploying-Snapp#3-installing-nodejs--npm)
4. [Installing production dependencies](https://github.com/Rydion/Snapp/wiki/Deploying-Snapp#4-installing-production-dependencies)

## 1. Gather all relevant files

After building the application you could run it right in that directory, but it is recommended to move the built application to a different directory (or machine).  

You will need to copy the following files and folders from your project root directory:

> build/  
> package.json

## 2. Putting files in place

Put the **build** directory and the **package.json** into whatever directory you want the application to be running in. It should look like this:

> ./  
> ├── build/  
> └── package.json

## 3. Installing Node.js & npm

If you are deploying on the same machine where you built Snapp yo can skip to the [next step]().

If not, you will need to install them on the new machine also. A bit more information about the process is found [here](https://github.com/Rydion/Snapp/wiki/Building-Snapp#2-installing-nodejs--npm).

## 4. Installing production dependencies

The project depends on some external packages to work properly. We will need to install them by using the following npm command (that's also the reason why we needed to copy the **package.json** file):

> npm install --only=production

After the process is finished we should have the following directory structure:

> ./  
> ├── build/  
> ├── node_modules/  
> └── package.json



