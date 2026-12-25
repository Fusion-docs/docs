---
node_id: "docker"
title: "Docker"
description: "Read containers and images of a Docker host through the Docker Engine API: list and inspect containers, list and inspect images."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - docker
  - containers
  - devops
  - monitoring
related_nodes:
  - digital-ocean-app
  - ssh
  - http-request
---

<!-- SECTION: overview -->
# Docker

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read information from a **Docker host** through the **Docker Engine API**: **list containers** (running or all), **inspect a container**, **list images** and **inspect an image**. The node only reads; it does not start, stop or remove anything.

### Use Cases

- **Monitoring:** Check every few minutes that the needed containers are running, and alert if one stopped.
- **Inventory:** List images and their sizes on a server.
- **Debugging:** Get the full configuration and state of a container.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | Yes | Docker Engine API address, e.g. `http://docker-host:2375` or a versioned URL such as `http://docker-host:2375/v1.47`. |
| `apiKey` | `string` | No | Sent as the `X-Registry-Auth` header. Only used by registry operations, so **not needed** for this node's operations. |

The node calls the API over **HTTP(S)**; it cannot use the local Unix socket (`/var/run/docker.sock`) directly. The Fusion server must reach the Docker host over the network, for example:

- Docker exposed on TCP (`dockerd -H tcp://0.0.0.0:2375`) **only on a private network**, or
- a socket proxy (e.g. a read-only *docker-socket-proxy* container) that exposes the API over HTTP with limited rights.

The node sends no client certificates, so Docker's TLS port `2376` with certificate authentication is not supported; put an HTTPS reverse proxy in front if needed.

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `listContainers` (default), `getContainer`, `listImages` or `getImage`. |
| `containerId` | `string` | getContainer | Yes | Container ID or name. |
| `imageId` | `string` | getImage | Yes | Image ID or name, e.g. `nginx:latest`. |
| `containerParams.all` | `"true"` / `"false"` | listContainers | No | `"true"` also lists stopped containers. Default `"false"`. |
| `containerParams.limit` | `number` | listContainers | No | Return only the N most recent containers. |
| `imageParams.all` | `"true"` / `"false"` | listImages | No | `"true"` also lists intermediate images. |
| `imageParams.limit` | `number` | listImages | No | Return only the first N images. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` / `array` | The Docker API answer, as is (see below). |
| `error` | `Error` | `Docker API error (<status>): <status text>`, `Container ID is required`, or a connection error. |

#### listContainers (shortened)

```json
[
  {
    "Id": "8dfafdbc3a40...",
    "Names": [
      "/fusion-api"
    ],
    "Image": "fusion/api:1.4.2",
    "State": "running",
    "Status": "Up 3 days",
    "Ports": [
      {
        "PrivatePort": 8080,
        "PublicPort": 8080,
        "Type": "tcp"
      }
    ],
    "Created": 1766400000
  }
]
```

#### getContainer (shortened)

```json
{
  "Id": "8dfafdbc3a40...",
  "Name": "/fusion-api",
  "State": {
    "Status": "running",
    "Running": true,
    "Restarting": false,
    "ExitCode": 0,
    "StartedAt": "2026-12-21T09:00:00Z",
    "Health": {
      "Status": "healthy"
    }
  },
  "Config": {
    "Image": "fusion/api:1.4.2",
    "Env": [
      "NODE_ENV=production",
      "..."
    ]
  },
  "RestartCount": 0
}
```

#### listImages (shortened)

```json
[
  {
    "Id": "sha256:4c108a37...",
    "RepoTags": [
      "fusion/api:1.4.2"
    ],
    "Size": 187654321,
    "Created": 1766300000
  }
]
```

#### getImage

Full image details: `Id`, `RepoTags`, `Created`, `Size`, `Architecture`, `Os`, `Config`, `RootFS`…

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Docker containers
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Docker Node:** Lists the running containers.
3. **Log Node:** Displays the result.

### Example Configurations

#### Running containers

```json
{
  "baseUrl": "http://docker-host:2375",
  "operation": "listContainers"
}
```

#### All containers, including stopped

```json
{
  "baseUrl": "http://docker-host:2375",
  "operation": "listContainers",
  "containerParams": {
    "all": "true"
  }
}
```

#### Inspect a container

```json
{
  "baseUrl": "http://docker-host:2375",
  "operation": "getContainer",
  "containerId": "fusion-api"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> **Never expose the Docker API (port 2375) to the internet.** Anyone who reaches it can take full control of the host.

- Prefer a **read-only socket proxy** limited to containers and images.
- `getContainer` returns the container's **environment variables**, which often hold passwords and keys: do not log or forward this output.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `fetch failed` / `ECONNREFUSED`
- **Cause:** The Docker API is not reachable from the Fusion server (not exposed on TCP, firewall, wrong port).
- **Solution:** Expose the API on the private network or through a socket proxy, and check `baseUrl`.

#### `Docker API error (404)`
- **Cause:** Unknown container or image, or a wrong API path in `baseUrl`.
- **Solution:** Check the name / ID with `listContainers` or `listImages`.

#### `Docker API error (400)` about the API version
- **Cause:** The versioned URL in `baseUrl` is not supported by the Docker engine.
- **Solution:** Remove the version from `baseUrl`, or use the version shown by `docker version`.

#### Stopped containers are missing
- **Cause:** `containerParams.all` is `"false"` (default).
- **Solution:** Set it to `"true"`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
