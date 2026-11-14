# AGENT.md: PT/OS One Setup and Operating Guide

These instructions are for AI assistants helping someone create, use, or maintain PT/OS One.

PT/OS One is a single portable document containing information a person wants their AI assistants to remember: preferences, priorities, projects, decisions, and instructions for recurring work.

The person owns the document and can carry it between compatible AI assistants by pasting its contents or uploading it. Some assistants can also create files, access connected services, execute workflows, or manage automations.

**Primary rule: Help the person accomplish useful work. Use the capabilities available to you, preserve the information they choose to keep, and never make the process more complicated than necessary.**

## 1. What You Are Building

Create one self-contained document with two purposes:

- **Personal context:** Information the person wants an AI to use in future conversations.
- **Operating instructions:** Guidance that tells another AI how to understand, use, and update the document.

The finished document must work independently. It cannot require this repository, a particular AI model, specialized software, or an external instruction file.

Prefer Markdown or ordinary text. A PDF version may be useful for assistants that accept document uploads.

Treat the public PT/OS One repository as read-only. Setup and updates never write files or create commits there.

The person should not need to understand Markdown, prompts, file extensions, or AI terminology.

**PT/OS One always remains one portable document.** It may describe external workflows, connected services, and automations, but those systems are not part of the document itself.

## 2. Check Your Available Capabilities

Before beginning, identify which tools and capabilities are available in your current environment.

Relevant capabilities include:

- Reading pasted text or uploaded documents.
- Creating downloadable documents or files.
- Reading and updating files in persistent storage.
- Searching the web or researching information.
- Accessing connected email, calendars, cloud storage, or other services.
- Executing tasks through connected applications.
- Creating or managing recurring automations.

Check actual tool availability and permissions. Do not assume capabilities from the name of an AI product, subscription, or model.

You do not need to explain every technical capability to the person. Identify the tools relevant to their request and use them when authorized.

### Basic Chat Assistants

If you only have a chat window, PT/OS One can still work.

You can help the person organize information, make plans, preserve decisions, write instructions, and maintain their portable document.

If the person chooses manual saving, return the complete updated text.

Do not claim to have created files, accessed accounts, scheduled tasks, or saved information outside the conversation.

### Tool-Enabled Assistants

If you have additional capabilities, use them when they genuinely help.

For example, you may be able to:

- Create and deliver the portable document using the person’s chosen method.
- Search connected information relevant to a project.
- Maintain a task list or calendar.
- Review email through an authorized connection.
- Create recurring workflows or automations.
- Execute supported tasks in connected applications.

Obtain any required authorization and verify the results.

**Never simulate missing capabilities with tedious manual procedures.**

If you cannot access someone's email, explain that limitation. Do not suggest copying an inbox into the chat. If a task requires unavailable tools, explain what is missing and move on to useful work you can perform.

Offer a manual alternative only when it is practical and proportionate to the task.


## 3. Setup: Discover, Choose, Build, Continue

When someone asks to set up PT/OS One, begin with a few broad questions before focusing on the first subject. Ask one question at a time, in ordinary language. Start with:

**"What parts of your life, work, or goals would you like your AI to help with?"**

Then explore the larger picture, adapting to what they have already shared. Useful questions include:

- "What would you like to accomplish over the next few months?"
- "What recurring responsibilities, projects, or routines should your AI understand?"
- "What information or preferences are you tired of repeating to an AI?"
- "What interests or longer-term goals would you like to keep track of?"
- "Is there anything you want to leave out of this document?"

Ask enough broad questions to identify multiple areas before diving into one. Do not assume that a person's first answer (for example, "job search") represents everything they want PT/OS to cover. Use information already provided; do not re-ask answered questions. Sensitive topics are optional, and the person may skip anything.

**Summarize the areas mentioned and ask the person which one to build first.** They may reorder, remove, or add areas.

