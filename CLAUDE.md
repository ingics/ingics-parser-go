# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run all tests
go test ./...

# Run tests with verbose output
go test ./... -v

# Run a single test by name
go test ./ibs -run TestParse_IBS05T -v

# Build examples
go build ./example/parse-payload
go build ./example/parse-message
```

## Architecture

This is a Go library for parsing BLE (Bluetooth Low Energy) advertisement payloads from INGICS beacon/sensor devices and gateway messages. It has two independent packages:

### `ibs/` — Beacon Payload Parser

Parses raw BLE advertisement bytes from iBS series beacons (temperature, humidity, motion, distance, air quality sensors, etc.).

**Entry point**: `ibs.Parse(bytes []byte) *Payload`

**Key files**:
- `payload.go` — `Payload` struct and all public accessor methods (40+): `Temperature()`, `Humidity()`, `BatteryVoltage()`, `ButtonPressed()`, `ProductModel()`, etc.
- `ibsmsd.go` — Core parsing logic. Reads vendor code (bytes 0–1 of MSD), product ID (bytes 2–3), and subtype (byte 13 or 19/21 for newer models) to look up a `payloadDef` that defines which fields to parse and how.
- `applemsd.go` — Fallback parser for Apple iBeacon format (MSD vendor = `0x004C`, length = 25).
- `vendors.go` — Static lookup table of ~500 BLE manufacturer codes.

**Parsing pipeline**:
1. Extract manufacturer-specific data (MSD) from the BLE advertisement packet.
2. Check vendor code — if INGICS (`0x082C`, or `0x000D` / `0x0059` for legacy series), match product ID (`BC80`, `BC81`, `BC83`, etc.) and subtype to a `payloadDef` map entry.
3. Each `payloadDef` is a list of field handlers (`handleFloatField`, `handleIntField`, `handleAccelsField`, `handleHumidity`, etc.) that read sequential bytes and populate a `msdata map[string]interface{}`.
4. If not INGICS, try Apple iBeacon format.

**Supported beacon models**: iBS01–iBS09 series with many variants (50+), auto-detected from the subtype byte.

### `igs/` — Gateway Message Parser

Parses text-format messages emitted by iGS series BLE gateways.

**Entry point**: `igs.Parse(s string) *Message`

Uses a regex to extract: message type (`MsgType()`), beacon MAC (`Beacon()`), gateway MAC (`Gateway()`), RSSI, raw payload hex string (`Payload()`), and optional timestamp.

### `example/`

Two CLI tools for manual testing:
- `parse-payload/` — Accepts a hex-encoded BLE payload, prints all parsed fields.
- `parse-message/` — Accepts a full gateway message string, parses it and the embedded payload.

## Testing Conventions

Tests in `ibs/payload_test.go` use a reflection-based helper:
- `runTestCases(t, cases)` iterates over test cases, each with a hex payload string and a list of expected method calls.
- `validateFieldFunc(t, payload, name, expected)` calls the named method on `*Payload` via reflection and asserts the result.

When adding a new beacon model, add a corresponding test case with real hex payload data captured from the device.
