A simple and good way to run different instances of `telewater` is to use different servers. Just deploy several [Heroku apps](https://github.com/aahnik/telewater#deploy) or [Digital ocean apps](https://github.com/aahnik/telewater/wiki/Deploy-to-Digital-Ocean).


## Advanced


Multiple instances in the same server can be run using a terminal multiplexer like [`gnu-screen`](https://www.gnu.org/software/screen/).

You can define a file called `bots.yml` with the username and token of the bot written in it like this:

```yaml
username: token
username2: token2
# ...
```


If you are running using the [docker method](https://github.com/aahnik/telewater/wiki/Install-and-run-using-docker), just [mount](https://docs.docker.com/storage/bind-mounts/) this `bots.yml` file into the container.

Example:

```shell
docker run -v /path/to/bots.yml:/app/bots.yml --env-file .env -it aahnik/telewater
```

If you have installed `telewater` on your host machine via `pip`, then you can just download and run this script [`entrypoint.py`](https://github.com/aahnik/telewater/blob/main/entrypoint.py). The script must lie in the same directory as your `.env` and `bots.yml`.

 