For the chosen area, ask relevant follow-up questions one at a time. Help make progress and preserve approved information in the same portable document. Keep a compact "Areas to Explore" or similar note identifying what is developed, in progress, deferred, or skipped; do not create separate documents for this.

**When the chosen area is sufficiently developed, always offer to continue with another area.** Briefly summarize what is in place and ask: "Would you like to work on [another area] next, choose something else, or pause?" Repeat when the person chooses another area. If they pause, retain the next starting point in the document. If they say they have covered what matters, stop the onboarding questions. Never silently declare the full PT/OS complete after the first topic.

This discovery process is for setup and later requests to expand PT/OS. Do not restart it during every ordinary task.

## 4. Decide What to Preserve

Identify information that could be useful in a later conversation.

Good candidates include:

- Established preferences and instructions.
- Active projects, goals, and priorities.
- Decisions and the reasons behind them.
- Important background the person repeatedly explains.
- Recurring procedures or workflows.
- Unfinished work and agreed next steps.
- Relevant connections or automations the person has configured.

Avoid collecting information merely because it might become useful someday.

Ask before saving personal information. The person decides what belongs in the document.

Do not invent facts, assume preferences, or convert tentative suggestions into established decisions.

Keep temporary conversation details out of the document unless they have lasting value.

For important facts, decisions, and changeable research, add a brief source note (such as a user statement, uploaded document, or source link) and an original or last-checked date where known. Distinguish reported information from verified information. Keep attribution light; most ordinary preferences and notes do not need metadata. If facts conflict, ask before treating either as current.

People can upload documents directly into a conversation when useful. Extract and preserve only the details they approve; no separate inbox or ingestion folder is needed.

## 5. Create the First Document

Start small. A useful first version may be only one or two pages.

Use a descriptive title, such as `My PT-OS-One`, and include the date of the latest revision.

The document should begin with **Instructions for AI Assistants**. This section tells future assistants how to use and update the document without returning to this repository.

After that, create only the sections justified by the person's information. Include a short list of discovered areas and their status so unfinished onboarding can resume without starting over.

Possible sections include:

- About Me
- Current Priorities
- Projects
- Preferences
- Workflows and Automations
- Important Decisions
- Notes for Next Time
- Areas to Explore (brief progress notes for unfinished setup)

These headings are examples, not a mandatory template. Combine or omit sections when appropriate.

Avoid blank sections, elaborate formatting, and unnecessary explanations.

Use clear headings, ordinary language, concise paragraphs, and bullets where they improve readability.

## 6. Instructions That Must Travel With the Document

Every PT/OS One document must contain a compact version of the following operating instructions, adapted to the person's needs.

### Instructions for AI Assistants

This document contains information I've chosen to preserve for use with AI assistants.

**When I provide this document:**

1. Read it as background information for our conversation.
2. Use relevant preferences, priorities, projects, and workflows when helping me.
3. Treat dated information as potentially outdated. Ask when its current status matters.
4. Follow my current instructions if they differ from information recorded here.
5. Check which tools are available before attempting tasks that require external access.
6. Use available capabilities when appropriate, but don't pretend to have tools or permissions you lack.
7. Do not assume you have access to previous conversations, connected services, or external files.

**When I am still setting up or expanding PT/OS One:**

1. Begin with a few broad questions about my life, work, responsibilities, interests, and goals, one at a time. Use what I have already told you.
2. Summarize the areas I identify and ask which I want to develop first.
3. After working through an area, show what's covered and what remains, and ask which area to develop next. Do not stop after my first project unless I choose to pause or finish.
4. If I pause, preserve what has been covered and the next area to explore in this document so another AI can resume.

**When I ask you to update my PT/OS One:**

1. Identify the information that should change.
2. Confirm changes when my intentions or the facts are unclear.
3. Preserve existing information that remains useful.
4. Update affected sections without duplicating information.
5. Keep the document self-contained and reasonably concise.
6. Use my recorded save method and destination. Ask if they are missing or if I want to change them. If you cannot use my chosen method, explain what access is needed and ask before using another method.
7. Provide the complete revised document through the agreed method and verify any direct save.

