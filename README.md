<div align="center">
  <h1>Awesome list of EVM indexing tools and libraries</h1>
</div>

_______

### Envio
- https://envio.dev
- HyperIndex is a real-time multichain indexing framework for any EVM chain, plus Solana and Fuel. Index contract events with handlers written in TypeScript, JavaScript, or ReScript and serve the result as a GraphQL API, with historical backfill and live events in one pipeline, automatic reorg handling, and factory contract support. It is powered by HyperSync, a data engine that replaces traditional JSON-RPC and delivers up to 2000x faster data access. In independent Sentio benchmarks, HyperIndex completed the Uniswap V2 Factory workload in 8 seconds, 15x faster than the nearest competitor and 142x faster than The Graph. The benchmarks are open and reproducible at https://github.com/enviodev/open-indexer-benchmark. Run it self-hosted or fully managed on Envio Cloud.

### The Graph: an indexing protocol for querying networks like Ethereum and IPFS.
- https://thegraph.com
- Anyone can build and publish open APIs, called subgraphs, making data easily accessible.

### indexer.xyz: Crypto datasets. Open, real-time, decoded. Powered by Goldsky
- https://github.com/indexed-xyz/docs
- The Indexed Dataset is a permanently free, public domain, CC0 licensed dataset for doing analysis on near real-time data on blockchains. The dataset is backed by an alliance of web3 and cloud organizations with the goal of providing a way to easily analyze data from your laptop or servers without being locked into any specific cloud.

### Subsquid: Where Web3 devs go to get blockchain data.
- https://subsquid.io
- A peer-to-peer network to batch query and aggregate terabytes of on-chain and off-chain data in a ridiculously efficient way.

### reth-indexer
- https://github.com/joshstevens19/reth-indexer
- reth-indexer reads directly from the reth db and indexes the data into a postgres database all decoded with a simple config file and no extra setup alongside exposing a API ready to query the data.

### Reservoir Protocol Indexer: Reservoir's open-source indexer constructs the global NFT orderbook
- https://github.com/reservoirprotocol/indexer
- The Reservoir Indexer is an open-source node responsible for reading from and writing to the Data Lake and reconstructing the Global NFT Orderbook. The Indexer combines raw order data from Arweave, with ownership data from Ethereum, to trustlessly reconstruct the state of the orderbook and provides open APIs for interacting with the data.

### evm-indexer: A scalable SQL indexer for EVM compatible blockchains
- https://github.com/eabz/evm-indexer
- This indexer is specifically created to parse known data for EVM compatible chains. It stores all the blockchain primitives (blocks, transactions, receipts, logs, traces, withdrawals) and some other useful information (contracts created, dex trades, erc20 transfers, erc721 transfers, erc1155 transfers)

### dna: Apibara Direct Node Access and SDK
- https://github.com/apibara/dna
- Apibara is the fastest platform to build production-grade indexers that connect onchain data to web2 services.

### ethereum-indexer-public: Ethereum indexer and APIs
- https://github.com/rarible/ethereum-indexer-public
- NFT indexer — is used to index all history of NFTs related actions, i.e., mint, transfer, and burn. Indexer gets logs from an Ethereum network, and accordingly creates NFT items in a NoSQL database. Especially, it listens to a change of a state of an NFT item ownership. ERC-20 indexer — is responsible for tracking user balances. If we mapped it to the Rarible usage, it checks if a user has enough of a given currency to make a bid. It handles all the information about a user's wallet status. Order indexer — aggregates data about Orders from different platforms. In order to properly display order information (order means intent, e.g., intent to sell, or in simpler words, intent to sell an NFT for a given price), we need an order price in addition to other properties.

### Ponder: A backend framework for crypto apps
- https://ponder.sh
- Ponder is an open-source framework for blockchain application backends. With Ponder, you can build a GraphQL API for any set of smart contracts on Ethereum-based blockchains with hot reloading, type safety, and easy deployment to production.

### Coherent EVM Models
- https://github.com/coherentdevs/evm-models
- Our Ethereum DBT Models and Tables provide a solid foundation for developers to build and analyze Ethereum transaction data. We focus on two base models, raw and decoded, which can be extended with custom DBT models to fit your specific use case.

### Subquery: Query Decentralised Data Faster
- https://subquery.network/
- Fast, reliable, decentralised, and customised APIs for your web3 project

### nxyz: Fast Reliable Web3 Indexing
- https://n.xyz
- Real-time, flexible blockchain data APIs.
Low latency. Multi-chain.

### Transpose: Indexed real-time blockchain data
- https://www.transpose.io
- Best-in-class indexing coverage paired with powerful integration options remove the complexity of ingesting blockchain data at scale, saving you time and money.

### Ormi: A next-generation indexing layer built for real-time and historical blockchain data at scale.
- https://ormilabs.com/
- Ormi delivers real-time, indexed blockchain data that is fast and ready to use in production. It stays synced to the tip of the chain, keeping data fresh, accurate, and instantly available through Subgraphs and APIs.

### Codex: Enriched token data API for real-time and historical prices, charts and holders
- https://www.codex.io
- Codex indexes thousands of transactions per second across 80+ networks and serves enriched token data through a GraphQL API and websockets: real-time and historical USD pricing, charts, holder balances, aggregated volume and liquidity, scam filtering, and trending algorithms. Used by teams like Coinbase, TradingView, and Uniswap.

### OnFinality Indexer: Production-ready hosting for The Graph and SubQuery
- https://onfinality.io/en/indexer-services
- [HostDeFi](https://hostdefi.com) — free token-safety scanner grading tokens A+–F from on-chain checks (mint/freeze authority, liquidity, holder concentration) across Solana + 7 EVM chains. Keyless REST API, hosted MCP, x402 endpoints.
- OnFinality provides managed, scalable hosting for SubQuery indexing projects and The Graph subgraphs, delivering GraphQL APIs for dApps while handling deployment, maintenance, and scaling.

### nuthatch: turn an EVM contract's history into a local SQL database
- https://github.com/nuthatch-org/nuthatch
- One Rust binary, with no Postgres or Docker to run. `nuthatch init 0xAddr` generates tables from the contract's ABI, `nuthatch dev` backfills from your RPC endpoint and follows the tip, and the data is queryable with SQL, HTTP and a built-in MCP server. Self-hosted, MIT OR Apache-2.0, no telemetry.

### BlockVectra: Hosted EVM data APIs
- https://docs.blockvectra.com/en/api/data/?ref=gh-evm-indexer
- API-key authenticated REST access to indexed EVM data, with per-chain coverage discovery, cursor pagination and dataset freshness metadata. A TypeScript SDK is available. Historical coverage and datasets vary by chain.

### rhnode: a self-hosted Robinhood Chain node and indexer
- https://github.com/robert-schmidt/rhnode
- One `docker compose` stack: an Arbitrum Nitro node for Robinhood Chain (chain id 4663), optionally its own Ethereum L1 node, ClickHouse and a TypeScript ingest. Decodes every block into exact token balances and holders, ERC-20 transfers back to genesis, pools, a price for every swap, 1-minute candles and per-wallet trades, served over JSON-RPC, WebSocket and an Etherscan/Blockscout-compatible API, with a block explorer on the same index. No API keys, MIT.
