<p align="center">
  <img src="https://raw.githubusercontent.com/diodemusic/memento-kv/main/assets/logo.png" alt="memento-kv logo" width="400">
</p>

# memento-kv

memento-kv is a Redis compatible key value store server.

`redis-cli`, `redis-py` and other Redis clients can talk to it without any changes.

## Development

You'll need [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/diodemusic/memento-kv.git
cd memento-kv
uv sync
uv run pytest
```

## License

MIT. See [LICENSE](LICENSE).
