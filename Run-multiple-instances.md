You can have many ways to do this.

- Deploy to multiple servers.
- Use a terminal multiplexer like [`screen`](https://www.gnu.org/software/screen/) to run `telewater` in separate virtual terminals.
- Run multiple docker containers from the same image.

Depending on how and where you want to run, you can write a small bash/python script to launch multiple instances.

The `API_ID` and `API_HASH` are probably going to stay the same across all the instances. Each instance will have its own `BOT_TOKEN` and `BOT_USERNAME`.