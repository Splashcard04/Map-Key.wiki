# Install
in a terminal, run 
```powershell
npm i mapkeyjsm
```
this will copy the files to your `node_modules` directory
# Importing
to import certain classes and functions, put this at the top of your script along with the JSM import
```js
const { } = require(“mapkeyjsm”)
```
then add functions and classes that you would like to use into the curly braces
```js
const { despawner, logFunctions, playerAnimation } = require(“mapkeyjsm”)
```
# Documentation