# Opol Roadmap

## Feature Set 1: npm Project Initialization

At the end of this feature set, the opol `converge` command will be able to be
invoked from the command line to a simple npm project using an `npm` stack,
specifically a `package.json` file based on configuration in the opol project
definition file. The npm stack will configure npm package meta information such
as package name, author, description, version, etc., all based on information
on the opol project definition file. Additionally, it will configure npm
dependencies and devDependencies based on dependencies configured in the project
definition, as well as merging in any additional npm-package config data specified
in the project definition.

### Iteration 1 - Project Setup

Setup a basic/empty npm project, including transpilation, static analysis, and
unit testing, etc., plus CI.

#### Epic 1 - NPM Project Setup

Items to include:
*   package.json file with project meta - #1
*   gitignore - #2
*   npmignore - #7
*   editorconfig - #3
*   package.json linting - #4
*   javascript transpilation - #5
*   javascript static analysis - #9
*   javascript unit testing - #8
*   javascript unit testing code coverage - #10
*   javascript mutation testing - #11
*   markdown linting - #12

#### Epic 2 - CI Setup

*   Travis CI project configuration - #25
*   travis-ci badge in README - #28
*   yaml linting for travis ci project config - #26

### Iteration 2 - Minimal NPM Stack

This iteration will provide a minimal running example that we can start writing feature tests against.
At the end of this iteration, you should be able to run the `opol converge` command in a directory
containing a basic `opol.def.js` file and get a `package.json` file generated with basic project
meta data as specified in the opol.def.js.



