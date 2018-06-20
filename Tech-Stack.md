In the following diagram it is possible to see the entire ecosystem of the support platform:

![Tech Stack Diagram](https://github.com/guardian/support-frontend/blob/master/wiki-images/support-platform.png)

Inside `support-frontend` you will find the code which runs in the reader's browser and in the application server. Please bear in mind that `support-frontend` should not have external dependencies.

The pieces that make up `support-frontend` are:

## Frontend

* autoprefixer
* babel
* eslint
* jest
* preact
* redux
* flow
* sass
* Google tag manager and ophan for tracking
* raven (sentry)

## Backend

* Scala
* Play

## Tools

* npm registry
* npm scripts
* sbt
* webpack
* yarn