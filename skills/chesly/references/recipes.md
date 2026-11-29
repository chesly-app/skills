# Recipes

Each recipe runs the CLI with `--json` and reads its JSON. Before any send or edit, show the user the text and wait for their OK, unless they have told you otherwise. A send or an edit takes its text from a quoted heredoc, exactly as approved, never from the command line.

## What did I miss

1. Run `chesly catchup --json`. It lists the unread chats that aren't muted or archived, newest first, each with its newest messages, newest first.
2. Sum it up by person or chat: who wrote, what they want, and anything with a date, a question or money in it. Name the network when it helps.
3. When `truncated` is true, or a chat needs more context, read that chat: `chesly read <chat_id> --limit 20 --json`.
4. Email is left out. To add it, run `chesly catchup --network email --json` too.

## Reply to the newest unread

1. Run `chesly catchup --chats 1 --json`. That chat is the newest unread one, and its first message is its newest.
2. If its `is_message_request` is true, stop: a message request can't be answered.
3. Draft the reply, show the user the text, and wait for their OK.
4. Send it, with the chat's `id` and the message's `id`. Leave out `--reply-to` to answer without quoting.

   ```bash
   chesly send <chat_id> - --reply-to <msg_id> --wait --json <<'EOF'
   Happy birthday! Dinner on Friday is on me.
   EOF
   ```

5. Read `delivery.status`: `sent` means done (`delivered` appears only where the network reports it). A failure the network confirmed exits 1 with `delivery_failed`: tell the user `delivery.error.message`. One it didn't confirm exits 5 with `delivery_unconfirmed`: it may have been delivered, so don't resend; read the chat.

## Find who I owe a reply

1. Run `chesly catchup --json`: the unread chats, where someone else wrote last.
2. Then the chats the user read but didn't answer. Run `chesly chats --limit 30 --json`, and for each chat whose `type` is `dm` (skip `is_muted` and `is_message_request` ones), run `chesly read <chat_id> --limit 1 --json`. When that newest message's `sender.is_me` is false, the user may owe a reply.
3. List them, the longest wait first, each with what was asked.

Each `read` is one API call, so 30 chats cost 30 calls. Include groups only when the user asks.

## Catch up on email

1. Run `chesly catchup --network email --json`: the unread email threads, each with its newest messages. A thread's `name` is its subject, and each message carries `email.from`, `email.to`, `email.cc` and `email.attachments`, the files it came with. If it answers `account_reconnect_required`, ask the user to reconnect that email account in the Chesly app.
2. To answer a thread, show the user the text and wait for their OK, then send it. The reply goes to everyone on the newest message from someone else, with "Re:" and the subject. It can carry one file of up to 25 MB, with `--file <path>`.

   ```bash
   chesly send <chat_id> - --wait --json <<'EOF'
   Thanks, the invoice is paid.
   EOF
   ```

## Save or forward a file someone sent

1. Find it: run `chesly read "<chat>" --json`. A message with a file has `type` `image`, `video`, `audio` or `file`, and its `media.id` is the file's media ID; an email lists its files in `email.attachments`, each with an `id`.
2. To save it, run `chesly download <media_id> --json` (chesly 0.4.0 or later). It saves the file in the current directory under its own name and prints `path`, `size` and `mime_type`. It never replaces a file: an exit 2 with `file_exists` means one is there already, so pick another name with `-o <path>`, or ask the user before you add `--force`.
3. To forward it, show the user the file and the chat it goes to, and wait for their OK. Then send its media ID, with no download or upload:

   ```bash
   chesly send <chat_id> --media-id <media_id> --wait --json
   ```

   A caption comes in a quoted heredoc, as any text does: `chesly send <chat_id> - --media-id <media_id> --wait --json <<'EOF'`.

## Forward a voice note's transcript

The CLI has no transcribe command, so this step uses the Chesly API (the `chesly-api` skill has more):

1. Find the voice note: run `chesly read "<chat>" --json`, and look for a message whose `type` is `audio`. Keep its `id`.
2. Transcribe it. If the Chesly MCP server is connected, call its `transcribe_voice_note` tool with that `message_id`. Otherwise call the API with the CLI's key:

   ```bash
   curl -X POST "https://api.chesly.app/v1/messages/<msg_id>/transcript" \
     -H "Authorization: Bearer $(chesly key --reveal)" \
     -H "Idempotency-Key: $(uuidgen)"
   ```

   The answer's `text` is the transcript, with `language` and `duration_seconds`. It uses the plan's transcription minutes; the same voice note again uses none (`cached` is true). On Personal or Pro, a `402` `transcription_limit_reached` means they're used up until the next period: tell the user, and that Pro has 3,000 minutes. Read and Starter have no transcription, so even the first voice note gets it: tell the user transcription needs Personal or Pro. Don't retry.
3. Show the user the transcript and the chat it goes to, and wait for their OK.
4. Send the transcript as the user approved it, in a quoted heredoc. Never pass it through a variable or `$(…)`: the shell would rewrite it.

   ```bash
   chesly send <chat_id> - --wait --json <<'EOF'
   Voice note from Sam: the train is 20 minutes late, start without me.
   EOF
   ```

## Watch a chat and answer

1. Start the stream in the background, so it keeps running while you work: `chesly watch --chat "<chat>" --types message.received --json`.
2. Each line is one event. In a `message.received`, the text is `data.message.text`, the sender `data.message.sender.name`, and the chat `data.chat`.
3. Draft an answer, show it to the user and wait for their OK (unless they told you to answer on your own), then send it with `data.chat.id` and `data.message.id`:

   ```bash
   chesly send <chat_id> - --reply-to <msg_id> --wait --json <<'EOF'
   Got it, I'll call you back in ten minutes.
   EOF
   ```

4. Skip an event `id` you have already handled. If the stream stops, start it again with `--after <evt_id>`, the last `id` you handled, so nothing is missed.
5. Stop the stream when the user is done.

The user's own sends come back as `message.sent` events; `--types message.received` leaves them out.

## Fix a typo in the message just sent

Editing needs chesly 0.3.0 or later (`chesly --version`).

1. A send answers with the message it sent. Keep its `id`:

   ```bash
   chesly send <chat_id> - --wait --json <<'EOF'
   See you at 8 at the station!
   EOF
   ```

2. Show the user the corrected text and wait for their OK.
3. Edit the message with that `id`, the new text in a quoted heredoc, as for a send:

   ```bash
   chesly edit <msg_id> - --json <<'EOF'
   See you at 7 at the station!
   EOF
   ```

4. The answer is the message, with its new `text` and `edited: true`. An exit 1 with `message_not_editable` means the network takes no edit to it: too late (15 minutes on WhatsApp), or a network without edits. Its `detail` says which. Tell the user, and offer to send the correction as a new message.
