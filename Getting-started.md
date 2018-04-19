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

## First deployment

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