---
name: retain-design
description: Writes the design for a change as a Retain build packet (proposal and design), listing every repository it touches, from the conversation, the code and the user's Retain, in the direction the user confirms; validates both, then creates the packet for /retain:apply. Use when the user runs /retain:design or accepts the design offer at the end of /retain:explore. Do not use to think a change through (retain-explore), to build a packet (retain-apply), or for other documents.
compatibility: Requires a checkout of a repository the design is for and the retain CLI (with `retain packet create`). The Retain MCP connector alone cannot write a design.
---

# Write a Retain design

A Retain design is the first half of a build packet: `proposal.md` (why, what changes, what is left out) and `design.md` (the decision and how it fits what exists). You write both here, against the real code and what the user's Retain knows, in the direction the user chose. Retain receives nothing until both are valid. The builder writes the other half (requirements and tasks) later with `/retain:apply`. `references/cli.md` gives the exact commands.

This may follow `/retain:explore` in the same conversation, or be the first step. Either way the conversation is the source: what the user said outranks anything you infer.

## Ground rules

- The CLI is the contract. Take every instruction, template and check from `retain packet instructions` and `retain packet validate`; never from memory of another format. The packet is not an OpenSpec change.
- The direction is the user's. Never pick one for them, and never let an older preference found in Retain override what they confirmed here.
- Write only the design half. No requirements, no tasks, no code changes.
- Nothing from this conversation is saved to Retain except the packet: no notes, no thread updates, no tasks marked done.
- One packet tracks the whole change, in every repository it touches. Never split a change into a packet per repository, and never tell the user a packet belongs to one repository.
- You work in this checkout. Read code here, and in another repository's checkout only when the user gives you its path. Never search the computer for other checkouts.

## Steps

1. **Check what is needed.** There must be a checkout here and the `retain` CLI must have `retain packet create` (run `retain packet create --help`). If either is missing, say which, and how to install or update the CLI, and stop.

2. **Settle the size: quick or full.** A quick change is a small fix or a follow-up to work that exists, with one evident approach. Its packet is a few lines per part, because deciding small steps up front costs tokens and ties the builder's hands. A full design is for a change with real decisions to make, or one that spans repositories, changes stored data or a public contract, or is costly to undo.
   - The user's word settles it: `quick` or `full` in the arguments, or words such as "small fix" or "just".
   - When the size is obvious from the change, take it and say which in one line.
   - When it is not obvious, ask before writing: is this a quick change, or does it need a full design? In Claude Code use the AskUserQuestion tool, elsewhere a plain question. Recommend one, with the reason.
   - If a quick change turns out to hold a real decision, say so and ask whether to make it full.

   **For a quick change**, keep the conversation as short as the packet. In step 3, read only the code the change touches, and search Retain only when the conversation points to something there. Put steps 4 and 5 in one message: the direction in a sentence, this repository, the name, and a Thread or dependency only if the conversation named one. One yes confirms them all. In step 7, write the quick form the instructions give, with no preview images unless the user asks for one.

3. **Gather what the design needs.** If the conversation has not already done so, read the code the change touches and what Retain knows about it, as the retain-explore skill does: search narrowly, read the source before relying on a hit, treat documents as drafts and memories as the record. Look for an earlier design of the same area with scope designs, by two or three distinctive words and by a short description of the idea (it matches words and meaning), trying a few wordings, and name the queries when nothing turns up. Ask about anything you cannot settle from the code or the sources, one or two questions at a time.

4. **Confirm the direction.** If the conversation has not settled one, ask the user which way to go. You may lay out the options you found, with their tradeoffs, but do not choose. Once there is a direction, state it back in one sentence and ask the user to confirm it. Write nothing until they do. That sentence opens the design's Decision section.

5. **Confirm the repositories, the name, the Thread and what it builds on.**
   - Ask which repositories the change touches. Propose this checkout's repository first (`repo` in `retain packet list`), then any other the conversation pointed to, each by its identity, such as `github.com/acme/infra` for the repository where a flag is turned on. Ask the user to confirm or change the list; never add one they did not name or confirm. A request that names no other repository means this one only. The packet has no primary repository: each one listed is built from a checkout of its own.
   - Propose a packet name: lowercase words joined by hyphens, short, naming the change. Ask the user to confirm or change it.
   - Run `retain packet status <name>` in the checkout. Names are unique across the user's account. A packet of that name in any repository that is not archived or dropped, or an `ambiguous_packet` refusal, means the name is taken: say so and ask for another. A not-found answer means it is free.
   - If the conversation drew on a Thread this change advances, ask whether to link the design to it. When several could fit, name them and ask which. With no Thread, or a no, the packet has none. Never pick one silently.
   - Ask whether the change builds on other packets: work that must land first, which this one stacks onto. A dependency may be a packet of any repository. List the candidates from `retain packet list --state handed-off --state planned --state building --state done` (name, title, state), which shows the packets that list this repository, and name any the conversation pointed to, such as a part one of the same feature or a packet of another repository the user named. Ask which, if any; never add one the user did not choose. A dependency only needs a pull request to stack onto before this one is built, not to be finished. An archived packet is finished, even with tasks left unchecked (often manual test steps nobody ticked): its work is on the default branch, so never offer it as a dependency or ask whether this one waits for it. The same holds for any candidate whose linked `pullRequests` have all merged, with none open or draft, whatever its state or unchecked tasks: its work has shipped and the user simply has not archived it. Leave it out of the question too. When the change follows on from such a packet, cite it in What exists instead, and mention that `/retain:curate-work` can archive it.

