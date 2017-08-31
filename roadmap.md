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

#### Epic 3 - Acceptance Tests

*   Create a do-nothing cli for opol - #32
*   Create an acceptance test for the cli - #33
*   Run acceptance tests from CI - #34

### Iteration 2 - Minimal NPM Stack

This iteration will provide a minimal running example that we can start writing feature tests against.
At the end of this iteration, you should be able to run the `opol converge` command in a directory
containing a basic `opol.def.js` file and get a `package.json` file generated with basic project
meta data as specified in the opol.def.js.

The motivation for this iteration is two-fold: a) so I can get _something_ running; b) so I can focus on
the generation of the package.json file without worrying about setting up the infrastructure for the
entire thing. This will also allow me to get some feature tests running (and passing), that should
remain valid going forward, so when I do start impelementing the infrastructure, I'll have a benchmark
to make sure I'm not breaking stuff.

#### Required Work

*   Create an npm "stack" that exports a function to generate a package.json file based on configuration object.
*   Load configuration object from `opol.def.js`
*   Implement "converge" cli command to run stack with config from file if and only if the npm stack is specified, err
    otherwise for unknown stack.
*   Add feature test to verify the generated file.

#### Epic 1 - 

### Iteration 3 - Introducing Some Services

Here, we're going to start refactoring a bit to introduce a bit of infrastructure that will give us the leverage
we need to continue adding functionality to the app.

In this iteration, we'll create a service to provide information from the opol project definition (the file `opol.def.js`),
and refactor the npm stack to make use of this service, instead of expecting the configuration object to be passed in directly.

We will also be moving more towards the "converge" concept, in that we can update the existing state of the project directory
as necessary, instead of simply overwriting everything. Towards this end, we'll be creating a JSON-file-writer service, which
will provide an API for defining traits about a JSON formatted file which must be true when the converge is complete. For instance,
"the file must have a property 'foo.bar.trot' with value equal to 15", and "the file must be pretty-printed with an indent of 2 spaces",
and "the elements of 'foo.bar.trot' must be sorted alphabetically", etc. We will then refactor the npm stack to leverage this
service instead of generating the package.json file directly. This will allow the npm stack to ensure the required elements of the
package.json file are correct, without necessarily overwriting any custom changes the user has made. If that's desirable.

### Iteration 4 - Basic Infrastructure

Here we'll be going even further into developing the infrastructure by setting up the execution stages of the `converge` command
and refactoring the NPM stack into a proper stack.

The stages are:
*   declaration
*   setup
*   definition
*   verification
*   manifestation

In declaration, stacks are executed in arbitrary order (or in parallel) to report what services they want and what services they
provide. Once all this is known, the Overlord will determine the dependency graph for all stacks and verify that the dependency graph
is valid (that means, no cycles, and no unmet dependencies).

In setup, stacks are executed in top-down order with each stack actually creating and returning their services, leveraging as necessary
the services from parent stacks that they said they want.

In definition, stacks are executed in _bottom-up_ order with the stacks they require (as well as their own stacks which they registered
in the _setup_ phase) to actually define the desired state of the project. For instance, the `npm` stack during this phase will use the
`json-file-writer` service to define how the `package.json` file should be. Child (dependent) stacks of `npm` may have previously leveraged
services provided by the `npm` stack to specify things like the dependencies they want to include in `package.json` or additional configuration,
such as `babel` configuration to include.

In verification, stacks are executed _top-down_ and have a chance to register warnings and errors with the state of the system.

In manifestation, stacks are executed _bottom-up_ to actually converge the project directory to the intended state. For instance, the
`json-file-writer` service would actually generate the specified files as required. In a hypothetical dry-run of the `converge` command,
this step would be skipped.

So in this iteration, we will implement an `Overlord` class that knows how to execute these 5 stages, and refactor the existing `npm` stack
to support these five stages.

#### Required Work

This list is not yet complete:

*   Build stack dependency tree
    *   Ensure all dependencies are satisfied
    *   Ensure there are no cycles
    *   Determine order of stacks from graph
*   Refactor npm stack to support 5 stages.
*   Implement Overlord class to implement 5 stages.

#### Unsolved Design Problems

"Core" services like the json-file-writer and opol-project-def-data need to be supplied by something. We could have a set of built-in
services that opol provides directly, absent of a stack to supply them. Or we could do the same but actually have an implicit "core" stack
that's always provided implicitly (or as needed). Or, we could put them into stacks, and allow stacks to declare, statically, what other stacks
they require. I think that might be breaking the service model though (tell me what services you need, and I'll figure out how to get them, with
input from ther user's config). Or we could make it explicit: build a stack for it and make the user put it in their config, so
that, e.g., the npm stack depends on the "file" stack. We could maybe take a hybrid and have a set of core service implementations that will
be provided if needed, but if the user wants a different implementation of the service, they can specify a stack that provides it.

The opol-project-def-data service breaks the mold though, because no stack can provide that without getting the information
from the Overlord directly. Unless we make that part of the API we pass in, maybe it doesn't need to be a real service. Or it could be
a real service by an exception.
