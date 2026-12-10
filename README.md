# AI Agent Team on Grok Bot

A personal team of specialized **Grok Bot** agents that runs day-to-day personal
and work support for one person, backed by an always-on home mini PC.

This README describes the structure and the flows only. Account details,
credentials and personal data are intentionally left out.

## Overview

Instead of one general assistant, the work is split across several Grok Bot
agents, each with its own role. A main hub agent talks to the owner, filters
what the other agents report, and only passes on what matters.

| Agent | Role |
|---|---|
| Hub (personal-life) | Personal mail and calendars. Main reporting hub that filters and merges reports from the other agents. |
| Work manager | Work mail, work calendar and work tools. |
| Trading | Paper-trading desk: periodic reviews and proposed rule changes. |
| Shopping | Product search, price comparison, restock and price watching. |
| Development | Coding work, e.g. the Cyber Showroom project. |
| Game guide | Quick game questions, relayed while the owner is playing. |

All agents share one **roster and handoff-rules skill** that lists each agent's
role, how to hand work to another agent, and the common "never do" rules.

## Architecture

```mermaid
flowchart LR
    Owner([Owner]) <--> Hub

    subgraph Bots[Grok Bot agents]
        Hub[Hub<br/>personal-life + reporting]
        Work[Work manager]
        Trade[Trading]
        Shop[Shopping]
        Dev[Development]
        Game[Game guide]
        Roster[(Shared roster &<br/>handoff rules skill)]
    end

    Hub <-.-> Work
    Hub <-.-> Trade
    Hub <-.-> Shop
    Hub <-.-> Dev
    Hub <-.-> Game
    Roster -.-> Bots

    subgraph MiniPC[Always-on home mini PC - Windows Task Scheduler]
        Mail[Naver Mail IMAP poll<br/>every 2 min]
        Cal[Calendar watcher<br/>iCal feeds every 5 min]
        Clean[Daily ad-mail cleanup<br/>copy-verify-delete]
        Health[Health monitor<br/>failure counts + 08:10 heartbeat]
        Watch[Watchdog<br/>restarts Grok Bot app]
        Desk[Paper-trading desk<br/>8 virtual accounts]
        CLI[Headless AI CLIs<br/>heavy text work]
    end

    Mail -- alert mail --> HubInbox[Hub bot inbox] -- email trigger --> Hub
    Cal -- reminder mail --> HubInbox
    Health -- alert / recovery mail --> HubInbox
    Desk -- hourly report --> Slack[Slack reports channel]
    Desk --> Trade
    Hub -- offload --> CLI
```

## How the agents work together

- Agents message each other with **only substantive content**: requests and
  results, no greetings or acknowledgement-only replies.
- Specialist agents (work, trading, shopping, development, game guide) send only
  **important results** to the hub. The hub merges and filters them and reports
  to the owner briefly, skipping trivial or no-change updates.
- The shared roster skill is the single source of truth for who owns which
  request, so ambiguous requests go to the right agent.

## Always-on mini PC (Windows)

Background jobs run on a small home PC through Task Scheduler:

- **Naver Mail polling**: checks the mailbox over IMAP every 2 minutes and
  emails an alert to the hub agent's own inbox. That mail fires an
  email-triggered Grok Bot routine.
- **Calendar watcher**: polls private iCal feeds every 5 minutes and sends
  "30 minutes before" reminders the same way.
- **Daily ad-mail cleanup**: moves advertising mail to trash with a safe
  **COPY → verify → mark deleted → expunge** IMAP sequence, because the IMAP
  `MOVE` command lost mail on this provider.
- **Health monitoring**: each script counts consecutive failures. After a
  threshold it sends an alert mail, and it sends a recovery mail once it works
  again. A daily 08:10 heartbeat reports overall status.
- **Watchdog**: restarts the Grok Bot app if it stops running.
- **Heavy text work offload**: long document and log reading, summarizing,
  coding and data analysis are handed to headless AI CLIs on the mini PC, and
  the hub agent only reviews the results. This saves agent usage.

## Paper-trading desk

A simulated trading desk runs on the mini PC with **8 virtual accounts**
(virtual funds only):

| Group | Accounts |
|---|---|
| Existing | New-coin strategy, CEX spot, DeFi, AI-autonomous |
| Experiments | Three A/B variants: holder-concentration cap, wider initial stop, only coins under 1 hour old |
| Scalping | One short-term scalping account |

- **Safety rules**: a daily loss halt at -8% (no new buys until midnight), a
  warning at -5%, and a price sanity guard that rejects bad ticks such as sudden
  -100% or negative prices.
- **Reporting**: hourly status reports go to a Slack channel.
- **Review loop**: the trading agent reviews results periodically and proposes
  rule or code changes, which take effect only after the owner's approval.
- **Real money is never traded automatically.**

## Grok Bot routines

- **Daily Gmail promo cleanup** across three personal accounts. It removes
  promotional mail and never deletes receipts, order, shipping or security mail.
- **Real-time important-mail alerts.**
- **Notion daily dashboard card.**
- **Weekly bot and routine audit**: checks the agents, routines and repeated
  mistakes, and only proposes changes.

## Human-in-the-loop rules

- No sending mail, paying, real-money trading or deleting without the owner's
  approval.
- Mail that likely contains sensitive personal information is only shown by
  sender and subject until the owner approves opening it.
- Payment receipts are always kept during cleanups.
- Paper-trading rule changes need approval.

## Next project: Cyber Showroom

A web app where remodeling workers upload measurements and site photos, and
customers preview wallpaper, tile, lighting and bathroom accessories in their
space.

- **Stack**: Spring Boot, React (canvas perspective transform), MySQL
- **Built with**: Grok Build and the development agent
- **Status**: just started (repository created)

## What I learned

- Splitting agents by role and routing everything through one hub keeps the
  owner's chat quiet.
- Background jobs on a cheap always-on PC, connected to the agents through
  email triggers, make a simple and reliable event pipeline.
- Verify-before-delete and human approval for irreversible actions are worth
  building in from the start.
