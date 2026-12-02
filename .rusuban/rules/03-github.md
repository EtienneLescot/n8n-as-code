# Writing on GitHub

- **Every message on GitHub is in English**: short, warm and factual. Thank contributors.
- **What agents may post on their own is factual**: a request for information, a duplicate, a
  reminder, a review of a bug fix, a request to rebase, `@coderabbitai review`.
  Never on their own, always a card first: a refusal, closing a feature, a product answer.
- **Approve a fork's CI only after reading the head's diff.** The diff must hold no secret, no network
  access, no install hook (`preinstall`, `postinstall`, `prepare`) and no doubtful dependency. Any
  change under `.github/` or `scripts/` goes to the owner on a card.
- **Finishing a contributor's bug fix happens on their branch**, never in a competing PR, and their
  name stays on their commits.
