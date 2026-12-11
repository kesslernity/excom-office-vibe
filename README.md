# ExCom Office for Mistral Vibe

A free skill that turns the meeting documents you already have into a short,
decision-ready executive brief. Four jobs in one skill: prepare for a committee,
compare a proposal against the last approved decision, review what a meeting
decided, and draft the owner follow-ups.

**Start here, free:** [AI Exit Drill, free sample](https://store.kesslernity.com/l/ai-exit-drill-sample?utm_source=github&utm_medium=readme&utm_campaign=excom-mistral-port&utm_content=first_screen_free): practise switching AI vendors before your contract is renewed.

**Rolling Mistral Vibe out?** [When Not to Use AI](https://store.kesslernity.com/l/nusvz/WHENNOT26?utm_source=github&utm_medium=readme&utm_campaign=excom-mistral-port&utm_content=first_screen_paid) is the decision framework your teams need whichever model they run. Use code WHENNOT26 for 15% off until 31 December 2026: $24.65.

**More skills like this:** [137 more for Mistral Vibe](https://github.com/kesslernity/awesome-mistral-vibe-skills?utm_source=github&utm_medium=readme&utm_campaign=excom-mistral-port&utm_content=sibling_skills), and the same library for [Microsoft 365 Copilot](https://github.com/kesslernity/awesome-copilot-agent-skills?utm_source=github&utm_medium=readme&utm_campaign=excom-mistral-port&utm_content=sibling_copilot) and [AWS Quick](https://github.com/kesslernity/awesome-aws-quick-skills?utm_source=github&utm_medium=readme&utm_campaign=excom-mistral-port&utm_content=sibling_aws).

Everything it produces is a draft for human review. It never approves anything,
never edits an official register, never sends a message.

## Install

Discovery in Mistral Vibe is one level deep. The skill folder goes directly under
a skills directory, with no category folder in between, or Vibe will not see it
and will say nothing about why.

In a project, so it travels with the repository:

```bash
mkdir -p .agents/skills
cp -R skills/excom-office .agents/skills/
```

For yourself, everywhere:

```bash
mkdir -p ~/.vibe/skills
cp -R skills/excom-office ~/.vibe/skills/
```

Then start `vibe` and type `/` to confirm `excom-office` is listed.

In the web interface, create a skill and paste the name, the description and the
SKILL.md body, then paste the two reference files into the body as well, or add
them alongside the skill, which Mistral's documentation says the form allows.
Without them, a body that says to read `references/evidence-rules.md` will look
for a file that is not there.

## Check it loaded

```bash
git clone https://github.com/kesslernity/awesome-mistral-vibe-skills.git /tmp/amvs
python3 /tmp/amvs/tools/verify.py .agents/skills     # or wherever you installed it
```

`verify.py` is the checker from
[awesome-mistral-vibe-skills](https://github.com/kesslernity/awesome-mistral-vibe-skills?utm_source=excom-office-vibe-port&utm_medium=readme&utm_campaign=excom-mistral-port).
It reproduces the Vibe CLI 2.5.0 loader's own steps: the same front matter
regular expression, the same YAML parse, and the real `SkillMetadata` schema when
`mistral-vibe` is installed. This matters because that loader fails silently: a
malformed skill raises no error, prints nothing and simply does not appear.
Mistral's release notes say later versions report a skill file that fails to
parse.

## What it does not do

It does not know your organisation. It reads the sources you attach or name, and
nothing else. It will not broaden a search to your whole mailbox, will not invent
an approval from a filename or a senior author's title, and will not call a task
overdue when the meeting date or timezone is unresolved. Where the packet cannot
establish an answer it writes **Unknown** and says what it could not check.

It does not sign off. A recommendation is advice for the named decision maker, not
a recorded approval, and nothing here ever advises using an assistant for a safety
authorisation.

## Where this came from

This is the Mistral Vibe port of the skill that ships inside
[ExCom Office](https://www.kesslernity.com/products/excom-office?utm_source=excom-office-vibe-port&utm_medium=readme&utm_campaign=excom-mistral-port), a paid package
for Microsoft Copilot Cowork. The port carries the same four workflows and the same
two reference files. It leaves behind the package's guides, worked examples, source
documents and editable templates, which are what the paid package is.

Two sentences differ from the shipped text, both because the runtime differs:

| Shipped text | Here |
|---|---|
| "Use Cowork's built-in document capabilities when reading sources or producing Word and PDF files." | "Use the document and file capabilities this session exposes, a terminal or a code interpreter where one is enabled, when reading sources or producing Word and PDF files." |
| "After the one-time package activation, the user does not choose a workflow" | "Once the skill is installed, the user does not choose a workflow" |

The front matter description was rewritten as a routing condition rather than a
title. Discovery injects the name, the description and the path into the system
prompt; the body is not loaded until the skill is called, so a description that
never says when to use the skill cannot be rescued by anything below it.

Both reference files are the shipped text unchanged.

Free committee brief and follow-up templates, in Word and PDF, are at
[kesslernity.com/committee-brief-template](https://www.kesslernity.com/committee-brief-template?utm_source=excom-office-vibe-port&utm_medium=readme&utm_campaign=excom-mistral-port).

## Licence

Free to use, including inside a business and for commercial work. Free to modify,
fork and adapt. Free to pass on, as long as the licence and the credit travel with
it. Not for resale: you may not sell it, as it is or modified, as a product or as
part of one.

This is deliberately not CC BY-SA, which the other free Kesslernity repositories
use. CC BY-SA would let a third party list this on a marketplace with attribution,
and a free port of paid material should not grant more than the paid Trainer and
Reseller tier grants. Full text in [LICENSE](LICENSE).

Not affiliated with, or endorsed by, Mistral AI or Microsoft.
