# Architectural Design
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

### Node.js
- No tutorials thus far.

## Setting Up Your Environment
You may want to work in a virtual environment so all of this is more controllable, but that's totally up to you. I'm considering Linux simply because it's free and lightweight.

1. Download and install [Node.js v4.5.0 LTS](https://nodejs.org/en/download/).
2. Now that you have Node, you can update npm (a package manager for Node): `npm install -g npm`
3. Download and install [MongoDB v3.2.9](https://www.mongodb.com/download-center#community).
4. Create `/data/db` directory for MongoDB. Default for Windows is `C:\data\db`.
5. To run MongoDB server, run `mongod.exe` located in `MongoDB\Server\3.2\bin`. It should tell you it is waiting for connections. If you put `data/db` somewhere other than the default location, you have to run `mongod.exe` with option `--dbpath <PATH>`. This will have to be running anytime you want to manipulate the database so it might be worthwhile to have it run on startup, especially if you're not using the default path.
6. To run the MongoDB client, run `mongo.exe`, also located in `MongoDB\Server\3.2\bin`. This CLI will allow you to manipulate your database and documents. I recommend also installing [Robomongo v0.9.0 RC9](https://robomongo.org/download). This is a graphical interface which makes working with your data infinitely easier.
7. If you want to try to get ahead and work with Yeoman (still pretty confusing to me at the moment, to be honest), make sure you install node-gyp, Node's compiler for native add-ons: `npm install node-gyp`
8. You also need several tools according to your operating system. See [here](https://github.com/nodejs/node-gyp#installation) for details.
9. to be continued...


yeoman scaffolding: npm install -g yo gulp-cli generator-angular-fullstack

	Then, for Windows: npm install -global --production windows-build-tools


optional:

Brackets -> neon theme

cmder -> console emulator for windows

### Angular Tips
Angular has to be loaded on your page before your script file containing your controllers!