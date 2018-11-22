## Contents

- [Prerequisites](#prerequisites)
- [Introduction](#introduction)
- [Config](#config)
- [Starting Play](#starting-play)
- [Starting `webpack-dev-server`](#starting-webpack-dev-server)
- [Setting Up NGINX](#setting-up-nginx)
  + [Support-specific Setup](#support-specific-setup)
    * [Update Your Hosts File](#update-your-hosts-file)
    * [Run Support's NGINX Setup Script](#run-supports-nginx-setup-script)
  + [NGINX Error Messages](#nginx-error-messages)
    * [When Stopping/Reloading NGINX](#when-stoppingreloading-nginx)
    * [When Starting NGINX](#when-starting-nginx)

## Prerequisites

install nvm
* `nvm install 8.11.1`
* add nmv path to `~/.profile` as instructed, create `~/.profile` if it doesn't exist
* `nvm use`

## Introduction

In local development, the base app server has two layers of proxy sitting on top it:

1. Play/Scala app server - the main app server, accessed at http://localhost:9210/ (this will appear as a blank page)
2. `webpack-dev-server` - a proxy providing compilation of client-side code and auto-refreshing, accessed at http://localhost:9211/
3. Nginx - a proxy adding HTTPS and a unified `.thegulocal.com` domain with other Guardian projects, accessed at https://support.thegulocal.com/uk

You need all 3 of these running to have a working development environment, **which you access in your browser at https://support.thegulocal.com/uk**.

## Config

This project uses shared config from the [support-config](https://github.com/guardian/support-config) library, as well as pulling in private config from S3.

Download config from S3: 

```
aws s3 cp s3://membership-private/DEV/support-frontend.private.conf /etc/gu/support-frontend.private.conf --profile membership
```

In `/conf/DEV.public.conf`, if while developing locally you are not relying on Identity API in CODE you can set 
`identity.useStub=true` to get stubbed responses. 

## Starting Play

Install [sbt](http://www.scala-sbt.org/download.html), and start the [Play server](https://www.playframework.com/)
running on port 9110, hot-reloading the server-side code:

```
sbt devrun
```

## Starting `webpack-dev-server`

Install [yarn](https://yarnpkg.com/lang/en/docs/install/). In order to run support-frontend, you need at least yarn version `1.0`.
Once yarn is installed, download client-side dependencies with:

```
yarn install
```
 
You can then start the `webpack-dev-server` proxy on port 9111, hot-reloading the client-side code:

```
yarn devrun
```

If you want to serve the assets without the `webpack-dev-server` proxy (to closer match Production)
you can run this instead:

```
yarn build-prod
```

then hit the Play server directly at http://localhost:9210/.

## Setting up NGINX

Support™ depends on Identity, so **you'll need to perform the**
[**Nginx setup for identity-platform**](https://github.com/guardian/identity-platform/blob/master/nginx/README.md)
**first**, before you do anything else.

### Support-specific setup

#### Update your hosts file

Add the following local development domain to your hosts file in `/etc/hosts`:

```
127.0.0.1   support.thegulocal.com
```

#### Run Support's Nginx setup script

Run the Support-specific [setup.sh](setup.sh) script from the root
of the `support-frontend` project:

```
./nginx/setup.sh
```

The script doesn't start Nginx. To manually start it run `sudo nginx` or `sudo systemctl start nginx`
depending on your system.

### NGINX error messages

nginx has some unhelpful error messages. Here are some translations:

#### When stopping/reloading nginx
```
nginx: [error] open() "/usr/local/var/run/nginx.pid" failed (2: No such file or directory)
```

This means nginx is **not running**. And `nginx -s reload` will not automatically start nginx if it's not running.

#### When starting nginx
```
nginx: [emerg] bind() to 0.0.0.0:8080 failed (48: Address already in use)
```

This means nginx is **already running**.