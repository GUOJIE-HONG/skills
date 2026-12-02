---
name: bad-customer
description: Play a bad customer against a change before it ships, to find what would leave users in states only a production data fix can repair, and write a Markdown report of what the spec should cover.
disable-model-invocation: true
---

# Bad Customer

Before a change ships, play a **bad customer** against it: a user who stays within the permissions the system grants but acts in ways the spec never planned for. The aim is to find, before release, what would leave real users stuck in states only someone editing production data can fix, so the spec covers those cases first. Attacks, such as injection or reaching another user's data, belong to a security review, not this skill.

## Findings

Each problem you report is a Finding of one of three classes, most severe first:

- **One-way issue**: the user's actions, all within their permissions, leave a state the user cannot undo and the system offers no way to fix, so only someone changing the data directly can repair it. Double charges, an order stuck in processing, a deletion with no way back.
- **Spec mismatch**: the system behaves differently from what the spec says, without leaving a One-way issue.
- **Breakage**: something fails, but reloading or redoing the action recovers it.

## Scope

Test what the user's prompt names. Without that, test the current branch against the point where it forked from the main branch, uncommitted changes included. When you are on the main branch, or the branch has no change of its own, list the recent commits and ask the user which to test.

The spec is whatever states what the change should do: the commit messages, the issues and spec documents the change names or touches, and the code. Find it from the diff and the commits; it has no fixed location. Where the spec and the behaviour disagree, the disagreement is a Finding.

## Plan the moves

For each user flow the change touches, work out what a bad customer would do there, specific to this system. These behaviours are a starting point, not the whole list; go wherever the system invites trouble:

- clicking twice, submitting again
- leaving halfway, going back, reloading
- two tabs or devices working on the same record at once
- changing their mind after submitting: editing, cancelling, changing back
- extreme input: empty, very long, special characters, negative numbers, dates across time zones
- acting on a slow or dropped connection
- skipping steps, such as opening a later step's URL directly
- many requests at the same moment

Done when every flow in scope has been tried with every behaviour that applies to it.

## Run the moves

Run each move for real: Claude through Claude in Chrome, Codex through computer use, and `curl` from the shell for changes with no screen, such as an API or a scheduled job. For concurrency, use several tabs or parallel `curl`, up to a few dozen requests. Heavier load needs a load-testing tool: use one the project already has, otherwise ask the user before installing one. A move you cannot run, for lack of a tool or an environment, stays in the report marked 未實測 with the reason.

Run against the URL the user gives, otherwise start the project locally. Production is the system this skill protects, never a place to test, and neither a URL's spelling nor localhost shows which data an environment uses: a local server can point at a production database. Before the first move that changes data, show the user the URL and the data behind it, such as the database host and third-party accounts in its configuration, and wait for them to confirm it is not production. A prompt that already says the environment is not production is that confirmation.

Sign in with the accounts the prompt gives, otherwise sign up through the system, otherwise ask the user.

Email, payments, SMS and other calls that leave the system cannot be called back: run them only after confirming the environment uses the provider's sandbox, and otherwise mark the move 未實測.

Change data only through the system, as a user would. Leave the test data in place, since a One-way issue is by nature data the system cannot clean up, and list what you created in the report.

## Report

Write the report in the tested repo at `testResult/bad-customer/<YYYY-MM-DD>-<branch or commit>.md`, in the user's language, with screenshots in a folder of the same name beside it. Translate the labels 未實測 and 規格未定義 when the report is in another language.

Open with the scope tested, the environment, the number of Findings in each class, and the test data left behind. Then each Finding, ordered by class and, within a class, by how many users it would reach:

- the class
- what the bad customer did, as steps
- the state the system ended up in
- what the spec says, citing where; 規格未定義 when nothing covers it
- why it is that class; for a One-way issue, why the user cannot get back and what data someone would have to change
- the suggested change to the spec
- 已實測 with the screenshot or command output, or 未實測 with the reason

Leave `.gitignore` to the user; when `testResult/` is not ignored, say so in one line. Fixing is the user's decision: give the report's path and stop.
