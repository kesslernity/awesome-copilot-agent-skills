# FAQ

**Do I need to install anything?** No. Download a skill's zip from its page and upload it in Agent Builder. Python and the two scripts under `tools/` are for people who edit or contribute skills, not for using them.

**Is this generally available?** No. Microsoft Learn (pages dated 4 September 2026): "Custom skills in declarative agents are in preview for organizations that are part of the Microsoft Frontier Preview." Your admin enrols the tenant, or specific users, in the Frontier program; the control defaults to no access.

**What do I need?** A qualifying Microsoft 365 Copilot licence or access through pay-as-you-go, and Frontier enrolment. Tenants that use Microsoft Purview Information Barriers cannot use custom skills in this preview.

**Where do I download a pack?** Each pack's page and the packs table on the front page link a bundle zip that holds the pack's skill zips, the Instructions text, the starters and the assembly steps.

**How many skills can one agent carry?** Eight, in Agent Builder and in the Agents Toolkit alike. That is why this repo ships packs of at most eight skills with an orchestrating instructions file, and why the 16-persona executive review suite is two agents, not one.

**Can I reuse a skill across agents?** Not in this stage of the preview; upload it to each agent.

**Can I add knowledge files and skills to the same agent?** Not yet; Microsoft lists it as a known issue with support planned. Point the agent at a SharePoint library or OneDrive folder for knowledge instead.

**Why did my upload fail with a YAML error?** Agent Builder parses the front matter as strict YAML. A description written as a plain line that contains a colon followed by a space fails, because the parser reads it as a second key. Quoting the description fixes it. Every skill here writes the description as a folded block (`description: >-`), which makes any punctuation safe. If you edit a description, keep the block form.

**Why does my agent ignore the skill?** Five checks, in this order:

1. **Use the description's words.** The agent picks a skill by reading its description. Ask for the task in the description's own words before you change anything else.
2. **One job per request.** Ask for one task, confirm the result, then ask for the next.
3. **Check the Instructions.** Open the Instructions block from the skill's page, or the pack's `agent-instructions.md`, copy all of it and paste it into the agent's **Instructions** field. Both tell the agent which skill to use for which request.
4. **Check the upload.** The skill should be listed under **Skills** in **Configure**. Upload the whole zip, never `SKILL.md` alone; for a pack, the zips inside the bundle's `skills/` folder, not the bundle.
5. **Change the description last.** If the skill still does not run, the description may not match the way your team asks. Changing it means editing `SKILL.md`, keeping the `description: >-` block form, zipping the folder again and uploading the new zip; test again in **Preview**.

For the Instructions field itself, the [Agent Instruction Block Design Guide](https://store.kesslernity.com/l/eyeauo?utm_source=github&utm_medium=faq&utm_campaign=agent_skills_repo&utm_content=design_guide_faq), $19, covers twelve patterns. Optional and paid; none of the checks above needs it. I am the author and the seller.

**Do these work in Copilot Cowork too?** The file shape is the same: a folder, a `SKILL.md` with `name` and `description` front matter, Markdown instructions, optional references. 37 of these skills started life as Cowork skills; the originals live in the sibling repository. This repo rewrote them so they do not assume Cowork's built-in skills or OneDrive save paths. They would still read correctly in Cowork, but this repo maintains them for declarative agents.

**Can a skill run scripts?** Yes, in a sandbox with no network access, no package installation and no authenticated calls. None of the skills in this repo needs one, so none ships one.

**Where are my skill files stored?** Microsoft states uploaded skill files are stored in tenant-scoped SharePoint Embedded containers, with sensitivity labels retained and honoured.

**Will a skill make decisions for me?** No. Every skill here is instructed to prepare: drafts, tables, questions, evidence requests. A typed approval in the chat is a checkpoint the skill records in its output, not an enforced hold and not an authorisation; the formal record stays in your own systems. Where a skill proposes a category, a band or a provisional score, it does so from the evidence supplied and labels it a draft; none is instructed to declare adequacy, approve, authorise or sign anything off. An instruction is not a technical control, so keep a human between the output and the decision.
