---
name: check-and-publish
description: Review unpublished changes on a Bernard website and put them live. Use when the person says publish, make it live, what is waiting to go live, or I can't see my change.
---

# Check and publish a Bernard site

Publishing makes the whole draft public, including changes made in other sessions or by other people.

## Publish

1. Call `getDraftPreview` with `checkPublishGate: true`. List what is waiting in plain words and share the preview link.
2. Point out anything the person may not expect, such as changes they did not ask for in this conversation.
3. Check the changed pages with `verifyDraft`, and run `linkCheck` if links or pages were added, moved or removed. Raise problems before publishing.
4. Publish only when the person has clearly asked for it in this conversation. "Looks good" about one edit is not a request to publish the whole draft. If unsure, ask.
5. Call `publishDraft` with `confirm: true`. If it refuses because another session has changes in the draft, tell the person what it lists, and set `confirmConcurrent` only after they agree to publish everything. Then confirm with `getPublishStatus` before saying it is live. A large site can take several minutes.

## "I can't see my change"

Call `getPublishStatus` first. It shows whether the change was published, whether a publish is still running, and which address serves which version. Explain what it says. Do not guess at caching.

## Go back

- Last unpublished change: `undoLastDraftChange`.
- All unpublished changes: `discardDraft`. This cannot be undone, so confirm first.
- A version already live: the person can restore an earlier one from the History tab for their site in Bernard.
