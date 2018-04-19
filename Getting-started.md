# Get started with Sailer:

All you need to use Sailer is a fresh server using Ubuntu (>=16.04) or Debian (>=8). You can not use OpenVZ, LXC or Docker container, because Sailer uses Docker.

You must use a empty server. Please do not use your personal computer or a server which has other utility.

All commands must be launched by the root user. Sailer works only if you're root. Do not use regular user.

## Installation

Sailer is very easy to install. Simply run this command:

`wget -qO - https://cdn.sailer.io/install.sh | bash`

Or if you want to use CURL:

`curl -fsSL https://cdn.sailer.io/install.sh | bash`

The installation takes about 1 minute if you have a good connection and SSD.

When it's done, run `sailer -v`. If sailer returns its current version, you're good to go.

## Sailer hello world

Let's start with the two demo deployments. First of all, you need to have a subdomain on the container public IP.

Let's take example.net as my domain and 1.2.3.4 as my container public IP. On my DNS, I put a new A redirection of test.example.net and test2.example.net to 1.2.3.4.

So `nslookup test.example.net` (or test2.example.net) gives me 1.2.3.4.

You're ready to deploy your first container.

The repository we'll use is https://github.com/Lelenaic/test-sailer

The sailer deployment command syntax is:

`sailer deploy|d <repoUrl> <domain>`

So my command is:

`sailer d https://github.com/Lelenaic/test-sailer test.example.net`

But it could also be:

`sailer d git@github.com:Lelenaic/test-sailer.git test.example.net`

Let's run it and wait a few seconds (replace the subdomain by your own).

Then, open your browser and let's browse to http://test.example.net (your own subdomain in this case).

Congratulations, you did it! Here is the Sailer hello world.

## Services (hello world #2)

### Introduction

The hello world shows how to deploy simple website, but you probably wants to use databases.

We call these container services. It can be MySQL, MariaDB at this time. But we'll add a few one to the collection (Postgre,  Mongo and more).

A service is a running container with its own network where the main container (your website) is too.

We use environment variables to let your container know information about the service.

There is two variables:

The first one is `YOURSERVICE_HOSTNAME`. So if my service is mysql, the variable name is: `MYSQL_HOSTNAME`.
If I use Mariadb, the variable name is: `MARIADB_HOSTNAME`.

In the container, you can run `echo $MYSQL_HOSTNAME` or any other service, to know the container hostname.

You must use this variable in your website configuration. The database service hostname is random, so you must use this variable to know it.

The second variable is `YOURSERVICE_ROOT_PASSWORD`. Databases all have a root user, here is the password!

So the variable name may be 'MYSQL_ROOT_PASSWORD' or 'MARIADB_ROOT_PASSWORD' for example.

Finally, the database name is always `sailer` (that's not a variable).

### Start using services

I'll deploy a blank Laravel application with a Mariadb database.

Here is the config part about Mariadb:

```
DB_CONNECTION=mysql
DB_HOST="${MARIADB_HOSTNAME}"
DB_PORT=3306
DB_DATABASE=sailer
DB_USERNAME=root
DB_PASSWORD="${MARIADB_ROOT_PASSWORD}"
```

Here is the repository: https://github.com/Lelenaic/test-laravel

You may want to see the Dockerfile or the config file (.env.example).

So let's deploy a new container on the second subdomain we made! (test2.example.net)

For the example, I advise you to pul Docker images before deploying it, as it will be faster.

`docker image pull mariadb`

`docker image pull chialab/php:7.1`

Here is the Sailer command syntax:

`sailer deploy|d <repoUrl> <domain> [--services=service1,service2]`

My command is:

`sailer deploy git@github.com:Lelenaic/test-laravel.git test2.example.net --services=mariadb`

Or it could also be:

`sailer d https://github.com/Lelenaic/test-laravel test2.example.net --services mariadb`

Let's run it and wait a few seconds (replace the subdomain by your own).

Then, open your browser and let's browse to http://test2.example.net (your own subdomain in this case).

Congratulations, you did it! You can know deploy apps with databases.

You can use the Laravel "Register" link (on the top right) and test the database.

## Update

Sailer uses the domain name to identify a deployment. So if you want to update a deployment, just run the exact same command as when you launched it. Don't forget the services option, otherwise, there will be none.
