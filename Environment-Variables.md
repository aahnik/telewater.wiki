Telewater needs some variables to run successfully. These can be passed as CLI options as described in [CLI Usage](https://github.com/aahnik/telewater/wiki/Telewater-CLI-usage), or by setting environment variables.

A detailed description is given below:

| Variable name  | Description                                                  | CLI option        |
| -------------- | ------------------------------------------------------------ | ----------------- |
| `API_ID`       | Obtain it from [my.telegram.org](https://my.telegram.org) for your telegram account. | `--API_ID`        |
| `API_HASH`     | Obtain it from [my.telegram.org](https://my.telegram.org) for your telegram account. | `--API_HASH`      |
| `BOT_TOKEN`    | Create a bot account using [@BotFather](https://telegram.me/BotFather) and get its token. | `--token` or `-t` |
| `BOT_USERNAME` | The user name of the bot account you are using.              | `--name` or `-n`  |
| `LOUD`         | Boolean value (`true`/`false`), to control verbosity of logging. | `--loud` or `-l`  |


## How to set environment variables?

In UNIX you can use the `export` statement. Like,

```shell
export VAR_NAME=VALUE
```

Telewater supports the `.env` file. Just create a `.env` file in your current directory (from which you will be running the `telewater` command).

Fill the `.env` file like this:

```txt

```
