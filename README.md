# Authed

Agent authentication SDK for secure service-to-service communication.

Authed provides a Python SDK and CLI for managing providers, registering agents, generating DPoP-backed interaction tokens, and establishing secure WebSocket channels between agents.

## Features

- CLI-based provider and agent management
- `Authed` SDK initialization and channel manager
- WebSocket channel support via `Channel`
- Built-in message types for agent communication
- Secure request protection and verification
- Environment-based configuration with `.env` support

## Install

```bash
pip install -e .
```

## CLI Quickstart

The package exposes an `authed` command via the console script entrypoint.

```bash
authed init config
authed init setup
authed agents list
```

### Configure the CLI

Use the interactive configuration flow:

```bash
authed init config
```

Or provide credentials directly:

```bash
authed --registry-url=https://api.getauthed.dev --provider-id=PROVIDER_ID --provider-secret=PROVIDER_SECRET agents list
```

### Setup a Provider and Agent

Create a provider and agent automatically:

```bash
authed init setup
```

Use an existing provider when available:

```bash
authed init setup --provider-id YOUR_ID --provider-secret YOUR_SECRET
```

## SDK Usage

### Initialize the SDK

```python
from authed.sdk.manager import Authed

sdk = Authed.initialize(
    registry_url="https://api.getauthed.dev",
    agent_id="YOUR_AGENT_ID",
    agent_secret="YOUR_AGENT_SECRET",
    private_key="YOUR_PRIVATE_KEY_PEM",
    public_key="YOUR_PUBLIC_KEY_PEM"
)
```

### Create a WebSocket Channel

```python
from authed.sdk.channel import MessageType

channel = await sdk.channels.connect_to_agent(
    target_agent_id="TARGET_AGENT_ID",
    websocket_url="wss://target.example.com/ws"
)

await channel.send_message(
    MessageType.REQUEST,
    {"text": "Hello from Authed"}
)

message = await channel.receive_message()
print(message)
```

### Convenience Channel Wrapper

```python
from authed.sdk.channel import Channel, MessageType

channel_wrapper = Channel(
    agent_id="YOUR_AGENT_ID",
    agent_secret="YOUR_AGENT_SECRET",
    registry_url="https://api.getauthed.dev",
    private_key="YOUR_PRIVATE_KEY_PEM",
    public_key="YOUR_PUBLIC_KEY_PEM"
)

channel = await channel_wrapper.open_channel(
    target_agent_id="TARGET_AGENT_ID",
    websocket_url="wss://target.example.com/ws"
)

await channel_wrapper.send_message(
    channel,
    MessageType.REQUEST,
    {"text": "Hello"}
)
```

## Environment Configuration

The SDK supports environment-based configuration via `AuthedConfig.from_env()`.

```python
from authed.sdk.config import AuthedConfig

config = AuthedConfig.from_env()
```

Supported environment variables:

- `AUTHED_REGISTRY_URL`
- `AUTHED_AGENT_ID`
- `AUTHED_AGENT_SECRET`
- `AUTHED_PRIVATE_KEY`
- `AUTHED_PUBLIC_KEY`

## Project Structure

- `authed/` — package source code
- `authed/cli/` — command line interface implementation
- `authed/sdk/` — SDK core, auth flow, channel management
- `pyproject.toml` — packaging metadata

## License

MIT
