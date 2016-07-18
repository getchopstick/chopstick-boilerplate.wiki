## Installation Via Automated Script

For automated install just run `sh install.sh` from the project root.
This will check if package managers are installed and download required packages for you. If you prefer to do it manually, please see manual installation.

## Manual Installation

You only need to do this once in a new project.
First, `cd` into the project root (where this file is).
Install [bundler](http://bundler.io) and the necessary Ruby dependencies:

    gem update --system && gem install bundler
    bundle install

Install [bower](http://bower.io) and the necessary JavaScript dependencies:

    npm install -g bower
    bower install

Install [gulp](http://gulpjs.com/) and the necessary gulp dependencies:

    npm install -g gulp
    npm install