![CKB banner](./assets/banner.png)
# Company Knowledge Base — n8n Workflows

A two-workflow n8n system that turns a Google Drive folder into a RAG-powered Telegram chatbot. Drop files into Drive, and they're automatically ingested, embedded, and made searchable through a Telegram bot — with automatic cleanup when files are deleted.

## 🧩 Workflows

### 1. `Ingestion from a certain Google Drive folder.json`
Watches a Google Drive folder and keeps a Postgres/pgvector store in sync with its contents.

**🟢 Insertion pipeline**
- Triggers on new file creation in the watched Drive folder (polls every minute).
- Downloads the file and extracts its content (optimized for PDFs).
- Chunks the text, generates embeddings via OpenAI, and stores vectors in pgvector along with `file_id` and `file_name` metadata.
- Sends a Telegram notification when ingestion succeeds.

**🔴 Deletion / sync pipeline**
- Runs on a 1-minute schedule cron.
- Polls Drive for files flagged `trashed: true`.
- Compares against a `trashed_files_seen` state table to detect newly trashed files.
- Deletes the corresponding vector chunks from `n8n_vectors` (filtered by `metadata->>'file_id'`), updates the state table, and notifies Telegram.

### 2. `Chatting with company files.json`
A Telegram chatbot that answers questions using the knowledge base built by workflow #1.

**💬 Conversation pipeline**
- Telegram Trigger listens for incoming user messages.
- Extracts the message text and uses the Telegram `chat.id` as the session key.
- A LangChain AI Agent (GPT-4o) runs with a sliding-window memory for conversation context.
- The agent queries the Postgres PGVector store (registered as a retrieval tool) for relevant chunks.
- System prompt enforces **strict, fact-grounded answers** (no hallucination), **Arabic-first localization** (mirrors the user's language), and **source/document citation** at the end of each answer.
- Sends the reply back to the user via Telegram.

## 🏗️ Architecture

```
Google Drive Folder
   │
   ▼
[Ingestion Workflow] ──► OpenAI Embeddings ──► Postgres (pgvector)
   │                                                  ▲
   ▼ (on delete)                                      │
[Cleanup sync] ──► removes vectors                    │
                                                       │
Telegram User ──► [Chat Workflow] ──► AI Agent (GPT-4o) ─┘
                         │
                         ▼
                  Reply via Telegram
```

## Screenshots

| Chat interface (NL → SQL) | Scheduler & notifications |
|---|---|
| ![ Chatting workflow canvas](./assets/screenshot-chat.png) | ![Ingestion workflow canvas](./assets/screenshot-ingestion.png) |


## ⚙️ Prerequisites

- An [n8n](https://n8n.io) instance (self-hosted or cloud) with the LangChain nodes enabled.
- A **Postgres database with the `pgvector` extension** enabled.
- A **Telegram Bot** (via [@BotFather](https://t.me/BotFather)) and its API token.
- An **OpenAI API key** (used for chat completions and embeddings).
- A **Google Drive** account/folder to use as the knowledge base, with OAuth2 credentials configured in n8n.

### Required Postgres tables

In addition to the `n8n_vectors` table created automatically by the PGVector node, create a state-tracking table for deletion sync:

```sql
CREATE TABLE IF NOT EXISTS trashed_files_seen (
    file_id TEXT PRIMARY KEY
);
```

## 🔧 Setup

1. **Import both workflows** into your n8n instance (`Workflows → Import from File`).
2. **Configure credentials** for each node:
   - Google Drive OAuth2 (Drive Trigger, Download file, Drive Search)
   - OpenAI API (Chat Model, Embeddings)
   - Postgres (PGVector Store, raw SQL nodes)
   - Telegram API (Trigger + Send Message nodes)
3. **Set your Google Drive folder** — replace `YOUR_GOOGLE_DRIVE_FOLDER_ID` in both the trigger and the polling search node with your actual "Company Knowledge Base" folder ID.
4. **Set your Telegram chat ID** — replace `YOUR_TELEGRAM_CHAT_ID` in the notification nodes with the chat/channel you want alerts sent to.
5. Run the SQL above to create the `trashed_files_seen` table.
6. **Activate both workflows.**

## 📝 Notes

- The ingestion workflow currently extracts text optimized for **PDFs**; other file types may need an additional `Extract from File` configuration.
- The chatbot's system prompt defaults to **Arabic** but automatically matches the user's language if they write in English.
- Memory is session-scoped per Telegram `chat.id`, using a sliding window buffer (no long-term persistence beyond that window).
- Deletion detection relies on polling (every minute) rather than a Drive webhook, since Drive doesn't natively push trash events.

## 📁 Files

| File | Purpose |
|---|---|
| `Ingestion from a certain Google Drive folder.json` | Drive → embeddings → pgvector sync (insert + delete) |
| `Chatting with company files.json` | Telegram RAG chatbot over the knowledge base |



## Acknowledgments

Built together with [Abdelrahman TC](https://github.com/Abdelrahman-TC) — thanks for the collaboration on this one.

## License

MIT — use, modify, and share freely.