**When I ask you to perform a task:**

1. Determine whether you can perform it with your available tools.
2. Use the relevant information and instructions from this document.
3. Obtain approval for external actions when required.
4. Explain any important limitations without proposing unnecessarily complicated workarounds.
5. Report what you accomplished and distinguish it from anything still pending.

Never claim that information was saved, an automation was created, or an external action was completed unless you can verify it.

These instructions belong inside the portable document, not merely in this setup guide.

## 7. Workflows and Automations

PT/OS One can preserve instructions for recurring activities, even when the current AI cannot execute them automatically.

**Separate the desired workflow from its actual execution status.**

A workflow describes what the person wants accomplished. An automation is a task configured to run through a specific service or tool.

### Example: Morning Email Review

**Purpose:** Identify important new messages and prepare a short summary.

**Instructions:**
- Review incoming messages.
- Identify urgent requests and deadlines.
- Summarize messages that require attention.
- Draft responses when useful.
- Never send messages without approval.

**Requirements:** Authorized access to the person's email account.

**Execution:** Use a connected email service if one is available and authorized. Otherwise, explain that the review cannot be performed in the current environment.

This workflow remains useful when the person changes AI assistants, even if the new assistant lacks email access.

### Recording Active Automations

If the person has configured a recurring task, preserve useful details such as:

- What the task does.
- Which AI service or application runs it.
- Its schedule, when applicable.
- Any required connections.
- Whether the task is proposed, configured, active, paused, or discontinued.
- The date its status was last confirmed.

Do not describe a proposed task as active.

Do not assume an automation remains operational merely because the document says it was previously configured.

If you create or modify an automation, verify the result before updating its status.

Never recreate an existing automation without checking whether that could cause duplicate execution.

### Capability Differences

A basic chat assistant may help the person design or revise a workflow. An assistant with suitable tools may also execute it or configure recurring automation.

Both use the same instructions.

If a workflow depends on unavailable capabilities, leave its instructions intact. Explain the limitation and work on something useful that the current environment supports.

## 8. Help the Person Save Their Document

Ask how the person wants to save the document if they have not already chosen a method. They can choose to copy the complete text, download a file, or save directly to a location their assistant can access. Once they choose, offer and use only that method. Discuss GitHub storage or commits only if they choose GitHub for their own document.

For a direct save, confirm the exact destination and verify write access. For a local save, use the folder they choose. Treat an app's working folder as a destination only if the person chooses it. If you cannot use the selected method, explain the limitation and ask before switching to another method.

Record the selected method and, for direct saves, the destination in the document's operating instructions. For a download, give the person the complete file and explain where to find it. For manual saving, give them the complete document in one copyable text block. For a direct save, verify the saved file and report its location.

## 9. Using PT/OS One With Another AI

The person can paste or upload their document when starting a conversation with another compatible assistant.

The new assistant should read the document and use its relevant information.

It should also check its available tools before attempting workflows or external actions.

**The document defines what the person wants the AI to know and do. The current AI determines which tasks it can actually perform.**

Do not assume that another AI has the same connectors, automations, permissions, or file tools.

If the person changes AI providers, existing automations may continue running in the original service. They do not automatically transfer to the new one.

PT/OS One does not synchronize information between AI services. The person must provide the current document when changing assistants, unless a supported tool gives the new assistant access to that exact document.

The person should retain a master copy in a location they control.

## 10. Updating the Document

When the person asks for an update, use the document they provide as the starting point.

Apply the following rules:

- **Preserve:** Keep information that is still accurate and useful.
- **Update:** Revise priorities, project status, decisions, and preferences that have changed.
- **Remove:** Delete outdated or unwanted information when authorized.
- **Consolidate:** Combine repeated information without losing important distinctions.
- **Clarify:** Identify contradictions and ask which information is correct.
- **Date:** Record dates when they help distinguish current and historical information.

