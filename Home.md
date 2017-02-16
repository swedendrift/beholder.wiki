#BEHOLDER

##Installing Cordova  

###Installing the Cordova CLI  


Apache Cordova has two development paths: one that is provides a common build environment for all platforms; a second another where the build process is up to you.  There is an tradeoff with features and compatibility.  Since Beholder (for the moment) is simple app on the tracked device, the app only uses the common features available to the managed build.  The following steps are from the Apache Cordova site with my observations and edits. To install the cordova command-line tool, visit the [Cordova project website](https://cordova.apache.org/) or follow these steps:

+ Download and install Node.js. After completing the installation you should be able to invoke node and npm on your command line.

+ Install the cordova module using npm utility of Node.js. The cordova module will automatically be downloaded by the npm utility.

     `$ sudo npm install cordova --save-dev`

###Create the Application

Go to the directory where you maintain your source code, and create a cordova project and create a new app.

     `$ cordova create beholder com.swedendrift.beholder Beholder`

####Create Application Syntax

This creates the required directory structure for your cordova app. By default, the cordova create script generates a skeletal web-based application whose home page is the project's www/index.html file.

     `cordova create path [id [name]]`

###Add Platforms

All subsequent commands need to be run within the project's directory, or any subdirectories:

     `$ cd beholder`

Add the platforms that you want to target your app. We will add the 'ios' and 'android' platform and ensure they get saved to config.xml:

     `$ cordova platform add ios --save`

To check your current set of platforms:

     `$ cordova platform ls`

Running commands to add or remove platforms affects the contents of the project's platforms directory, where each specified platform appears as a subdirectory. you should not edit any files in the platform directory.

####Install pre-requisites for building

To build and run apps, you need to install SDKs for each platform you wish to target. Alternatively, if you are using browser for development you can use browser platform which does not require any platform SDKs.  To check if you satisfy requirements for building the platform:

`$ cordova requirements`
    `Requirements check results for ios:`
    `Apple OS X: not installed`
    `Cordova tooling for iOS requires Apple OS X`
    `Error: Some of requirements check failed`

###Build the App

Run the following command to build the project:

`$ cordova build ios`

Error ios 10 needs code signing.  There is an unpublished fix that can solve the error.  Tobenefit from this fix, you'll have to install the latest dev version like this

`$ cordova platform remove ios && cordova platform add https://github.com/apache/cordova-ios.git`

And you need to add a build.json file to your project root that looks like this

`{`
  `"ios": {`
    `"debug": {`
      `"developmentTeam": "YOURTEAMID"`
    `},`
    `"release": {`
      `"developmentTeam": "YOURTEAMID"`
    `}`
  `}`
`}`

You can get a Team ID here: [https://developer.apple.com/account/#/membership](https://developer.apple.com/account/#/membership)

Now run your build as described below.

###Test the App
The SDK comes bundled with emulators that execute a device image, so that you can launch the app from the home screen and see how it interacts with many platform features. Run the following command such to rebuild the app and view it within the platform's emulator:

`$ cordova emulate ios`

Alternately, you can plug the handset into your computer and test the app directly:

`$ cordova run ios`

###Add Plugins

For the app to access device-level features, you need to add plugins.  Run the following command to install the geolocation plugin that is required for the project.

`$ cordova plugin add cordova-plugin-geolocation`

###Gotchas 
* CORS
* IOS security and http-equiv="Content-Security-Policy”
* Cordova.js is missing!
* Not all functionality is present in each platform - check the docs!

##Installing Node.js Components

The Beholder application uses Node.js/Express for its REST functionality.  You will need to have Node.js and NPM already installed to get started.  After initializing your project with NPM move on to the next step.

###Installing Express.js and other plugins
From the command line, navigate to your application directory and run the following commands:

Express.js will be our web-server:

`$ npm install express —save`

Body-parser (optional) will be used to parse our JSON:

`$ npm install body-parser —save`

Morgan (optional) will be used as our logging tool:

`$ npm install body-parser —save`

**Mongodb** will be used as our database to take advantage of its native geosearch capabilities in the future:

`$ npm install mongodb —save`

Nodemon (optional) will be used to run the Node.js application:

`$ npm install nodemon —save-dev`


Notes:  we will use mongodb for time stamping  since we can get it from the _id and geo-search

