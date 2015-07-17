Welcome to the npdc wiki!

# Environment
## Node

## npm

## gulp

## Browserify

Use a local npm folder to avoid haveing to sudo everything. Add ```prefix=${HOME}/.npm-packages```
 to ```~/.npmrc``` before install.

## JSHint
JSHint is a static code analyzer that help us find errors in code and enforce coding conventions. JSHint is ran in the gulp build process but can also be configured to run on file save in most editors. The configuration for JSHint is located in ```.jshintrc``` in ```npdc-gulp```. JSHint will start looking for this file in the same directory as the file that's being linted. If not found, it will move one level up the directory tree all the way up to the filesystem root. So just symlink this file to your home folder and enable jshint in your editor and you should be all set!

# Application framework

## Angular

# Testing

# Release and deploy