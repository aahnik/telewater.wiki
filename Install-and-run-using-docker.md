It is assumed that you are familiar with basic `docker` commands.

Make sure you have understood how `telewater` is run by passing certain variables via command-line options or by setting them as environment variables. Read [Telewater CLI usage](https://github.com/aahnik/telewater/wiki/Telewater-CLI-usage) to learn about the telewater CLI.

## Install

Docker should be properly installed and running in your system.

```shell
$ docker pull aahnik/telewater
```

## Configure

Put all your environment variables as described in [Telewater CLI usage](https://github.com/aahnik/telewater/wiki/Telewater-CLI-usage), in a file. Let's say `.env`

The file looks somewhat like this:

```txt
API_ID=23.....1
API_HASH=4929a9ed8...........b09fb7ac1
BOT_TOKEN=1452222220:AAG_...................tbJz3Q8
BOT_USERNAME=yourbotnamebot
```

## Run

Now you can use the `docker run` command, and pass the `.env` file for the `--env-file` option.

```shell
$ docker run -it -d --env-file .env aahnik/telewater
```

## Check

To see if your container is running,

```shell
$ docker ps

```

To see the logs produced by the container,

```shell
$ docker logs 



