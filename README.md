# Cognitord

<!-- product-intro-video -->
<a href="https://github.com/awdemos/cognitord/releases/download/intro-video/awdemos-cognitord-intro.mp4?v=3"><img src="https://github.com/awdemos/cognitord/releases/download/intro-video/awdemos-cognitord-preview.gif?v=3" alt="Cognitord intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/cognitord/releases/download/intro-video/awdemos-cognitord-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/cognitord/releases/download/intro-video/awdemos-cognitord-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


Cognitord is a small Rust daemon (version 0.1.0) that reads JSON requests on stdin, forwards them to an Anthropic model endpoint, and writes JSON responses to stdout. It is designed to be run under systemd, where a socket unit hands the connection to the service.

The project is early stage: the whole implementation currently lives in `src/main.rs`.

## What it does

- Accepts one JSON request per line on stdin and writes one JSON response per line to stdout.
- Calls a configured Anthropic API endpoint (base URL, model, token limit, temperature and timeout come from the config file).
- Ships systemd unit files (`systemd/cognitord.service`, `systemd/cognitord.socket`) so it can be started on demand by a local socket.
- Ships a `Dockerfile`, `docker-compose.yml` and helper scripts under `docker/` for running the same stdin/stdout program in a container.

The repository description mentions DSRs (Distributed Semantic Reasoning Systems, a pattern where several reasoning steps are chained and evaluated). The `dspy-rs` dependency that would provide that is commented out in `Cargo.toml`, so the current code does not implement it.

## Prerequisites

- Rust 1.80 or newer, with `cargo` (the minimum is set by `rust-version` in `Cargo.toml`).
- An Anthropic API key, either in the config file or in the `ANTHROPIC_API_KEY` environment variable.
- For the systemd path: a Linux host with systemd, and permission to write to `/etc/systemd/system`.

## Build

```bash
cargo build --release
```

The binary is written to `target/release/cognitord`.

## Configuration

The daemon reads a JSON config file. The original documentation names `/etc/cognitord/config.json` for the systemd service and `~/.claude.settings.json` for command line use; check `systemd/cognitord.service` and `src/main.rs` to confirm which path the build you have actually uses before relying on it.

```json
{
  "anthropic": {
    "api_key": "your-api-key",
    "base_url": "https://api.anthropic.com",
    "model": "claude-3-sonnet-20240229",
    "max_tokens": 1000,
    "temperature": 0.7,
    "timeout_seconds": 30
  },
  "daemon": {
    "log_level": "info",
    "timeout_seconds": 30
  }
}
```

## Install under systemd

1. Build the release binary and copy it somewhere on the host.
2. Create the config file the unit file points at, and give it permissions that keep the API key readable only by the service user.
3. Install the units and start the socket:

```bash
sudo cp systemd/cognitord.service systemd/cognitord.socket /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now cognitord.socket
sudo systemctl status cognitord.socket
```

Open `systemd/cognitord.service` and `systemd/cognitord.socket` and check `ExecStart`, `ListenStream` and any configuration path before enabling them; the unit files are the authority on where the socket lives and which config file is passed in. If you prefer to run the service directly instead of through socket activation, start `cognitord.service` rather than `cognitord.socket`, but do not enable both at once.

## Using it

The program speaks JSON lines over stdin and stdout, so it works the same way whether it is started by systemd, by Docker, or by hand:

```bash
echo '{"input": "Hello", "request_id": "test-001"}' | cognitord
```

If you installed it under systemd with a listening socket, send the same line to that socket instead (for example with `nc -U`), using the `ListenStream` path from `cognitord.socket`.

Request fields documented so far: `input` (the text to send) and `request_id` (echoed back in the response). The response shape has changed between revisions, so run one request and read the output rather than trusting a sample here.

## Docker

The container runs the same stdin/stdout program.

```bash
# Build the image
docker build -t cognitord .

# Interactive session
docker run -it --rm -e ANTHROPIC_API_KEY=your-api-key cognitord interactive

# Container test script
docker run --rm -e ANTHROPIC_API_KEY=your-api-key cognitord test
```

`docker/test-docker.sh` and `test-docker.sh` in the repository root wrap the image build and run steps; read them before use to see what they invoke. `docker-compose.yml` defines the service and any test setup.

Note that passing `ANTHROPIC_API_KEY` with `-e` on the command line makes the key visible in the process list on the host. Use an env file or a secret store if that matters.

## Development

```
src/main.rs          daemon implementation
systemd/             service and socket units
docker/              entrypoints, example config, test script
templates/           templates used at runtime
memory/              project notes and checklists
Cargo.toml           package manifest
Dockerfile           container build
docker-compose.yml   container orchestration
```

Run the tests with:

```bash
cargo test
```

`target/` holds build output and should not be edited or committed.

## License

MIT. See `LICENSE`.
