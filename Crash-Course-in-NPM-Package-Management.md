#NPM Packages vs Modules#
* Packages have a package.json in the root dir
* There is usually a single root-level .js file
* There may be more in sub dirs such as lib depending on complexity

##Package.json##
* Meta data about the package
* Tracks dependencies
* Create scripts
* Scripts section defines what to do on start

Simple start and test instructions

     "scripts": {
         "start": "node server.js",
         "test": "node test.js"
     }

* Manually executed from cli via:
                
    `npm start`

    `npm test`
                
##Custom tasks##

    "scripts": {
        "prepublish": "cake build",
        "postinstall": "cake ensure:configuration"
    }

* Custom script executions from cli:

    `npm run prepublish`

    `npm run postinstall`

* Generate a package.json file by running the following within the correct dir structure: 

    `npm init -y`

* Install packages via npm and save as dependencies: 

    `npm install lodash --save`

    `npm i lodash -S`

##Versions##
* Install versions

    `npm i underscore@1.8.2`

    `npm i underscore@1.8.x`

    `npm i underscore@">1.1.0 <1.4.0 || 1.1.0"`

* automatically sets package.json to update to latest by prepending version number with ^
* to install latest version of package use ^1.8.3 for example
* to install latest minor release of major version of package referenced, use ~1.8.3
* to only specify particular version add `--save-exact`
* this just specifies the version number without any prefixes 

    `npm i underscrore@1.8.2 --save --save-exact`


##Dependencies##
* Update dependencies
			
    `npm update --dev`

    `npm update --prod`

    `npm update -g`

* Install packages once globally - use `-g` flag
* Install to dev-dependencies: 

    `npm i lodash -D`

* Check npm installations 

    `npm list --depth 0 --long`

* To remove installations from dependencies:

    `npm un lodash -S`

* If downloaded a 3rd party package.json, simply run `npm i` to install everything

Manually download, build and run log.io
1. git clone repo and cd
2. check package.xml:

	Khaleds-MacBook-Pro:Log.io khaledhussain$ pwd
	/Users/khaledhussain/Workspace/GitHub/Log.io
	Khaleds-MacBook-Pro:Log.io khaledhussain$ cat package.json 
	{
	  "name": "log.io",
	  "description": "Realtime log monitoring in your browser",
	  "version": "0.3.4",
	  "homepage": "http://logio.org",
	  "keywords": ["logs", "monitoring", "realtime", "socket.io", "node.js", "ajax"],
	  "author": "Mike Smathers <msmathers@narrativescience.com>",
	  "contributors": [
	    { "name": "Mike Smathers", "email": "msmathers@narrativescience.com" }
	  ],
	  "dependencies": {
	    "backbone": "~0.9.10",
	    "underscore": "~1.4.3",
	    "jquery": "~1.8.1",
	    "jquery-browserify": "~1.8.1",
	    "socket.io": "~0.9.13",
	    "socket.io-client": "~0.9.11",
	    "express": "~3.0.1",
	    "winston": "~0.6.2",
	    "coffee-script": "~1.4.0"
	  },
	  "devDependencies": {
	    "browserify": "~1.16.6",
	    "less": "~1.3.3",
	    "mocha": "~1.7.4",
	    "chai": "~1.4.0",
	    "sinon-chai": "~2.2.0",
	    "sinon": "~1.5.2"
	  },
	  "bin" : {
	    "log.io-server": "./bin/log.io-server",
	    "log.io-harvester": "./bin/log.io-harvester"
	  },
	  "scripts": {
	    "prepublish": "cake build",
	    "postinstall": "cake ensure:configuration"
	  }
	}
	Khaleds-MacBook-Pro:Log.io khaledhussain$ 


3. install dependencies with `npm i`
4. Manually execute scripts:

           npm run prepublish
           npm run postinstall

###Change versions after modifying packages###

1. Version layout: <major>.<minor>.<patch> eg `1.8.3`
2. increment version number in package.json npm version patch/minor/major
Note: in a git repo, npm makes a commit and tags new version when an increment is made
3. beta versioning (add `-beta` label to version number)
* by convention npm adds label "latest" to all tags
* to apply other labels eg `1.2.0-beta.0` or `1.1.0-alpha.0`

First modify package.json manually to reflect the example formats aforementioned, then:

    npm publish --tag beta

publishes the version but tags as beta