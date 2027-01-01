# Mermaid Diagram Live Update Demo

## Running

```bash
go run ./cmd/mermaidlive
```

&darr;

[http://localhost:8080/ui/](http://localhost:8080/ui/)

![screencast](./docs/img/live_state.gif)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fd-led%2Fmermaidlive.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fd-led%2Fmermaidlive?ref=badge_shield)

- to change the default countdown delay, provide the option, e.g. `-delay 150ms`

### Embedded Resources

to only generate UI resources from [ui-src](./ui-src), run:

```shell
go run ./cmd/mermaidlive -transpile
```

to build a binary with embedded UI:

```shell
go build --tags=embed ./cmd/mermaidlive
```

## Ideas Sketched in the Spike

- developer experience of live reload [back-end](./watch.go) &rarr; `ResourcesRefreshed` &rarr; [front-end](./ui-src/index.ts)
- UI served from a [binary-embedded filesystem](./resources.go)
- pub-sub [long-polling](https://ably.com/topic/long-polling) connected clients and live viewers
- [asynchronously running state machine](./async_fsm.go) observable via published events
- live re-rendering of a mermaid chart via events
- initial rendering of a chart via the `LastSeenState` event published upon connecting to the stream
- deployment on fly.io
- sharing Gherkin features between unit, API and Browser tests, and sharing step implementations between scenarios
- asynchronously connected client tests: two API and Browser clients
- long poll re-connects and showing the connection status to the user
- a persistent distributed [G-Counter (grow-only counter)](<https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type#G-Counter_(Grow-only_Counter)>) CRDT for started connections that is eventually-consistent, once service replicas see each other
  - service discovery via [fly.io internal DNS](https://fly.io/docs/networking/private-networking/#fly-io-internal-dns) polling
  - [replication](https://github.com/d-led/percounter/blob/main/zmq_single_gcounter_test.go) via a fully-connected [ZeroMQ](https://github.com/go-zeromq/zmq4) ineternal network mesh
  - a simple persistence of the CRDT counter in a continuously re-written [JSON-structured file](https://github.com/d-led/percounter/blob/main/persistent_gcounter_test.go) located on machine-bound [fly.io volumes](https://fly.io/docs/volumes/overview/#volume-considerations)
  - not using a separately deployed database for the CRDT

## Architecture

One picture, grounded in the [`ontology/`](ontology/) model (`Service`, `StateMachine`, `Counter`, `PeerLocator`, `Event`). Every arrow is named after the route, event, or call it carries.

```mermaid
flowchart LR
    subgraph Browser["Browser tab (ui-src/index.ts)"]
        UI["Mermaid diagram<br/>clickable edges: start · abort"]
        UI2["Counters<br/>VisitorsActive · TotalVisitors<br/>TotalClusterVisitorsActive · ReplicasActive"]
    end

    subgraph Replica["One replica process (cmd/mermaidlive)"]
        Server["Server (Gin)<br/>GET /ui/* · GET /machine/state<br/>POST /commands/:command<br/>GET /events · GET /cluster/events*"]
        FSM["AsyncFSM (phony actor)<br/>waiting → working (10 ticks) → waiting<br/>abortable, -delay per tick"]
        PubSub["PubSub<br/>events · internal-events · cluster-events"]
        VisitorTracker["VisitorTracker<br/>local connections only"]
        Cluster["Cluster<br/>polls peers every 5s"]
        CounterListener["CounterListener<br/>percounter CountEvent → events"]
        Observer["PersistentClusterObserver<br/>records + labels cluster traffic"]
    end

    subgraph Mesh["Replica mesh (ZeroMQ)"]
        Counter["ZmqMultiGcounter (percounter)<br/>newconnections · started- · closed-connections<br/>one .gcounter JSON file per counter"]
        Zmq["ZmqCluster (zmqcluster)<br/>ROUTER listens · DEALER dials peers"]
    end

    Locator["PeerLocator<br/>FlyPeerLocator: DNS <app>.internal<br/>TraefikPeerLocator: services API"]

    UI -- "click start / abort → POST /commands/:command<br/>+ Source-Replica-Id header" --> Server
    Server -- "start → StartWork() · abort → AbortWork()<br/>unknown → CommandRejected (400)" --> FSM
    Server -- "GET /events → Joined() on connect,<br/>Left() on disconnect" --> VisitorTracker
    Server -- "subscribes each client to events<br/>streams JSON lines" --> PubSub
    FSM -- "publishes WorkStarted · Tick(n) · WorkDone<br/>WorkAborted · WorkAbortRequested · RequestIgnored" --> PubSub
    VisitorTracker -- "VisitorsActive (local) → events<br/>VisitorJoined / VisitorLeft → internal-events" --> PubSub
    Cluster -- "subscribes internal-events<br/>VisitorJoined → Increment(newconnections<br/>+ started-connections) · VisitorLeft → Increment(closed)" --> Counter
    Cluster -- "GetPeers() every 5s<br/>changed → UpdatePeers(tcp://[ip]:5000)<br/>+ ReplicasActive event" --> Locator
    Counter -- "SetState → broadcast state on change<br/>OnNewPeerConnected → sendMyStateToPeer" --> Zmq
    Zmq -- "OnMessage(state) → MergeWith (per-peer max)<br/>OnMessageSent / OnNewPeerConnected" --> Counter
    CounterListener -- "OnNewCount → TotalVisitors<br/>TotalClusterVisitorsActive (started − closed)" --> PubSub
    Observer -- "AfterMessageSent / AfterMessageReceived<br/>labels peers, republishes as ClusterMessage" --> PubSub
    PubSub -- "GET /events stream: StartedListening · ConnectedToRegion<br/>Revision · LastSeenState · ReplicasActive · ConnectedToReplica<br/>+ live FSM / visitor / counter events" --> UI
    PubSub -- "GET /cluster/events stream*: ClusterMessage events<br/>(seen_at · src · dst · msg)" --> UI2
    PubSub -- "TotalVisitors · TotalClusterVisitorsActive<br/>ReplicasActive · ConnectedToReplica" --> UI
    Server -. "on connect, first events:<br/>LastSeenState = CurrentState()<br/>(diagram correct before any tick)" .-> UI

    Zmq -. "tcp://:5000 (ZMQ_PORT)" .-> Counter
```

\* `GET /cluster/events` and the cluster page exist only when `MML_CLUSTER_OBSERVABILITY_ENABLED=true`.

### Where the value is

- **Live picture, zero polling.** The browser renders the state diagram once, then re-renders on events (`WorkStarted`, `Tick`, `WorkDone`, …). A late joiner gets `LastSeenState` first, so the picture is correct before the next tick.
- **Commands are clicks.** Diagram edges are links; clicking `start` posts to `/commands/start`. The `Source-Replica-Id` header exposes load-balancer stickiness: if the command lands on a different replica than the event stream, the UI warns instead of silently diverging.
- **A cluster-wide visitor count with no database.** Joins and leaves increment G-Counters replicated over a ZeroMQ mesh and persisted as JSON files on the machine volume. `TotalVisitors` and `TotalClusterVisitorsActive` are eventually consistent — kill a replica and the survivors converge on the next peer poll (5s). This repo depends on [`percounter`](https://github.com/d-led/percounter) and [`zmqcluster`](https://github.com/d-led/zmqcluster) for exactly that.
- **Developer experience built in.** Without `-tags=embed` the server transpiles `ui-src/` with esbuild and watches it: every save republishes `ResourcesRefreshed` and the browser reloads itself. With `-tags=embed` the same UI ships inside the binary.
- **One specification, three test levels.** The same Gherkin features drive unit (FSM), API (HTTP), and browser (Playwright) tests — see [Testing](#testing).

### Ontology (MCP)

This repo carries an [`ontology/`](ontology/) model (classes: `Service`, `StateMachine`, `Counter`, `PeerLocator`; properties: `serves`, `publishes`, `depends_on`, `runs_on`). Serve it to agents over MCP:

```json
{
  "servers": {
    "ontology-mermaidlive": {
      "type": "stdio",
      "command": "onto",
      "args": ["mcp", "--dir", "ontology"]
    }
  }
}
```

Already committed as [`.vscode/mcp.json`](.vscode/mcp.json). From the shell: `onto --dir ontology overview`, `onto --dir ontology describe AsyncFSM`, `onto --dir ontology validate`.

## Testing

- the [specification](./features/) contains shared steps
- state machine-level "unit" [test steps](./unit_steps_test.go)
  - exececise the async state machine
- API-level [test steps](./api_steps_test.go)
  - start the server at port `8081`
  - exercise the specification, including scenarios tagged with `@api`
- Browser-level: [test steps](./src/steps/ui.steps.ts)

### Unit

```shell
go test -v ./...
```

### API-based

- the test starts a temporary server instance and runs the tests against it

```shell
./scripts/test-api.sh
```

### Browser-based

- the test uses [Playwright](https://playwright.dev/) via the [cucumber-playwright](https://github.com/Tallyb/cucumber-playwright) template
- prerequisites:
  - install dependencies: `npm i`
  - initialize Playwright: `npx playwright install`
- start the server first, e.g.:

```shell
./scripts/run-dev.sh -delay 150ms
```

- run the tests:

```shell
./scripts/test-ui.sh
```

## Approach

- [Mermaid API](https://mermaid.js.org/config/setup/modules/mermaidAPI.html)
- [JSON Streaming](https://en.wikipedia.org/wiki/JSON_streaming)
- Identifiable concurrent processes are modeled with [phony (Go)](https://github.com/Arceliar/phony)
- Distributing shared state from the server to client connections via [Pub/Sub](https://github.com/cskr/pubsub)

## Deployment

- currently deployed on [fly.io](https://fly.io/) &rarr; [mermaidlive.fly.dev](https://mermaidlive.fly.dev/)
- [docker compose](./docker-compose.yml)

## Experiments

### Observing Replication in Docker

to start 3 initial replicas:

```shell
docker compose up -d
```

&rarr; visit and reload the UI: [http://localhost:8080/](http://localhost:8080/)

stop 2 replicas:

```shell
docker stop mermaidlive-mermaidlive-2 mermaidlive-mermaidlive-3
```

&darr;

log:

```log
mermaidlive-1 | Peers changed [172.19.0.4 172.19.0.5] -> []
```

reload the UI a couple of times and re-start the replicas:

```shell
docker start mermaidlive-mermaidlive-2 mermaidlive-mermaidlive-3
```

&darr;

<!-- #region commentray:observing-replication-in-docker -->

log:
<!-- #endregion commentray:observing-replication-in-docker -->

```log
mermaidlive-1 | Peers changed [] -> [172.19.0.4 172.19.0.5]
mermaidlive-1 | Connecting to tcp://[172.19.0.4]:5000
mermaidlive-1 | Connecting to tcp://[172.19.0.5]:5000
mermaidlive-2 | New visitor count: 25
mermaidlive-3 | New visitor count: 25
mermaidlive-2 | Peers changed [172.19.0.2] -> [172.19.0.2 172.19.0.5]
mermaidlive-2 | Connecting to tcp://[172.19.0.5]:5000
mermaidlive-3 | Peers changed [172.19.0.2] -> [172.19.0.2 172.19.0.4]
mermaidlive-3 | Connecting to tcp://[172.19.0.4]:5000
```

observe, how the replicated visitor count is propagated to the replicas.

Scale replicas for further experiments, e.g.:

```shell
docker compose scale mermaidlive=5
```

copying the replica file to the local filesystem reveals the structure of the G-Counter:

```shell
docker compose cp mermaidlive:/appdata/my.gcounter .
```

&darr;

```json
{
  "peers": {
    "3d226c43af66": 7,
    "c2206af9aba2": 9
  }
}
```

which results in the observable counter value of `16`.

## License

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fd-led%2Fmermaidlive.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fd-led%2Fmermaidlive?ref=badge_large)
