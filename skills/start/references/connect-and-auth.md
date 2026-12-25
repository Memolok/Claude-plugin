# Connecting to Memolok

## How the connection works

The plugin ships one thing — the server URL:

```json
{
  "mcpServers": {
    "Memolok": {
      "type": "http",
      "url": "https://mcp.memolok.ai/"
    }
  }
}
```

Connecting identifies the client automatically — it registers itself, or presents a metadata document it hosts — and opens a browser to sign in at `memolok.ai`. There is no client id, no client secret, and no token to paste.

**Never ask the user for a client id or a client secret.** None exist in this system. If a client's Advanced settings offer those fields, they must be left empty — a stale value there causes the connection to fail.

An account is required, and there is no public sign-up. Accounts are provisioned by a Memolok administrator.

## Editor and command-line clients

Clients that run outside a browser — Cursor and other editors, command-line agents — sign in the same way. The client opens the sign-in page in the user's browser and receives the result on a loopback address on the user's own machine. Their configuration is the URL alone: there is no header to set and no credential to put in it.

## Diagnosing a failure

Start with `ping`. It is the only tool that tells you about the connection rather than the ledger.

| Symptom | Meaning | Fix |
| --- | --- | --- |
| Tools absent entirely | The server was never connected | Connect it in the client's settings |
| A connector for `https://www.memolok.ai/mcp` offers only a notice saying Memolok has moved, or fails to connect | That is Memolok's former address, and it no longer serves Memolok | Update the pack, remove that connector, and connect `https://mcp.memolok.ai/` instead |
| Every call returns unauthorized | No valid sign-in | Reconnect to run the browser sign-in again |
| `The access token names a Memolok user that no longer exists.` | The sign-in is valid but its account is gone | Reconnect to sign in again; if it recurs, an administrator checks the account |
| `The access token carries a malformed Memolok user id.` | The sign-in is valid but its identity claim is unusable | Reconnect to sign in again; if it recurs, report it |
| `Memolok Decision Ledger not found.` | Does not distinguish a ledger the user cannot see from one that is not there. Report it as ambiguous: they may not be a member, or this address may be stale | `get_MDLs` to see what they can actually reach |
| `You do not have the necessary permissions to create ledgers.` | Their account is not allowed to create a ledger | An administrator changes the account's role; a demo account creates none |
| `You do not have the necessary permissions to …` on a write | Their role on the ledger does not allow that write | An administrator changes the role |
| Writes refused and notes unreadable, other reads fine | `visitor` role | An administrator changes the role |
| "Automatic client registration isn't supported" | Server-side registration issue | Not fixable by the user; report it |

The key distinction: **not authenticated** is a connection problem, while **not a member** is a permissions problem. `ping` succeeding tells you which one you are looking at.

## An error carrying a reference

Several replies quote a `mrq_…` reference. They mean different things, and two must not simply be repeated.

| Reply | What to do |
| --- | --- |
| `Invalid arguments for this tool: …` followed by field names | Your call was malformed. Fix the named fields and call again |
| `Memolok's data service is temporarily unavailable. Try again shortly.` | An outage. Repeat the same call after a short pause |
| `This change to the Memolok Decision Record was only partly made: …` | Part of a status change or an uncommit landed. Repeat the identical call to complete it |
| `Memolok did not confirm this change, and it may have been made. …`, `Memolok's data service is temporarily unavailable, and this change may have been made all the same. …` | Nothing says what became of the change. Look whether it is there before repeating the call: `write-failures.md` in `memolok-method` |
| `Memolok hit an internal error and could not complete this request.` | Something failed on the server. **Do not retry, and do not diagnose** |

The internal-error reply is deliberately empty of detail — the server keeps the cause in its own logs and hands out only the reference. There is nothing in the message to reason from, so an explanation built on it would be invented. Say plainly that the operation failed, give the user the reference verbatim, and offer to continue with something else. An administrator can resolve a reference to the exact failure.

Retrying is worse than useless here. These are overwhelmingly deterministic faults — a rejected write shape, a misconfiguration — and an identical call fails identically while burning the user's time. If the same reference class appears twice in a session, stop and report rather than working around it.

Do not let a failure here become a reason to write the user's decision somewhere else. A record that did not reach the ledger was not recorded.

## Connections made elsewhere

A connector added in one Claude surface generally syncs to the others, so there is usually no need to add it twice. If the tools are present, it is connected.

## What to tell the user

- To connect: add Memolok in their client's connector settings using **the URL alone**, and leave any advanced credential fields empty.
- Signing in happens in a browser, against their Memolok account.
- No account: an administrator creates one; there is no self-service sign-up.
- Editors and command-line clients connect the same way: the URL alone, then a browser sign-in.

## Never

- Ask for, accept, or handle a password, a token, or a client secret in conversation
- Suggest creating an account on the user's behalf
- Retry a failing call repeatedly hoping authentication resolves itself
- Fall back to local files when the server is unreachable — they are not the ledger, and a decision written to a local file is a decision that was not recorded
