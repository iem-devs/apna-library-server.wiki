In any nodejs application the dependencies are managed by NPM or Node Package manager, which comes inbuilt in the node runtime. The dependencies are listed in `package.json`, and are usually divided into two types : 

* Normal dependencies - dependencies that will be bundled for every user
* Dev dependencies - dependencies which are needed only for development

To add any new dependency, first we have to identify which category it is in. Testing libraries are usually Dev Dependencies as they are only used for test cases while in development. 

* To install any normal dependency as well as save it into the package.json file, we run this command : `npm install <package_name> --save`
* To install the Dev Dependencies, we use : `npm install <package_name> --save-dev`

In our project we might have to add / remove dependencies in future. This is the initial list of the barebones app as listed in [package.json](https://github.com/iem-devs/apna-library-server/blob/master/package.json)

* [async](https://github.com/caolan/async) - Asynchronous execution helper library
* [body-parser](https://github.com/expressjs/body-parser) - Body parser middleware for Express
* [cors](https://github.com/expressjs/cors) - CORS middleware for Express
* [express](http://expressjs.com/) - Node server library
* [lodash](https://lodash.com) - JS utility library
* [mongoose](http://mongoosejs.com/) - MongoDB JavaScript client

Dev dependencies : 
* [chai](http://chaijs.com/) - Testing assertion library
* [mocha](https://mochajs.org/) - JS Testing framework
* [standard](https://github.com/feross/standard) - JS Code standard
* [supertest](https://github.com/visionmedia/supertest) - REST API testing library