# Jupiter RFQ v2 Go SDK

Go SDK equivalent for the RFQ v2 Rust SDK.

## Features

- gRPC client for RFQ v2 ingestion service
- Bidirectional quote and swap streaming
- Quote builder with validation
- Type helpers for common token pairs and quote utilities
- gRPC reflection helpers for service and method discovery

## Install

```bash
go get https://github.com/gaziz86/jup-rfq-v2_go-sdk
```

## Quick Start

```go
package main

import (
    "context"
    "log"
    "time"

    gosdk "go-sdk"
)

func main() {
    ctx := context.Background()

    client, err := gosdk.Connect(ctx, "https://your-rfq-endpoint")
    if err != nil {
        log.Fatal(err)
    }
    defer client.Close()

    pairCfg, err := gosdk.ResolvePairConfig("SOL/USDC", 1_000)
    if err != nil {
        log.Fatal(err)
    }

    quote, err := gosdk.NewMarketMakerQuoteBuilder().
        MakerID("your-maker-id").
        MakerAddress("your-maker-address").
        LotSizeBase(pairCfg.MinTradeSizeBase).
        TokenPair(pairCfg.TokenPair).
        BidLevel(1_000_000_000, 150_000_000).
        AskLevel(1_000_000_000, 151_000_000).
        Build()
    if err != nil {
        log.Fatal(err)
    }

    stream, err := client.StartStreaming(ctx)
    if err != nil {
        log.Fatal(err)
    }

    if err := stream.SendQuote(quote); err != nil {
        log.Fatal(err)
    }

    update, err := stream.ReceiveUpdateTimeout(2 * time.Second)
    if err != nil {
        log.Fatal(err)
    }

    if update != nil {
        log.Printf("received update type: %v", update.GetUpdateType())
    }
}
```

## Development

Run integration tests (includes a mock RFQ gRPC server):

```bash
go test ./...
```

Run the production-style streaming example:

```bash
MM_MAKER_ID=your-maker-id \
MM_AUTH_TOKEN=your-auth-token \
RFQ_ENDPOINT=https://your-rfq-endpoint \
MM_MAKER_ADDRESS=your-maker-address \
SOLANA_PRIVATE_KEY=your-base58-private-key \
go run ./examples/production_streaming
```

The example includes:

- quote stream startup with sequence synchronization
- explicit pair selection and minimum base trade size input for `lot_size_base`
- synthetic price feed and periodic quote publishing
- swap stream ping/pong keepalive loop
- swap-available handling and submit flow scaffold

Generate protobuf code:

```bash
PATH="$(go env GOPATH)/bin:$PATH" protoc \
  --proto_path=proto \
  --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  proto/market_maker.proto
```
