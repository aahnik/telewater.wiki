Multiple instances in the same server can be run using a terminal multiplexer like [`gnu-screen`](https://www.gnu.org/software/screen/).

You can define a file called `bots.yml` with the username and token of the bot written in it like this:

```yaml
username: token
username2: token2
# ...
```

## Docker

If you are running using the [docker method](https://github.com/aahnik/telewater/wiki/Install-and-run-using-docker), just [mount](https://docs.docker.com/storage/bind-mounts/) this `bots.yml` file into the container.

Example:

```shell
docker run -v /path/to/bots.yml:/app/bots.yml --env-file .env -it aahnik/telewater
```

If you have installed `telewater` via `pip`, then you can just download and run this script [`entrypoint.py`](/entrypoint.py) 