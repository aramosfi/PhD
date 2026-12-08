# Workshop Demo — Session Log

Running log of this Claude Code session, updated as the conversation goes.

## 2026-12-08

### 1. Push a folder called SOPs
- Asked Claude to push a folder called `SOPs` to GitHub.
- The cloud session started empty: no local SOPs folder, and no GitHub repo connected.
- Claude explained how to connect GitHub (https://claude.ai/connect-github) and offered to write SOPs or accept uploaded files.

### 2. "Check now"
- Rechecked: still no SOPs folder in the container, no matches for "SOP" in Google Drive, GitHub still not connected.

### 3. Create a new repo?
- Claude couldn't create repos from the session (no valid GitHub credentials).
- Suggested creating it at https://github.com/new and granting the Claude GitHub App access.

### 4. Repo `PhD` created
- Claude attached `aramosfi/PhD`, cloned it (it was empty), and pushed the first commit on `main`.
- Added `SOPs/README.md` as a placeholder, because git doesn't keep empty folders.

### 5. Workshop Demo folder + ongoing log
- Asked for a `Workshop Demo` folder and for everything discussed in this session to be saved to the repo periodically.
- Claude created `Workshop Demo/session-log.md` (this file) and will append to it and push after each exchange.

### 6. Keeping a personal account's data out of training
- Question: on a personal account, how do I make sure my data isn't used for training?
- Answer (from Anthropic's Aug 28, 2025 consumer terms announcement):
  - Free, Pro and Max accounts have a model training setting under Privacy Settings (claude.ai/settings/data-privacy-controls). Turn it off.
  - Off: new and resumed chats and coding sessions aren't used for training; retention stays at 30 days.
  - On: they can be used for training; retention is 5 years.
  - It also covers Claude Code used from a personal account.
  - Deleted conversations aren't used for future training.
  - Turning it off doesn't remove data from training that has already started or from models already trained.
  - Feedback you submit (e.g. thumbs ratings) is kept for 5 years; whether it's used for training with the setting off wasn't confirmed.
  - Team, Enterprise, Education and API accounts aren't covered by these consumer terms; they aren't used for training by default.
