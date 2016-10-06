All architectural design decisions will be worked out here for the time being so we have a place to look at the evolution of the design whenever is convenient. When these decisions are finalized, this will likely become a "getting started" guide or something of that nature.

## Technologies
Right now we are thinking about employing MEAN stack for this application. MEAN consists of:
- [MongoDB](www.mongodb.org) - a free, open-source, cross-platform, document-oriented (NoSQL) database
- [Express](expressjs.com) - a free, open-source, lightweight server framework for Node.js
- [AngularJS](angularjs.org) - an open-source, JavaScript-based front-end web application framework
- [Node.js](nodejs.org) - an open-source, cross-platform JavaScript runtime environment

The thought process behind choosing this stack is that everything is free, open-source, cross-platform, and supports JavaScript, meaning any code we have to write can be in a single language.

## Tutorials
I'm going to place various tutorials here as I use them, if they're any good.

### MongoDB
- <http://www.tutorialspoint.com/mongodb/index.htm> - Working through this one now. It's got some grammatical errors but so far it's informative.

### Express
- No tutorials thus far.

### AngularJS
- <http://campus.codeschool.com/courses/shaping-up-with-angular-js> - This tutorial has been very good so far. Most other Angular tutorials I've found have not been.
- <https://github.com/mgechev/angularjs-style-guide#directory-structure> - Angular Best-Practices Guide
- <https://github.com/angular-app/angular-app> - Sample Angular App

### Node.js
- No tutorials thus far.

## Setting Up Your Environment
You may want to work in a virtual environment so all of this is more controllable, but that's totally up to you. I'm considering Linux simply because it's free and lightweight.

1. Download and install [Node.js v4.5.0 LTS](https://nodejs.org/en/download/).
2. Now that you have Node, you can update npm (a package manager for Node):  
`npm install -g npm`
3. Download and install [MongoDB v3.2.9](https://www.mongodb.com/download-center#community).
4. Create `/data/db` directory for MongoDB. Default for Windows is `C:\data\db`.
5. To run MongoDB server, run `mongod.exe` located in `MongoDB\Server\3.2\bin`. It should tell you it is waiting for connections. If you put `data/db` somewhere other than the default location, you have to run `mongod.exe` with option `--dbpath <PATH>`. This will have to be running anytime you want to manipulate the database so it might be worthwhile to have it run on startup, especially if you're not using the default path.
6. To run the MongoDB client, run `mongo.exe`, also located in `MongoDB\Server\3.2\bin`. This CLI will allow you to manipulate your database and documents. I recommend also installing [Robomongo v0.9.0 RC9](https://robomongo.org/download). This is a graphical interface which makes working with your data infinitely easier.
7. If you want to try to get ahead and work with Yeoman (not required, it just may make things easier on us down the road), make sure you install node-gyp, Node's compiler for native add-ons:  
`npm install node-gyp`
8. For Yeoman: You also need several tools according to your operating system. See [here](https://github.com/nodejs/node-gyp#installation) for details.
9. For Yeoman: Navigate to the folder you want your project to reside in and run `npm install -g yo gulp-cli generator-angular-fullstack`. This will generate the scaffolding for the project. You'll be asked several questions along the way about what technologies you want to use for things like testing. I'm not sure which ones of these we'll be using yet, so you can accept the defaults for now or choose them according to preference. More information about scaffolding with Yeoman can be found [here](http://angular-fullstack.github.io/generator-angular-fullstack/Getting_Started/Prerequisites.html).
10. You will need some sort of IDE to work on your files with. I recommend [Brackets](http://brackets.io/) because of the extensions, portability and live preview mode. Of course something like [Notepad++](https://notepad-plus-plus.org/) should suffice as well.
11. Optional: While in Brackets, grab a theme you like from File>Extension Manager for some motivation. I recommend the Dark/Neon theme.
12. Optional: If you're developing on Windows, I recommend looking into [cmder](cmder.net). It's a terminal emulator to replace Command Prompt/Power Shell with. Get the version with Git included if you plan on using command line git (which you will probably have to do at some point).
13. Optional: If you opted to download cmder for Windows command line, you might also consider downloading the "Open in cmder" extension via Brackets' extension manager. This will add a "Open in cmder" option to the right-click context menu so you can quickly open a CLI to your project path. I was hoping for an integrated terminal in Brackets but I haven't found one yet. If you happen to, please let me know.
14. Speaking of Git, you'll need some way to interface with this repo. If you just download Git (or cmder) you can work entirely through the command line, though this takes some getting used to. I'll keep a WIP guide to Git [here](https://github.com/Jenuma/rs2-gainz/wiki/Git-Crash-Course), or you can look up some tutorials on your own. If the command line seems too daunting, there are graphical interfaces available such as [GitHub Desktop](https://desktop.github.com/), which still allows you to use the command line when you need it, or [GitKraken](https://www.gitkraken.com/), which is entirely graphical.

### Misc Tips
- Angular has to be loaded on your page before your script file containing your controllers! Put the script tag for Angular before your script tag for your personal scripts. Some people recommend putting your personal scripts in the body tag rather than the head, but I dislike that approach personally.
- I set up a custom data directory for MongoDB. This is a pain to run manually every time you want to test an application, so I made a batch file:  
`start "mongod" mongod.exe --dbpath <path>`  
Just create a file called "mongod.bat" and paste the above command in, save, and double-click on it to launch the server.
- [When to use `ng-include` versus directives](http://stackoverflow.com/questions/24171893/angularjs-nginclude-vs-directive)
- [How to avoid Scope Soup in Angular](http://www.technofattie.com/2014/03/21/five-guidelines-for-avoiding-scope-soup-in-angular.html)