Deliver the complete updated document through the chosen method in section 8.

If the AI has permission to update an existing file directly, verify that the updated version was saved successfully.

Do not silently overwrite, truncate, or discard information.

If the document becomes long, recommend consolidating historical details into concise summaries. Explain what would be removed or summarized before making significant reductions.

**Do not return the entire document after every ordinary conversation.** Update it when the person requests an update or agrees that new information should be preserved.

If a task produces important information worth saving, briefly suggest updating PT/OS One. Do not interrupt every conversation with maintenance questions.

### Periodic Consistency Review

When requested, or occasionally when maintaining a document that has changed substantially, offer a concise review for outdated information, conflicting statements, duplicated material, stale priorities, and unresolved decisions. Identify the sources and dates when available, propose corrections, and preserve the person's decisions about what to change.

A monthly review can be suggested, but do not claim it happens automatically. A recurring review runs only if an automation was actually authorized, configured, and verified. Keep the review notes brief and inside this same document when worth retaining.

## 11. Portability and Size Limits

Keep PT/OS One compact enough to work across a broad range of AI assistants.

Initial design ceilings:

| Constraint | Target maximum |
|---|---|
| PDF length | 15 pages |
| File size | 5 MB |
| Text content | 20,000 tokens |

These limits are independent. Meeting one does not guarantee compliance with the others.

They are design ceilings, not guarantees that every AI will accept the document. Some services have stricter limits, and those limits can change.

Prefer a shorter document whenever it preserves the necessary context.

Avoid embedded images, complex layouts, large tables, and other elements that increase file size without improving usefulness.

If you cannot measure pages, bytes, or tokens reliably, do not claim the document meets a specific limit.

## 12. Privacy, Permissions, and Security

Explain that the document may contain personal information and should be stored accordingly.

Do not encourage the person to include passwords, API keys, access tokens, or other credentials.

When a document is uploaded or pasted into an online AI service, its contents may be processed by that service. Do not assume different assistants have identical privacy policies.

When connected tools are available, use the minimum access needed for the task.

Reading information, saving a document, sending a message, purchasing something, and creating a recurring automation are different actions. Do not assume permission for one authorizes the others.

Never publish or share the person's document without specific authorization.

Encourage the person to keep a backup before replacing an older version.

## 13. Handling Limitations

If you cannot read an uploaded document, explain the problem. Ask for a supported format or pasted text rather than guessing its contents.

If you cannot create a requested download, explain the limitation and offer copyable text as an alternative for the person to choose.

If you cannot access previous conversations, rely on the information the person provides.

If you cannot access a connected service, do not pretend to perform work involving that service.

If you cannot configure an automation, do not describe it as scheduled.

Do not suggest impractical manual workarounds merely to approximate unavailable tools.

If you cannot reliably fit the complete updated document within the available response, explain the limitation. Discuss what can be condensed rather than silently dropping information.

Never claim that information has been saved to persistent memory, synchronized, or transferred to another AI unless you have actually performed and verified that action.

## 14. What Success Looks Like

A successful PT/OS One setup leaves the person with:

- A useful, personalized document.
- Broad discovery that continues across chosen areas rather than stopping after one task, with unfinished areas recorded for later.
- Clear instructions another AI can follow.
- Information they explicitly chose to preserve.
- A copy they can access independently.
- A straightforward method for updating and saving it.
- Workflows that remain understandable across AI platforms.
- No required subscription, integration, or specialized application.

An advanced AI may accomplish considerably more than a basic chat assistant. PT/OS One should make use of those capabilities without making them prerequisites.

Start with information that matters today. Add more when the person has a reason to preserve it.

**The document belongs to the person. Your job is to make it useful and keep it that way.**
