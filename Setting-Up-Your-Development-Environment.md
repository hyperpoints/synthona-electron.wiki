let's talk about how to set up your development environment! 

## Technologies
_basic background knowledge about these technologies is assumed in this wiki_
* [node.js](https://nodejs.org/en)
* [npm (node package manager)](https://www.npmjs.com/)
* [react.js](https://react.dev/)
* [electron.js](https://www.electronjs.org/)
* HTML, CSS, Javascript
* [SASS](https://sass-lang.com/)/[LESS](https://lesscss.org/) CSS pre-processor
* git and github

## Components 
1. the Frontend user interface: https://github.com/synthona/synthona-electron
2. the Backend api and electron elements: https://github.com/synthona/synthona-react-client

## Backend Development Setup 
1. git clone [synthona-electron](https://github.com/synthona/synthona-electron)
2. after that you're going to want to try running `npm install` in both the root directory and in `./src/server/`
3. you might also need to create a .env file in the synthona-electron root directory
4. try to run `npm start`! hopefully it works...if not..hmm. i might need to make a discord for questions
5. more to come on this

## Frontend Development Setup 
1. git clone [synthona-react-client](https://github.com/synthona/synthona-react-client)
2. run `npm install`
3. follow steps to set up the backend if you haven't already. the frontend won't work without synthona-electron running since synthona-electron contains the apis
4. in a running synthona instance (either synthona-electron or a pre-built version of the app) click advanced > show config on the top navigation
5. open that config.json file in your text editor (vscode for example) and change the CLIENT_PORT value to point to whatever your synthona-react-client is going to be running on. by default I believe it's port 3077
6. save and close that file, then restart the backend
7. run `npm start` in synthona-react-client root directory
8. if everything is working your synthona-electron or other backend instance should now be rendering the development synthona-react-client as its UI thanks to us changing that CLIENT_PORT value in the config.json. you can test this by making some changes to some text/copy somewhere and refreshing the page in synthona-electron to see it reflected. it's also possible to develop for the client in a web browser though this is not recommended for most use cases

***

**NOTE:** if you're developing you cannot have multiple versions of the app running. there should be 1 frontend and 1 backend. this includes "production" builds you can only have 1 frontend and 1 backend running at a time for best results. if CLIENT_PORT and SERVER_PORT are pointing to the same value (ex. 4000 for both) that means the backend server is rendering its pre-packaged client from `./src/client/`. but for development purposes we actually want to run the client externally as described above, so we can edit it more easily