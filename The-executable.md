A quick look at the generated executable by OS. Structure, features and quirks.

## Common

The following is true for **all** versions of the executable.

* Once the project has been loaded Snap's **flag** event will be fired **once**. This means that if your project starts when the green flag is pressed, it will start immediately. This also means that it will only run once.   
Depending on your project, you might want to change the start of the execution to a **"when \<key\> pressed"** block.

* MP3 sounds and other proprietary formats won't work. Check out [this Q&A](https://github.com/Rydion/Snapp/wiki/FAQ:-General#my-sounds-arent-playing-they-work-well-with-snap) for more details.

## Windows

### Structure

> .\<project_name\>/  
> ├── bunch_of_files  
> ├── bunch_of_folders/  
> └── \<project_name\>.exe

You want to ignore everything and execute the \<project_name\>.exe file. Depending on your [UAC](https://en.wikipedia.org/wiki/User_Account_Control) settings, Windows might complain about executing an unknown program. This is normal as the executables are not signed in any way.

### Features

* Windows executables switch to full-screen mode when the F11 key is pressed, just as a browser would. You can press the same key again to exit full-screen mode.
