In order to develop for _scroblr_, you will need to install and configure node.js. Instructions for installing node.js on your machine can be found at [http://nodejs.org](http://nodejs.org). _scroblr_ uses node for handling dependencies with npm and executing tasks such as JavaScript pre-processing, minification, and linting.

Once node is installed, you will need to globally install [browserify](http://browserify.org/) and the [grunt](http://gruntjs.com/) command-line interface. From a terminal, type the following commands.

    $ npm install -g browserify
    $ npm install -g grunt-cli

Now you're ready to clone the source code and build the project.

    $ git clone https://github.com/cgravolet/scroblr.git
    $ cd scroblr
    $ npm install
    $ grunt build

The build process will create a `build` folder in the root directory of the project. Inside of that directory are separate copies of the _scroblr_ extension, one for Chrome, and another for Safari.

To install the development copy of _scroblr_ for Chrome, go to Preferences->Extensions and make sure the 'Developer mode' checkbox is checked in the upper right corner. Click the 'Load unpacked extension...' button and navigate to your `scroblr/build/scroblr.chrome` directory and click 'Select'.

__Tip:__ While developing, you can use the `grunt watch` command to run a process that will listen for changes to any JavaScript or CSS files and automatically run the build task for you.