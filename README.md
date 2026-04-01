[![License](https://img.shields.io/badge/license-MIT-black.svg)](LICENSE.md)
[![Network](https://img.shields.io/badge/network-NEO-58BF00.svg)](https://neo.org/)
[![Desktop](https://img.shields.io/badge/app-Electron-47848F.svg)](https://www.electronjs.org/)
[![Frontend](https://img.shields.io/badge/ui-React-20232A.svg)](https://react.dev/)

# Neo Electrum Wallet

Neo Electrum is a desktop wallet for the NEO blockchain. This repository includes the wallet UI, account management flows, transaction signing, token handling, and desktop packaging.

<p align="center">
  <img src="./build/icons/512.png" alt="Neo Electrum logo" width="120">
</p>

<p align="center">
  <img src="./design/_Dark/2.0-Home-Dark.jpg" alt="Neo Electrum wallet screenshot" width="900">
</p>

## What It Includes

- wallet creation, import, export, and encrypted key handling
- NEO, GAS, and token balance management
- send, receive, claim, and transaction history flows
- Ledger login support
- desktop builds for Windows, Linux, and macOS

## Project Layout

```text
app/          wallet interface, screens, reducers, actions
build/        application icons and build assets
config/       webpack configuration
design/       product screens and visual references
scripts/      release and build helper scripts
```

## Requirements

- Node.js
- Yarn
- native build support for `node-hid` on your OS

## Development

```bash
yarn install
yarn dev
```

## Production Build

```bash
yarn assets
yarn start
```

## Useful Commands

```bash
yarn test
yarn lint
yarn dist
```
