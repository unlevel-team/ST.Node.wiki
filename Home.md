# SomeThings Node wiki!
Open source IoT network and framework...


## About ST Node

'ST Node' is the part of the 'ST system' where 'ST Engines' are connected.

Is remotely managed by the 'ST Server' using control messages over 'ST Network'.


> [SomeThings Server](https://github.com/unlevel-team/ST.Server) [(wiki)](https://github.com/unlevel-team/ST.Server/wiki)
> 
> [SomeThings Engines](https://github.com/unlevel-team/ST.Engines) [(wiki)](https://github.com/unlevel-team/ST.Engines/wiki)
> 
> [SomeThings Network](https://github.com/unlevel-team/ST.Network) [(wiki)](https://github.com/unlevel-team/ST.Network/wiki)


## How to

1. Install required NodeJS modules 
 `npm install`

 `npm install --production` for production environments... 

2. Only sometimes... update required NodeJS modules 
 `npm update`

 `npm update --production` for production environments... 

3. Update configuration (or not) 
at `conf/nodeconfig.json`

4. `npm start`
CLI (ctrl+C to exit) {Not a good idea: read notes}

<pre>
program arguments (with --)...

- configfile
  Configuration file for node
  (ex: npm start --configfile conf/nodeconfig-2.json)

</pre>

* exit: for shutdown Node


### How to dev...

1. `npm run startdev` for run the ES6 code at `/lib`

2. `npm run toES5` for transpile to ES5 at `/lib_es5`

3. `npm run start` for run the ES5 code at `/lib_es5`

4. `npm run jsDocs` for generate code documentation into `/jsdoc_out`


### Notes

* Robot of **CylonJS library** working as sensor or actuator is done usign extensible classes SensorEngine or ActuatorEngine.
* The Mini-CLI of STnode has anormal behaviour because of the **CylonJS keyboard driver** is used for sensor tests...
* The **correct methods for close the Node** are the CLI command "exit" or receive a shutdown control message from server... 
* There could be problems if closed with Crtl+C due to third party processes like CylonJS Robots (keyboard driver).


## Documents
* [SomeThings documents (bitbucket.org)](https://bitbucket.org/unlevel/st-documents)

### Logic diagrams

[ST Node components diagram (Layers 1 & 2)](https://drive.google.com/file/d/0B1HZESdjmulKUWlVZzBqaFd6MDA/view?usp=sharing)

[ST Node class diagram](https://drive.google.com/open?id=0B1HZESdjmulKM2c0V1RGdmgtaG8)


## References

* [cylonjs](https://cylonjs.com/)

*  [IBM developer recipes for devices... (developer.ibm.com)](https://developer.ibm.com/recipes/tag/device/)


## Related projects

* [Web of Things Framework for NodeJS (github.com)](https://github.com/w3c/web-of-things-framework)
