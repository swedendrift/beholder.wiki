#BEHOLDER

##Installing Cordova  

###Installing the Cordova CLI  


To install the cordova command-line tool, visit the [Cordova project website](https://cordova.apache.org/) or follow these steps:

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
$ cordova requirements

    `Requirements check results for ios:`
    `Apple OS X: not installed`
    `Cordova tooling for iOS requires Apple OS X`
    `Error: Some of requirements check failed`

###Build the App

Run the following command to build the project:

`$ cordova build ios`

Error ios 10 needs code signing.  There is an unpublished fix that can solve the error.  Tobenefit from this fix, you'll have to install the latest dev version like this

`cordova platform remove ios && cordova platform add https://github.com/apache/cordova-ios.git`

And you need to add a build.json file to your project root that looks like this

`{`
`  "ios": {`
`    "debug": {`
`      "developmentTeam": "YOURTEAMID"`
`    },`
`    "release": {`
`      "developmentTeam": "YOURTEAMID"`
`    }`
`  }`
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

Mongodb will be used as our database.  This can be replaced with any database of your choosing:
$ npm install mongodb —save
Nodemon (optional) will be used to run the Node.js application:
$ npm install nodemon —save-dev


Notes:  we will use mongodb for time stamping  since we can get it from the _id and geo-search

Error ios 10 needs code signing.  There is an unpublished fix that can solve the error.  Tobenefit from this fix, you'll have to install the latest dev version like this

cordova platform remove ios && cordova platform add https://github.com/apache/cordova-ios.git
And you need to add a build.json file to your project root that looks like this

{
  "ios": {
    "debug": {
      "developmentTeam": "YOURTEAMID"
    },
    "release": {
      "developmentTeam": "YOURTEAMID"
    }
  }
}
You can get your Team ID here: https://developer.apple.com/account/#/membership

Now run your build

cordova run ios —device 
 <icon src="res/ios/icon-60@3x.png" width="180" height="180" />
        <!-- iOS 7.0+ -->
        <!-- iPhone / iPod Touch  -->
        <icon src="res/ios/icon-60.png" width="60" height="60" />
        <icon src="res/ios/icon-60@2x.png" width="120" height="120" />
        <!-- iPad -->
        <icon src="res/ios/icon-76.png" width="76" height="76" />
        <icon src="res/ios/icon-76@2x.png" width="152" height="152" />
        <!-- Spotlight Icon -->
        <icon src="res/ios/icon-40.png" width="40" height="40" />
        <icon src="res/ios/icon-40@2x.png" width="80" height="80" />
        <!-- iOS 6.1 -->
        <!-- iPhone / iPod Touch -->
        <icon src="res/ios/icon.png" width="57" height="57" />
        <icon src="res/ios/icon@2x.png" width="114" height="114" />
        <!-- iPad -->
        <icon src="res/ios/icon-72.png" width="72" height="72" />
        <icon src="res/ios/icon-72@2x.png" width="144" height="144" />
        <!-- iPhone Spotlight and Settings Icon -->
        <icon src="res/ios/icon-small.png" width="29" height="29" />
        <icon src="res/ios/icon-small@2x.png" width="58" height="58" />
        <!-- iPad Spotlight and Settings Icon -->
        <icon src="res/ios/icon-50.png" width="50" height="50" />
        <icon src="res/ios/icon-50@2x.png" width="100" height="100" />
        <!-- iPad Pro -->
        <icon src="res/ios/icon-83.5@2x.png" width="167" height="167” />

