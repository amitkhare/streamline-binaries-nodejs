# StreamLine Node.js Binaries

Pre-built Node.js binaries for Android arm64 (aarch64), extracted from Termux packages.

## Available Versions

| Version | Type | Size | Date |
|---------|------|------|------|
| 25.2.1 | Latest | 16.3 MB | 2025-01-04 |
| 24.12.0 | LTS (Jod) | 16.2 MB | 2025-01-04 |

## Usage

These binaries are used by StreamLine IDE's built-in Node Version Manager (nvm).

### Manual Download

```bash
# Download from releases
curl -LO https://github.com/amitkhare/streamline-binaries-nodejs/releases/download/v24.12.0/node-v24.12.0-android-arm64.tar.gz

# Extract
tar -xzf node-v24.12.0-android-arm64.tar.gz

# Run
./bin/node --version
```

## Package Contents

Each archive contains:
```
bin/
  node          # Node.js binary
lib/
  node_modules/
    npm/        # npm package manager
    corepack/   # Corepack (pnpm, yarn manager)
```

## Source

Binaries are extracted from official [Termux packages](https://packages.termux.dev/apt/termux-main/pool/main/n/nodejs/).

## API

`versions.json` provides metadata for programmatic access:
```json
{
  "versions": [...],
  "latest": "25.2.1",
  "lts": "24.12.0"
}
```

## License

Node.js is licensed under the MIT License.
Termux packages are licensed under various open source licenses.
