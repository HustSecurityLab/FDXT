# ConjunctiveSSE

Reference implementation for the paper:

FDXT: Forward and Backward Private Conjunctive Searchable Encryption Suppressing Volume Leakage Induced by Cross-Tag

This repository implements four Conjunctive Searchable Symmetric Encryption (SSE) schemes that support secure multi-keyword AND queries over encrypted databases.

| Scheme | Description |
|--------|-------------|
| **ODXT** | Original Dynamic Cross-Tags — baseline conjunctive SSE with TSet + XSet |
| **HDXT** | Hybrid Dynamic Cross-Tags — combines Mitra (single-keyword) and Auhme (conjunctive) sub-schemes |
| **FDXT** | Forward-secure Dynamic Cross-Tags — counter-based forward security |
| **SDSSE-CQ** | Structured Dynamic SSE with Conjunctive Queries — uses the [Aura](https://github.com/ZBCccc/Aura) framework |

## Prerequisites

### System dependencies

**libpbc** (pairing-based cryptography library) — required to build any scheme:

```bash
# macOS
brew install pbc

# Ubuntu / Debian
sudo apt-get install libpbc-dev

# From source: https://crypto.stanford.edu/pbc/download.html
```

**Go 1.23+**

```bash
# https://go.dev/dl/
go version  # verify
```

### Dataset (MongoDB)

All schemes read plaintext data from MongoDB. The easiest way to get the datasets is via Docker:

```bash
# Build the image (restores Crime, Enron, and Wiki datasets into MongoDB)
docker build -t conjunctive-sse .

# Run MongoDB with the datasets loaded
docker run -d -p 27017:27017 --name sse-mongo conjunctive-sse
```

Alternatively, point `mongo_uri` in the config files at any MongoDB instance that has the required collections loaded.

**Required MongoDB schema** — each database must have two collections:

- `keyword_ids` — documents of the form `{ "k": "<keyword>", "val_set": ["<id1>", "<id2>", ...] }`
- `id_keywords` — documents of the form `{ "id": "<doc_id>", "val_st": ["<kw1>", "<kw2>", ...] }`

Available datasets: `Crime_USENIX_REV`, `Enron_USENIX`, `Wiki_USENIX`



Pre-generated query files for each dataset are already included under `cmd/<SCHEME>/configs/`.

### Distributed mode (gRPC)

ODXT, HDXT, and FDXT support a client-server split over gRPC. Start the server first, then run the client with `-server`:

```bash
# Terminal 1 — server
go run cmd/ODXT/server/main.go

# Terminal 2 — client
go run cmd/ODXT/client/main.go -server localhost:50051 -db Enron_USENIX -mongo mongodb://localhost:27017
```
