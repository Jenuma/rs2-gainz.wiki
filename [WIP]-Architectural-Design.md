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

### Notes
nodejs - v4.5.0 LTS

yeoman scaffolding: npm install -g yo gulp-cli generator-angular-fullstack

updated npm with: npm install -g npm

mongodb - Windows Server 2008 R2 64-bit and later, with SSL support x64 (3.2.9)

	Setup data/db folder for MongoDB. Default for Windows is C:\data\db

	To run MongoDB server, run mongod.exe located in MongoDB\Server\3.2\bin (should say waiting for connections)

	If you put your data\db folder outside of the default location, you have to run mongod.exe with option --dbpath "<PATH>"

	To run MongoDB client, run mongo.exe also located in MongoDB\Server\3.2\bin

Robomongo - https://robomongo.org/ - a GUI admin client for mongodb, v0.9.0 RC9

node-gyp: npm install node-gyp

	Then, for Windows: npm install -global --production windows-build-tools


optional:

Brackets -> neon theme

cmder -> console emulator for windows

### Angular Tips
Angular has to be loaded on your page before your script file containing your controllers!