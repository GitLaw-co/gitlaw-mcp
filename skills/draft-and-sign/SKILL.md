---
name: draft-and-sign
description: Draft a new contract in GitLaw from a template or a description, review it with the user, and send it for e-signature. Use when the user asks to create, draft, or prepare an agreement and get it signed.
---

# Draft a contract and send it for signature

1. If you have not called `guide` in this session, call it first.
2. **Gather the facts.** Ask for what you need: document type, parties, jurisdiction, and key
   terms (dates, amounts, duration). `list_contacts` finds parties the user already has. Ask
   whether the user is one of the parties, and which one; if so, use their `name` and `email` from
   `whoami` (and the organization's `name` for a company party). GitLaw's assistant asks no
   questions while it drafts, so settle these first.
3. **Look for a template.** Call `search_templates` with the document type (and `jurisdiction`
   if known). If a result fits, tell the user which one you will use.
4. **Draft.** Call `delegate` with a `request` asking for the new document and describing the
   parties and terms, the `templateId` if you chose one, and `jurisdiction` if known. Reuse the
   `chatId` and `organizationId` from earlier `delegate` calls. Drafting can take minutes. The new
   document comes back in `newFiles`: take its `fileId` and show its `url`.
5. **Review with the user.** Read the draft with `read_document` and summarise it. For questions
   about whether terms are standard or risky, call `delegate` with the `fileId` and the question,
   and present GitLaw's answer. Change the draft only when the user asks: if it departs from the
   terms the user gave, point that out and ask before changing it. Apply requested changes: a
   narrow change you can state exactly (wording, a clause inserted or deleted, formatting, lists,
   table rows and columns added or removed, smart fields, accepting or rejecting changes the user
   names) with `read_document`, then `apply_operations` against the `revision` it returned; a
   change that needs judgement with `delegate` and the `fileId`. Edits save directly unless the
   user asks for tracked changes (`mode: "track_changes"`).
6. **Confirm signers.** Show the user each signer's name and email, listed in the order the
   parties appear in the document, and get an explicit yes. Signing emails go to people outside
   GitLaw.
7. **Send.** Call `send_for_signature` with the `fileId` and the confirmed `signers`. If it
   returns `VALIDATION_ERROR` because the document has no signature block or signature line for each
   signer, tell the user what the error says and give them the returned `url`. Use
   `fieldsAtBottom: true` only if the user asks.
8. **Track.** Keep the returned `requestId`. Use `get_signing_status` when the user asks about
   progress, and `export_signed_pdf` once the request is completed.
