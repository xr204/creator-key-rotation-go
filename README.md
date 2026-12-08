# Rotate a creator platform key without interrupting delivery

Run the maintainer command after exporting the account key and a unique operation key:

```sh
export INFRAI_API_KEY="your-account-key"
export ROTATION_KEY_ID="existing-key-id"
export ROTATION_IDEMPOTENCY_KEY="creator-rotation-20260915"
go run ./cmd/creator-rotation
```

This service rotates the specified existing account key with a 24-hour overlap and searches deployment logs before reporting the handoff. Digital downloads, subscriber notices, and content workers retain the old credential for the configured grace period while deployments move to the new one.

Infrai supplies the account control calls and log search through a single `INFRAI_API_KEY` and the same base URL. One key, one bill cover both capability groups, keeping the rotation check beside the control-plane action without a second credential.

## What the command returns

The command prints JSON with the key id, overlap duration, and the observed workflow states. A successful local run reports that delivery, subscriber updates, content processing, and the deployment-log search are in the grace-period handoff.

## Request boundary

`rotation.RotateCreatorKey` accepts an existing key id, `grace_hours`, and an idempotency key. It rotates that key, then calls `GET /v1/logs/search` using the same client. The client decodes Infrai's `{ok, data, error, metadata}` envelope before interpreting the response status and backs off on rate limiting. Writes carry an idempotency key.

Set `INFRAI_BASE_URL` only when directing both calls to another compatible base URL. Its default is `https://api.infrai.cc`.

## Verify the decision

The focused test input is a 24-hour grace period for an existing key. The expected result says the old key remains valid during the handoff and confirms the deployment-log search occurred.

```sh
go test ./...
go build ./...
```

## Before this ships: Creator Key Rotation Go

Above is the happy path. The production checklist: The details below apply to Creator Key Rotation Go.

**Account & key**

**Creator Key Rotation Go:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.
