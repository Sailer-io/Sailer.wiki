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
