Straightforward, prepare the following tools, framework, and modules:

1. NodeJS
2. ionic
3. Angular 5

After installing Node.js and `npm` command works on the terminal (Linux/Mac) or Node Command Line (Windows), open the terminal or Node command line. Update Ionic to the latest version using this command.

**> npm install -g ionic@latest**


***

## **1. Create new ionic 3 app**

On the terminal go to Ionic 3 projects folder then type this command to create a new Ionic 3 app.

**> ionic start ionic3-angular5 blank**

Then go to the newly created Ionic app folder.

**> cd ./ionic3-angular5**

Run below command to install the following packages

**> npm install —save-dev typescript@2.4.2**

**> npm install --save @angular/tsc-wrapped**

**> npm install —save @angular/cli**

Always make sure every new Ionic update working properly by run the new created Ionic 3 app first.

**> ionic serve -l**

***

## 2. To test on Android or iOS device, first, update Cordova to the latest version.

> **npm install -g cordova**

Now, remove default generated platform.

**> ionic cordova platform rm android**

**> ionic cordova platform add android**

**> ionic cordova platform rm ios**

**> ionic cordova platform add ios**

To run on the Android.

**> ionic cordova run android**

To run on the iOS device.

**> ionic cordova run ios**







