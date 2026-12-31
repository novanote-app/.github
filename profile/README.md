<img src="./assets/hero.svg" width="100%" alt="NovaNote workspace: a chat message links to issue NOVA-128, the issue links to a document two people are editing, and AI summarizes the conversation" />

**Slack, Jira and Confluence in one platform, with HR management and a built-in LLM.** NovaNote is made for small teams that are tired of switching between five tools and copying work from one to the next.

⚡ **Used by 20+ teams and organizations**

## One app instead of five

| Your team needs to | Usually | In NovaNote |
| :-- | :-- | :-- |
| Talk | Slack | Channels, threads and video calls |
| Track work | Jira | Issues, milestones and boards |
| Write things down | Confluence | Live documents, edited together |
| Manage people | A separate HR tool | Departments, time off and hiring |
| Get help from AI | Another tab | An assistant inside your chats and calls |

## What's inside

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="./assets/icons/chat.svg" width="40" alt="" /><br />
      <b>Chat and calls</b><br />
      Channels, threads and direct messages, plus video calls with screen sharing.
    </td>
    <td width="33%" valign="top">
      <img src="./assets/icons/issues.svg" width="40" alt="" /><br />
      <b>Issues and boards</b><br />
      Track work on a board, group it by milestone and link it from any chat.
    </td>
    <td width="33%" valign="top">
      <img src="./assets/icons/docs.svg" width="40" alt="" /><br />
      <b>Live documents</b><br />
      Write together in real time. Yjs CRDTs merge every edit, with no conflicts.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <img src="./assets/icons/people.svg" width="40" alt="" /><br />
      <b>HR management</b><br />
      Departments, staff, time off, remote days and public holidays.
    </td>
    <td width="33%" valign="top">
      <img src="./assets/icons/hiring.svg" width="40" alt="" /><br />
      <b>Hiring</b><br />
      Vacancies, candidates and talent pools, next to the team that is hiring.
    </td>
    <td width="33%" valign="top">
      <img src="./assets/icons/ai.svg" width="40" alt="" /><br />
      <b>Built-in AI</b><br />
      Summarizes chats, translates messages, transcribes calls and answers questions.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <img src="./assets/icons/calendar.svg" width="40" alt="" /><br />
      <b>Calendar and planner</b><br />
      Meetings and to-dos in one view, so the day has a plan.
    </td>
    <td width="33%" valign="top">
      <img src="./assets/icons/files.svg" width="40" alt="" /><br />
      <b>Files</b><br />
      Shared drives with versions and previews.
    </td>
    <td width="33%" valign="top">
      <img src="./assets/icons/search.svg" width="40" alt="" /><br />
      <b>Search</b><br />
      One search for messages, issues, docs and the text inside files.
    </td>
  </tr>
</table>

## A normal day in NovaNote

1. **Someone reports a problem in chat.** The team opens an issue and links it right there.
2. **The team fixes it.** Chat, issue and owner are in one place, so nobody asks for context twice.
3. **Two people write the guide together,** in the same document, at the same time.
4. **Anyone who missed it reads the AI summary** and catches up in a minute.

## How it works

<img src="./assets/architecture.svg" width="100%" alt="NovaNote architecture: clients send transactions to the transactor, which stores them in CockroachDB and streams events through Redpanda to search, notifications and background work" />

Every feature is a plugin on one transaction engine and one data model. That is why a message, an issue and a document can link to each other without an integration.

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