6. **Find the folder.** Run `retain packet root`. The packet's folder is `<packetsDir>/<name>`; an older CLI gives no `packetsDir`, and then it is `<root>/<accountSlug>/<name>`, or `<root>/<name>` without an `accountSlug`. Write the parts there, never in a repository. If writing there is refused, the assistant was started without access to it: stop and tell the user the flag to add when starting it, `--add-dir <root>` for Claude Code or Codex.

7. **Write the proposal, then the design.** For each part in that order:
   - Run `retain packet instructions <part>`. Follow its `instruction` and fill its `template`. For the design, read the proposal you wrote first.
   - Write the part to `<folder>/<outputPath>`.
   - Run `retain packet validate <folder>`. For each issue at error level, fix it as its `message` says, using its `fix` as the shape expected, and validate again. Warnings may stay.
   - At most three rounds per part. If errors remain after the third, stop, show the user the remaining issues, and create nothing.

   **Preview images are the exception: write the design without them unless one is needed.** One is needed when the user asks for it, or when how something looks is part of the decision and the reader could not picture it from the words: a new screen, a layout that is rearranged, a new interaction with states of its own, or a choice between visual treatments. A change to the interface is not enough by itself. Make none for new or changed wording, a color or spacing adjustment, another field, row, button or menu item that follows a pattern already on screen, a fix that restores how something was meant to look, or a change nobody sees. When in doubt, make none. Never make one when the user said not to.
   - Only when one is needed, check the CLI carries images: `retain packet create --help` mentions `previews/`. If it does not, write the design without images and say the CLI needs updating.
   - Make the fewest images that show the decision, usually one: the screen or state in question, with before and after only where the difference is the point. Use whatever you have that makes a faithful picture: a screenshot of a throwaway HTML mockup in the product's colors and type, image generation, or an annotated screenshot of the current screen. Look at each one before you use it.
   - Save each as a PNG or JPEG in `<folder>/previews/`, with a lowercase hyphenated name, at most 5 MB each and 8 in all. Mockup sources and other scratch files stay out of the packet folder and out of every repository; no repository code changes.
   - Link each in the design (or the proposal) on a line of its own: `![what it shows](previews/<name>.png)`, with alt text that says what is on screen. `retain packet validate` checks the links against the folder.
   - The images are uploaded to the user's Retain: keep real names, messages, keys and other personal data out of them, using made-up content instead.
   - If an image is needed and you cannot make one here, write the design without it and say so.

   What the design cites: in What exists, cite the code you read in this session by file path, and Retain sources by their title and date. When the change touches several repositories, say which repository each path is in. Cite code only from checkouts you read in this session; what another repository has, from the conversation or Retain, goes in marked unverified, as does anything else you did not read here. History the user's direction departs from goes in as context, not as an objection.

8. **Create the packet.** Run `retain packet create <folder>` in this checkout, which records this checkout's repository. Add `--repo <identity>` for each other repository the user confirmed, `--thread <ref>` only when the user said yes to a Thread, `--depends-on <name>` for each packet the user said it builds on, and `--title <title>` when the user named one.
   - An `invalid_request` with issues means a part failed Retain's check: fix it as in step 7 and create again. One that names a repository given twice: drop the repeat and create again.
   - An `unknown_dependency` refusal names a packet the account does not have: show the user and ask again which it builds on.
   - A `name_taken` refusal means another open packet of the account, in any repository, has the name: ask for a new name, rename the folder, and create again.
   - Any other failure: say what the command returned and stop.

9. **Report and offer apply.** Do not hold the packet back for a review of its preview images; if you added any, name each and what it shows after creating it. Say nothing about images that were not needed. Say the packet's name, state, folder and repositories (`packet.repos`) exactly as `create` returned them, and the packets it builds on with whether each is ready (`packet.dependsOn`), and that it is in Retain for the user to read, with its link: `packet.url` as a markdown link on its title, so one click opens it. Offer `/retain:apply <name>` to write its requirements and tasks and build it, now or later. With several repositories, say that each repository's tasks are built by its own `/retain:apply <name>`, run in a checkout of that repository.

## Reporting

- Say which step you are on and what the commands returned. A part that failed validation failed; show its issues.
- Never say the design is in Retain unless `create` succeeded.
- Give the packet's link exactly as `create` returned it in `packet.url`. Never build one from the name or an id: when there is no `url`, give the name and say it is under Work in Retain.
