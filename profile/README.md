<img src="./assets/hero.svg" width="100%" alt="NovaNote: a chat message becomes an issue, and the issue links to a document two people edit together" />

**NovaNote is one workspace for a whole team.** Most teams talk in one app, track work in a second, write in a third and manage people in a fourth. NovaNote puts all of that on one shared data model that you can host yourself.

## What's inside

<table>
  <tr>
    <td width="50%" valign="top"><h3>Chat and calls</h3>Channels, threads and direct messages, with audio and video over LiveKit.</td>
    <td width="50%" valign="top"><h3>Issues</h3>Plan and track work, linked to the conversation it came from.</td>
  </tr>
  <tr>
    <td valign="top"><h3>Live documents</h3>Write together. Yjs merges everyone's edits, so nobody overwrites anybody.</td>
    <td valign="top"><h3>People</h3>Team and HR tools beside the work, not in another system.</td>
  </tr>
  <tr>
    <td valign="top"><h3>Search</h3>One search across messages, issues, documents and the text inside files.</td>
    <td valign="top"><h3>AI built in</h3>An assistant that lives in the workspace.</td>
  </tr>
</table>

## How it works

<img src="./assets/architecture.svg" width="100%" alt="NovaNote architecture: clients send transactions to the transactor, which stores them in CockroachDB and streams events through Redpanda to search, notifications and background work" />

Each feature is a plugin over the same transaction engine. A change is checked and saved once, then streamed to everything that needs it: search, notifications and background jobs.

## Run your own

You need Docker, and a machine with at least 2 vCPUs and 8 GB of memory.

```sh
git clone https://github.com/novanote-app/Novanote-Cloud.git
cd Novanote-Cloud
./setup.sh --quick
```

Then open <http://localhost:8087>. This starts the upstream Huly images with NovaNote's settings. Calls and the AI assistant need extra services, which are off by default.

The quick setup is for trying it locally. For a real server, follow the [self-hosting guide](https://github.com/novanote-app/Novanote-Cloud#readme), which covers Docker Compose, Kubernetes and Helm.

## Repositories

| Repository | What it is |
| :-- | :-- |
| [**NovaNote-LIVE-SERVICE**](https://github.com/novanote-app/NovaNote-LIVE-SERVICE) | The platform: web and desktop apps, plugins, data models and backend services |
| [**Novanote-Cloud**](https://github.com/novanote-app/Novanote-Cloud) | Everything needed to host it yourself |

The other repositories are earlier versions and experiments.

<code>Svelte</code> <code>TypeScript</code> <code>Node.js</code> <code>Yjs</code> <code>ProseMirror</code> <code>LiveKit</code> <code>Redpanda</code> <code>Elasticsearch</code> <code>CockroachDB</code> <code>MinIO</code> <code>Electron</code>

## Built on open source

NovaNote is built on the [Huly platform](https://github.com/hcengineering/platform), under the Eclipse Public License 2.0.

<p align="center">Made by <a href="https://github.com/BharanitharanKR">Bharanitharan K R</a></p>
