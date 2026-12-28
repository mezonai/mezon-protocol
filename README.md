# mezon-protocol

Wire protocol schemas and pre-generated Go bindings for the Mezon platform.

This repository provides Protocol Buffers (`proto3`) and FlatBuffers schemas alongside generated Go packages using standard [`google.golang.org/protobuf`](https://pkg.go.dev/google.golang.org/protobuf), high-performance [`vtprotobuf`](https://github.com/planetscale/vtprotobuf) codecs, and [`flatbuffers`](https://github.com/google/flatbuffers).

> [!NOTE]
> The `.proto` files define message and enum types only (there are no gRPC `service` definitions). Language namespace options for Go, C#, and Java are included so non-Go clients can generate bindings directly from the schemas.

**Go module:** `github.com/mezonai/mezon-protocol/v2` (requires **Go 1.24+**, see [`go.mod`](go.mod))

## Packages & Repository Layout

```text
mezon-protocol/
├── api/
│   ├── api.proto             # RPC/HTTP request, response, and domain schemas (mezon.api)
│   ├── api.pb.go             # Generated standard protobuf Go types
│   ├── api_vtproto.pb.go     # Generated vtprotobuf codecs
│   └── build.go              # go:generate directive for api
├── rtapi/
│   ├── realtime.proto        # Realtime WebSocket Envelope & events (mezon.realtime)
│   ├── realtime.pb.go        # Generated standard protobuf Go types
│   ├── realtime_vtproto.pb.go# Generated vtprotobuf codecs
│   └── build.go              # go:generate directive for rtapi
├── proto/
│   ├── proto.fbs             # FlatBuffers schema for FCM push payloads (proto)
│   └── proto_generated.go    # Generated zero-copy FlatBuffers Go bindings
├── vendor/                   # Vendored Go module dependencies
└── go.mod
```

| Go Import Path | Schema Package / Namespace | Purpose |
|---|---|---|
| `github.com/mezonai/mezon-protocol/v2/api` | `mezon.api` (`api/api.proto`) | RPC/HTTP request, response, and core domain models |
| `github.com/mezonai/mezon-protocol/v2/rtapi` | `mezon.realtime` (`rtapi/realtime.proto`) | Realtime WebSocket `Envelope` (`cid` + `oneof message`) and event payloads; imports `api/api.proto` |
| `github.com/mezonai/mezon-protocol/v2/proto` | `proto` (`proto/proto.fbs`) | Zero-copy FlatBuffers bindings for FCM push notification payloads (`FcmDataPayload`, `ChannelMessage`, `MessageMention`, `MessageAttachment`, `MessageRef`) |

`vendor/` commits the module's runtime dependencies (`google.golang.org/protobuf`, `github.com/planetscale/vtprotobuf`, and `github.com/google/flatbuffers`).

## Installation

Requires **Go 1.24+**.

```bash
# Install the latest v2 release
go get github.com/mezonai/mezon-protocol/v2@latest

# Or pin a specific release tag
go get github.com/mezonai/mezon-protocol/v2@v2.16.28
```

## Usage Examples (Go)

### Protobuf & `vtprotobuf` (`api` / `rtapi`)

All protobuf types implement both standard `google.golang.org/protobuf/proto` interfaces (`proto.Marshal` / `proto.Unmarshal`) and `vtprotobuf` fast-path methods (`MarshalVT`, `UnmarshalVT`, `SizeVT`, `MarshalToVT`, and `MarshalToSizedBufferVT`).

```go
package main

import (
	"fmt"
	"log"

	"github.com/mezonai/mezon-protocol/v2/api"
	"github.com/mezonai/mezon-protocol/v2/rtapi"
	"google.golang.org/protobuf/proto"
)

func main() {
	// Construct a realtime Envelope wrapping a ChannelMessageSend payload
	outbound := &rtapi.Envelope{
		Cid: 1,
		Message: &rtapi.Envelope_ChannelMessageSend{
			ChannelMessageSend: &rtapi.ChannelMessageSend{
				ClanId:    1001,
				ChannelId: 2002,
				Content:   "Hello from Mezon!",
			},
		},
	}

	// Encode with vtprotobuf (or proto.Marshal(outbound))
	data, err := outbound.MarshalVT()
	if err != nil {
		log.Fatal(err)
	}

	// Decode with vtprotobuf (or proto.Unmarshal(data, &decoded))
	var decoded rtapi.Envelope
	if err := decoded.UnmarshalVT(data); err != nil {
		log.Fatal(err)
	}
	_ = proto.Size(&decoded) // Standard proto helpers remain fully compatible

	// Dispatch by Envelope oneof message type
	switch msg := decoded.Message.(type) {
	case *rtapi.Envelope_ChannelMessageSend:
		fmt.Printf("cid=%d send to channel=%d: %s\n",
			decoded.Cid, msg.ChannelMessageSend.ChannelId, msg.ChannelMessageSend.Content)
	case *rtapi.Envelope_ChannelMessage:
		var incoming *api.ChannelMessage = msg.ChannelMessage
		fmt.Printf("received message=%d from %s\n", incoming.MessageId, incoming.Username)
	case *rtapi.Envelope_Error:
		fmt.Printf("server error code=%d: %s\n", msg.Error.Code, msg.Error.Message)
	}
}
```

### FlatBuffers (`proto`)

The `proto` package provides zero-copy FlatBuffers serialization for push notification payloads:

```go
package main

import (
	"fmt"

	flatbuffers "github.com/google/flatbuffers/go"
	mezonproto "github.com/mezonai/mezon-protocol/v2/proto"
)

func main() {
	// Build an FcmDataPayload FlatBuffer
	builder := flatbuffers.NewBuilder(256)
	titleOff := builder.CreateString("New message")

	mezonproto.FcmDataPayloadStart(builder)
	mezonproto.FcmDataPayloadAddCommandType(builder, 1)
	mezonproto.FcmDataPayloadAddReceiverId(builder, 42)
	mezonproto.FcmDataPayloadAddTitle(builder, titleOff)
	root := mezonproto.FcmDataPayloadEnd(builder)
	mezonproto.FinishFcmDataPayloadBuffer(builder, root)

	buf := builder.FinishedBytes()

	// Zero-copy read from finished bytes
	payload := mezonproto.GetRootAsFcmDataPayload(buf, 0)
	fmt.Printf("receiver=%d title=%s\n", payload.ReceiverId(), string(payload.Title()))
}
```

## Protocol Overview

- **`api/api.proto` (`mezon.api`)**: Accounts, sessions, and authentication; clans, categories, channels, and threads; messages, reactions, mentions, attachments, pins, and polls; friends and groups; roles, permissions, and moderation/bans; voice, streaming, and SFU breakout rooms; notifications, webhooks, apps/OAuth, onboarding, search, badges/decorations, and audit logs.
- **`rtapi/realtime.proto` (`mezon.realtime`)**: Multiplexed over `Envelope` (`int32 cid` + `oneof message`), covering channel/clan messaging and acknowledgements, typing and read receipts, presence and custom status, voice/streaming/WebRTC/SFU signaling and waiting rooms, friend and membership updates, role/permission/clan/channel lifecycle events, interactive components, offline sync, heartbeats (`Ping`/`Pong`), and `Error`.
- **`proto/proto.fbs` (`proto`)**: FlatBuffers tables for compact push notifications (`FcmDataPayload`, `ChannelMessage`, `MessageMention`, `MessageAttachment`, `MessageRef`).

### Configured Protobuf Language Options

Both `api/api.proto` and `rtapi/realtime.proto` declare options for multi-language code generation:

| Option | `api/api.proto` (`mezon.api`) | `rtapi/realtime.proto` (`mezon.realtime`) |
|---|---|---|
| `go_package` | `github.com/mezonai/mezon-protocol/v2/api` | `github.com/mezonai/mezon-protocol/v2/rtapi` |
| `csharp_namespace` | `Mezon.Protobuf` | `Mezon.Protobuf` |
| `java_package` | `com.mezon.mezon.api` | `com.mezon.mezon.rtapi` |
| `java_outer_classname` | `MezonApi` | `MezonRealtime` |
| `java_multiple_files` | `true` | `true` |

## Code Generation & Development

### Prerequisites

- **Go** `1.24+`
- **`protoc`** (current bindings were generated with `libprotoc 3.21.12`)
- **`protoc-gen-go` `v1.36.11`**:
  ```bash
  go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.36.11
  ```
- **`protoc-gen-go-vtproto` `v0.6.0`**:
  ```bash
  go install github.com/planetscale/vtprotobuf/cmd/protoc-gen-go-vtproto@v0.6.0
  ```
- **`flatc`** (FlatBuffers compiler — only required when editing `proto/proto.fbs`)

### Regenerating Protobuf Bindings (`api` & `rtapi`)

```bash
go generate ./...
```

Or target individual packages:

```bash
go generate ./api ./rtapi
```

`api/build.go` and `rtapi/build.go` invoke `protoc` with `--go_out=.` and `--go-vtproto_out=.` using `paths=source_relative` and `features=marshal+unmarshal+size+pool`. `rtapi/build.go` passes `-I.. -I.` so `realtime.proto` can import `api/api.proto`.

> [!NOTE]
> Although `pool` is passed in `features=marshal+unmarshal+size+pool`, no `pool=<message>` targets are configured, so `vtprotobuf` generates `MarshalVT`, `MarshalToVT`, `MarshalToSizedBufferVT`, `UnmarshalVT`, and `SizeVT` without `VTPool` helper methods.

### Regenerating FlatBuffers Bindings (`proto`)

The `proto/` package does not use a `go:generate` directive; regenerate it directly with `flatc`:

```bash
cd proto && flatc --go --gen-onefile proto.fbs
```

### Verification & Vendoring

```bash
go build ./...
go vet ./...
```

If dependencies in `go.mod` change, update the committed `vendor/` directory as well:

```bash
go mod tidy && go mod vendor
```

## Schema Evolution & Contributing

- **Do not manually edit generated files** (`*.pb.go`, `*_vtproto.pb.go`, `proto_generated.go`); always modify `.proto` or `.fbs` sources and regenerate.
- **Preserve backward wire compatibility**:
  - In `.proto` files: never reuse or renumber field tags or change field wire types; mark removed field numbers and names `reserved` (note existing numbering gaps in `Envelope`, such as `102`–`103`).
  - In `proto/proto.fbs`: only append new fields at the end of existing FlatBuffers tables; do not reorder or remove existing fields.
- **Regenerate downstream imports**: when changing shared types in `api/api.proto` used by `rtapi/realtime.proto`, run `go generate ./api ./rtapi`.
- **Versioning**: releases follow Go v2 module semantic versioning tags (`v2.x.y`).

## License

Licensed under the Apache License, Version 2.0 (see the copyright and license headers in `api/api.proto`, `rtapi/realtime.proto`, `api/build.go`, and `rtapi/build.go`).
