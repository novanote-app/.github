<img src="./assets/hero.png" width="100%" alt="NovaNote issue tracker with issues grouped into in progress, todo, backlog and done" />

## One platform for teams that can't afford five

Slack for chat. Jira for issues. Confluence and Notion for documents. Then something for calls, and something for HR. Each one is another subscription, another login and another place to look.

**NovaNote puts all of it in one workspace,** with HR management and an LLM built in. It is made for small teams that need the whole toolset and can't pay for every tool.

<img src="./assets/platform.svg" width="100%" alt="Slack, Jira, Confluence, Notion, Zoom and a separate HR tool replaced by one NovaNote workspace" />

⚡ **Used by 20+ teams and organizations**

## What you can do with it

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/shot-chat.png" width="100%" alt="Three teammates discussing an export bug in the general channel" /><br />
      <b>Instead of Slack: team chat</b><br />
      Channels, threads and direct messages.
      <ul>
        <li>Sort out a customer problem together</li>
        <li>Keep each project in its own channel</li>
        <li>Point to the issue or document you mean</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/shot-board.png" width="100%" alt="Issue board with backlog, todo and in progress columns" /><br />
      <b>Instead of Jira: issues and boards</b><br />
      Plan the work and see who owns it.
      <ul>
        <li>Move a fix from todo to done</li>
        <li>Group a release under one milestone</li>
        <li>Compare estimated and spent time</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/shot-doc.png" width="100%" alt="Export guide being edited, with a teammate's live cursor in the text" /><br />
      <b>Instead of Confluence: live team docs</b><br />
      Write specs and guides together, in real time.
      <ul>
        <li>Watch a teammate's edits appear live</li>
        <li>Keep comments under the document</li>
        <li>Go back to an earlier version</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/shot-wiki.png" width="100%" alt="Team handbook with nested pages and an onboarding checklist" /><br />
      <b>Instead of Notion: notes and wiki</b><br />
      Nested pages in teamspaces.
      <ul>
        <li>Give new people an onboarding checklist</li>
        <li>Record decisions and meeting notes</li>
        <li>Build one handbook everyone can find</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/shot-office.png" width="100%" alt="Virtual office with personal offices, meeting rooms and voice rooms" /><br />
      <b>Instead of Zoom: a virtual office</b><br />
      Rooms for video and voice, always open.
      <ul>
        <li>Walk into a teammate's office to talk</li>
        <li>Hold a weekly all hands</li>
        <li>Share your screen and turn on transcripts</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/shot-issue.png" width="100%" alt="Issue page with description, comments, status, owner and time spent" /><br />
      <b>Instead of status meetings: one page per issue</b><br />
      Description, owner, time and comments together.
      <ul>
        <li>Check the steps before you test</li>
        <li>Ask the owner a question</li>
        <li>See how long each stage took</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/shot-plan.png" width="100%" alt="Planner with unplanned to-dos next to a three-day calendar" /><br />
      <b>Instead of a planner app: your day</b><br />
      To-dos and calendar side by side.
      <ul>
        <li>Drag a to-do into a free hour</li>
        <li>Plan time for the issues you own</li>
        <li>Let people book you with a public schedule</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/shot-hr.png" width="100%" alt="HR schedule showing vacation, sick and remote days for three people" /><br />
      <b>Instead of an HR tool: time off (beta)</b><br />
      Departments, staff and leave in one calendar.
      <ul>
        <li>See who is away before you plan</li>
        <li>Log vacation, sick leave and remote days</li>
        <li>Mark public holidays for a department</li>
      </ul>
    </td>
  </tr>
</table>

**Also inside:**
- **AI:** summarizes chats and call transcripts, translates messages and answers questions
- **Search:** covers messages, issues and documents, plus the text inside PDF and Word files
- **Drive:** shared files with versions and previews

<sub>Real screenshots of NovaNote with sample data. NovaNote is not affiliated with the products named here.</sub>

## Architecture

<img src="./assets/architecture.svg" width="100%" alt="Clients connect to realtime sync, live documents and calls. The transactor saves every change in CockroachDB and publishes it to Redpanda, which feeds search, media, automation and backup workers" />

Every feature is a plugin on one transaction engine and one data model. That is why a message, an issue and a document can link to each other without an integration.

| Hard problem | How NovaNote handles it |
| :-- | :-- |
| Everyone must see a change right away | The transactor pushes each change to open clients over WebSocket |
| Two people edit the same line | Yjs CRDTs merge both edits, so nobody sees a conflict |
| Slow work must not block the app | Indexing, media and backups run as separate workers fed by Redpanda |
| Data must stay correct | CockroachDB is the source of truth, with ACID transactions |
| Files need to be searchable | A worker extracts text from PDF, DOC, DOCX, RTF and HTML into Elasticsearch |

<p align="center">
  <img src="./assets/stack.svg" alt="Svelte, TypeScript, Node.js, TipTap, LiveKit, Electron, Docker, CockroachDB, Redpanda, Elasticsearch, MinIO and Redis" />
  <br />
  <sub>Svelte · TypeScript · Node.js · TipTap · LiveKit · Electron · Docker · CockroachDB · Redpanda · Elasticsearch · MinIO · Redis</sub>
</p>

---

<p align="center">
  <b>Want to try NovaNote with your team?</b><br />
  <a href="mailto:bharani007bm@gmail.com?subject=NovaNote">Email us</a> · Made by <a href="https://github.com/BharanitharanKR">Bharanitharan K R</a>
</p>
