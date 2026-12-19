# Use Case — Feature 4: Private Chat with a Trusted Supporter

> **Author:** Mervyn · **Project:** SafeStep · **Version:** 1.1 (updated after Week 9 feedback)
> **AI assistance:** First draft structured with Claude (LLM). Reviewed and revised by the author. Every AI prompt used for this feature is listed in Section 13.
> **Changes in 1.1:** help requests now work as a chat (like WhatsApp or Discord); Alex can add photos and files; every button in the Figma prototype now leads somewhere.

---

## 1. Summary

When Alex is unsure about something online, he can **chat privately with Mei**, his trusted supporter. He types a short question and can add the suspicious message, **a photo or screenshot, or a file** (for example a letter as a PDF). Before anything is sent, Alex sees **exactly what Mei will see** and can untick any part. Nothing leaves his phone until he confirms. Mei replies in the same chat, using a quick reply or her own words. Alex can reply back, and **only Alex can close** the chat. Messages he has not sent stay as private drafts that he can reopen, edit or delete.

**Problem statement links (Section 2.2):**
| Requirement | How this feature addresses it |
|---|---|
| Let a PWID ask for help easily and, with consent, alert trusted supporters | "Ask for help" opens a familiar chat in one tap; Alex confirms before anything is shared |
| Protect privacy, limit who sees what | Alex picks which parts to share; Mei only sees what was sent, never drafts |
| Co-monitoring without infringing personal space | Mei sees only what Alex sends to the chat — no passive monitoring |
| Support changing support arrangements | Chat partners come from the Feature 3 consent list; a removed supporter can't be sent to |

---

## 2. Actors

| Actor | Type | Description |
|---|---|---|
| **Alex (PWID)** | Primary | Starts a chat, adds photos or files, sends, replies, and closes the chat. Manages his drafts. |
| **Mei (Trusted Supporter)** | Secondary | Reads what Alex sends her and replies. Cannot see drafts, edit Alex's messages, or close the chat. |
| **Consent Manager (Feature 3)** | Supporting system | Supplies the list of active supporters and what each is allowed to receive. |
| **Notification service (system)** | System | Shows an in-app notice to Mei when Alex sends something and to Alex when Mei replies. |
| **File storage (system)** | System | Stores photos and files Alex attaches. Only the chat's two members can open them. |

---

## 3. Preconditions
1. Alex is logged in.
2. For **sending**: Alex has at least one active trusted supporter with permission "can receive help requests" (Feature 3).
3. For **replying**: Mei is logged in with a supporter account and the chat was shared with her.

## 4. Postconditions
- **Draft saved:** `HelpRequest` with status `draft`, visible only to Alex, with any attachments.
- **Sent:** status `sent`; Mei can see only the parts Alex chose to share; send time recorded.
- **Replied:** a `ChatMessage` is added to the chat; status `answered`.
- **Closed:** status `closed`; no new messages allowed; both can still read the chat.
- **Failure:** no status change; Alex or Mei sees a clear message; draft text and attachments are kept.

---

## 5. Main Flow — Chat with Mei (Create → Send → Reply → Close)

| # | Actor | Action | System |
|---|---|---|---|
| 1 | Alex | Taps **Ask for help**. | Opens the chat with Mei: earlier messages above, a message box with **+** (add) and **Send** below. Note: *"Only you and Mei can see this chat."* |
| 2 | Alex | Taps **+**. | Shows **Add to your message**: **Photo or screenshot**, **File**, **Paste a message**, **Cancel**. |
| 3 | Alex | Pastes Daniel's message, then adds a **screenshot** of it. | Shows each item as a card above the message box. Checks: photo is an image, file ≤ 10 MB, pasted text ≤ 1,000 characters. |
| 4 | Alex | Types *"Is this really Daniel?"* and taps **Send**. | Validates question (5–500 characters). Shows **What Mei will see** with a tick box for **My question** and **Pasted message and photo**, and a live preview. |
| 5 | Alex | Keeps both ticked, taps **Send to Mei**. | Asks *"Send this to Mei now?"* — **Yes, send** / **Go back**. |
| 6 | Alex | Taps **Yes, send**. | Saves as `sent`, stores only ticked parts in Mei's copy, notifies Mei. Chat shows Alex's messages as bubbles marked *Sent ✓* and *"Sent. Mei will reply here."* with **See my chats** and **Go home**. |
| 7 | Mei | Opens the chat from **Chats**. | Shows Alex's shared parts as bubbles, a lock note *"You see only what Alex chose to share"*, three **quick replies** and a reply box. |
| 8 | Mei | Taps **Don't send money yet**. | Fills the reply box with *"Don't send money yet. Call Daniel on the number you already have."* and turns **Send** on. |
| 9 | Mei | Taps **Send**. | Saves `ChatMessage`, status → `answered`, notifies Alex. Mei's chat list shows *Answered*. |
| 10 | Alex | Reads Mei's reply in the chat, taps **This helped – close chat**. | Asks *"Close this chat?"* with **Keep it open** as the main (safe) button and **Yes, close chat** below. On yes: status `closed`, chat moves to the Closed tab. |

## 6. Alternate Flows

**A1 — Add a file instead of a photo**
At step 2 Alex taps **File** → picks *Letter_from_bank.pdf* → **Add file** → the file shows as a card above the message box. Mei sees a file bubble she can open.

**A2 — Save as draft (Create)**
Alex taps **Save for later** under the message box (or on **What Mei will see**) → saved with status `draft` → only Alex can see it.

**A3 — View my chats (Retrieve)**
Alex opens **My stuff → My chats** → tabs **Drafts / Waiting / Answered / Closed** → taps one to open the chat.

**A4 — Edit an unsent draft (Update)**
From a draft Alex taps **Edit** → back in the chat with the text and attachments → changes them → **Send** or **Save for later**. Sent messages **cannot** be edited (Mei's copy must match what she was shown); Alex can send a new message instead.

**A5 — Delete an unsent draft (Delete)**
Alex taps **Delete draft** → *"Delete this draft?"* — **Keep draft** is the main (safe) button, **Delete draft** is the outline button below → removed with its attachments. Sent chats can be **closed**, not deleted, so the chat history stays intact.

**A6 — Reply to Mei**
After step 9 Alex types in the message box (or adds a photo or file with **+**) and taps **Send** → his reply appears as a bubble → status → `waiting` → Mei is notified.

**A7 — Choose what Mei sees**
At step 4 Alex unticks **Pasted message and photo** → preview shows *"Pasted message and photo not shared"* → Mei will only see the question. Or he unticks **My question** → Mei sees only the pasted message and photo.

**A8 — Mei uses a different quick reply or her own words**
At step 8 Mei taps **Call them on a number you know** or **Let's talk on the phone** instead, or types her own reply.

**A9 — Change who to chat with**
Alex taps **Change** in the chat header → **Choose who** → picks a supporter → back to the chat.

## 7. Exception Flows

| ID | Trigger | System response |
|---|---|---|
| E1 | Question empty or under 5 characters | Message above the box: *"Tell Mei a little about what you need. A few words is fine."* **Send** is greyed out. |
| E2 | No active supporter with help-request permission | *"You don't have a supporter yet."* **Add a supporter** opens Feature 3. Draft can still be saved. |
| E3 | Supporter removed (Feature 3) while a draft is addressed to them | Draft stays private. The **Send** button is removed and replaced by **Choose someone else**, which opens Choose who. Message: *"Mei is no longer your supporter. Choose someone else to send to."* **Edit** and **Delete draft** still work. |
| E4 | Mei tries to open a draft or a chat not shared with her | 404 page; no data shown. |
| E5 | Mei opens a closed chat | Lock note *"Alex closed this chat. You can't reply now."* Reply box and quick replies are hidden. |
| E6 | Alex unticks every part on **What Mei will see** | *"Choose at least one thing to share."* **Send to Mei** is greyed out. |
| E7 | Attachment is not an allowed type or is over 10 MB | *"This file can't be added. Try a photo, PDF or a smaller file."* Nothing is attached. |
| E8 | Session expired, upload failed or database error | Friendly message; draft text and attachments kept; nothing partly sent. |

## 8. Business Rules
- BR1. **Nothing leaves Alex's drafts without his explicit confirmation** (step 5).
- BR2. Mei sees only the parts Alex ticked; the shared copy is stored separately from the draft.
- BR3. Attachments are private to the chat: only Alex and the supporter it was sent to can open them.
- BR4. Only Alex can close a chat. Closed chats are read-only for both.
- BR5. Only drafts can be deleted; sent chats are closed to keep an honest record.
- BR6. The supporter must currently have consent "can receive help requests" — checked again at send time.
- BR7. Status values: `draft` → `sent` → `answered` ⇄ `waiting` → `closed`.

## 9. CRUD Summary
| Operation | What | Route idea (finalised in Week 15) |
|---|---|---|
| Create | New chat message (draft), with attachments | `POST /chats`, `POST /chats/<id>/attachments` |
| Retrieve | List / open chats | `GET /chats`, `GET /chats/<id>` |
| Update | Edit draft · send · reply · close | `POST /chats/<id>/edit`, `/send`, `/messages`, `/close` |
| Delete | Delete unsent draft or a draft attachment | `POST /chats/<id>/delete`, `POST /chats/<id>/attachments/<aid>/delete` |
| Supporter view | Chat list + reply | `GET /supporter/chats`, `POST /supporter/chats/<id>/messages` |

## 10. Classes (OOP preview)
- `User` (base) → `PWIDUser`, `SupporterUser` (inheritance; different permissions — polymorphism in `can_view(chat)`).
- `HelpRequest` (the chat) — id, owner_id, supporter_id, topic, question, pasted_text, shared_fields, status, timestamps; `send()`, `close()`, `validate()`.
- `ChatMessage` — id, request_id, sender_id, body, created_at.
- `Attachment` — id, request_id or message_id, kind (`photo` / `file`), file_name, size, stored_path; `validate()` checks type and size.

## 11. User Journeys

### Alex (PWID)
| Stage | Doing | Thinking / feeling | Design response |
|---|---|---|---|
| 1. Unsure | Gets "Daniel" message asking for $50. | "Is this real? I don't want to bother Mei." 😟 | "Ask for help" always visible; Mei's welcome message makes asking feel normal. |
| 2. Ask | Opens chat, adds a screenshot, types a short question. | "This is like texting." 🙂 | Familiar chat layout; **+** for photos and files. |
| 3. Control | Sees "What Mei will see". | "Good, she won't see my other chats." 🙂 | Tick boxes and live preview; nothing hidden. |
| 4. Send | Confirms. | "OK, I asked." 😌 | Bubbles marked *Sent ✓*; says what happens next. |
| 5. Answer | Reads Mei's reply bubble. | "She says don't send money." 🙂 | Reply in plain words; notification. |
| 6. Close | Taps "This helped – close chat". | "I'm in charge of this." 😊 | Only Alex can close. |

### Mei (Trusted Supporter)
| Stage | Doing | Thinking / feeling | Design response |
|---|---|---|---|
| 1. Notified | Sees a new message in Chats. | "Alex needs me — what's happening?" | Topic and status shown in the chat list. |
| 2. Read | Opens the chat, sees the screenshot. | "I only see what he chose — that's fair." | Lock note; shared parts only. |
| 3. Reply | Taps a quick reply and sends. | "Need to be quick and clear." | Three simple quick replies. |
| 4. Wait | Chat stays open until Alex closes it. | "He decides when it's done." | Status visible to Mei. |

---

## 12. Figma Wireframes

- **Team prototype (clickable):** https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D (see the "SafeStep · Member 4 · Private help requests (Mervyn)" section)
- **All screens in one PDF:** [Feature4_Mervyn.pdf](Feature4_Mervyn.pdf)

To view the prototype, open the team file, press **Present** and choose **Feature 4 · Alex asks Mei for help** or **Feature 4 · Mei answers**.

### Alex chats with Mei
<table>
<tr><td valign="top" width="25%"><img src="images/feature4/01_chat_with_mei.png" width="200" alt="Chat with Mei"><br><b>Chat with Mei</b><br>Alex types a question; the pasted message sits above the box.</td><td valign="top" width="25%"><img src="images/feature4/02_add_sheet.png" width="200" alt="Add to your message"><br><b>Add to your message</b><br>Tapping + offers a photo, a file or a pasted message.</td><td valign="top" width="25%"><img src="images/feature4/03_choose_photo.png" width="200" alt="Choose a photo"><br><b>Choose a photo</b><br>Alex picks a screenshot of Daniel's message.</td><td valign="top" width="25%"><img src="images/feature4/04_photo_added.png" width="200" alt="Photo added"><br><b>Photo added</b><br>The photo waits above the box until Alex sends.</td></tr>
<tr><td valign="top" width="25%"><img src="images/feature4/05_choose_file.png" width="200" alt="Choose a file"><br><b>Choose a file</b><br>Alex can add a letter or PDF instead (A1).</td><td valign="top" width="25%"><img src="images/feature4/06_file_added.png" width="200" alt="File added"><br><b>File added</b><br>The file shows as a card above the box.</td><td valign="top" width="25%"><img src="images/feature4/07_choose_who.png" width="200" alt="Choose who"><br><b>Choose who</b><br>Opened with Change. A past supporter can't be chosen (A9).</td><td valign="top" width="25%"><img src="images/feature4/08_what_mei_will_see.png" width="200" alt="What Mei will see"><br><b>What Mei will see</b><br>Tick boxes with a live preview.</td></tr>
<tr><td valign="top" width="25%"><img src="images/feature4/09_hide_pasted_and_photo.png" width="200" alt="Pasted message and photo hidden"><br><b>Pasted message and photo hidden</b><br>Mei will see only the question (A7).</td><td valign="top" width="25%"><img src="images/feature4/10_hide_question.png" width="200" alt="Question hidden"><br><b>Question hidden</b><br>Mei will see only the pasted message and photo (A7).</td><td valign="top" width="25%"><img src="images/feature4/11_send_confirm.png" width="200" alt="Send to Mei?"><br><b>Send to Mei?</b><br>Nothing is shared until Alex says yes.</td><td valign="top" width="25%"><img src="images/feature4/12_sent.png" width="200" alt="Sent"><br><b>Sent</b><br>Alex's messages show as bubbles marked Sent.</td></tr>
</table>

### Alex manages his chats
<table>
<tr><td valign="top" width="25%"><img src="images/feature4/13_my_chats_drafts.png" width="200" alt="My chats: Drafts"><br><b>My chats: Drafts</b><br>Unsent messages that only Alex can see.</td><td valign="top" width="25%"><img src="images/feature4/14_my_chats_waiting.png" width="200" alt="My chats: Waiting"><br><b>My chats: Waiting</b><br>Sent, with no reply yet.</td><td valign="top" width="25%"><img src="images/feature4/15_my_chats_answered.png" width="200" alt="My chats: Answered"><br><b>My chats: Answered</b><br>Mei has replied.</td><td valign="top" width="25%"><img src="images/feature4/16_my_chats_closed.png" width="200" alt="My chats: Closed"><br><b>My chats: Closed</b><br>Chats Alex has closed.</td></tr>
<tr><td valign="top" width="25%"><img src="images/feature4/17_mei_replied.png" width="200" alt="Mei replied"><br><b>Mei replied</b><br>Alex can reply or close the chat.</td><td valign="top" width="25%"><img src="images/feature4/18_alex_replied.png" width="200" alt="Alex replied"><br><b>Alex replied</b><br>Alex's reply shows as a new bubble (A6).</td><td valign="top" width="25%"><img src="images/feature4/19_close_confirm.png" width="200" alt="Close this chat?"><br><b>Close this chat?</b><br>"Keep it open" is the main button.</td><td valign="top" width="25%"><img src="images/feature4/20_closed_chat.png" width="200" alt="Closed chat"><br><b>Closed chat</b><br>Mei can't reply now.</td></tr>
<tr><td valign="top" width="25%"><img src="images/feature4/21_draft_detail.png" width="200" alt="Your draft"><br><b>Your draft</b><br>Edit, send or delete it.</td><td valign="top" width="25%"><img src="images/feature4/22_delete_confirm.png" width="200" alt="Delete this draft?"><br><b>Delete this draft?</b><br>"Keep draft" is the main button.</td><td valign="top" width="25%"><img src="images/feature4/23_my_stuff.png" width="200" alt="My stuff"><br><b>My stuff</b><br>Links to Alex's drafts and chats.</td></tr>
</table>

### Mei's view
<table>
<tr><td valign="top" width="25%"><img src="images/feature4/24_mei_chats.png" width="200" alt="Mei's chats"><br><b>Mei's chats</b><br>Only what Alex chose to share with Mei.</td><td valign="top" width="25%"><img src="images/feature4/25_mei_chat.png" width="200" alt="Mei reads the chat"><br><b>Mei reads the chat</b><br>Shared parts only, with three quick replies.</td><td valign="top" width="25%"><img src="images/feature4/26_mei_quick_reply.png" width="200" alt="Mei picks a quick reply"><br><b>Mei picks a quick reply</b><br>The reply box fills in and Send turns on.</td><td valign="top" width="25%"><img src="images/feature4/27_mei_reply_sent.png" width="200" alt="Reply sent"><br><b>Reply sent</b><br>Mei's reply shows as her bubble.</td></tr>
<tr><td valign="top" width="25%"><img src="images/feature4/28_mei_chats_answered.png" width="200" alt="Mei's chats: Answered"><br><b>Mei's chats: Answered</b><br>The chat is now marked Answered.</td><td valign="top" width="25%"><img src="images/feature4/29_mei_answered_chat.png" width="200" alt="An earlier answered chat"><br><b>An earlier answered chat</b><br>Mei can reread past chats.</td><td valign="top" width="25%"><img src="images/feature4/30_mei_closed_chat.png" width="200" alt="A closed chat"><br><b>A closed chat</b><br>The reply box is hidden (E5).</td><td valign="top" width="25%"><img src="images/feature4/31_mei_profile.png" width="200" alt="Mei's profile"><br><b>Mei's profile</b><br>Reminds Mei that Alex chooses what she sees.</td></tr>
</table>

### Error screens
<table>
<tr><td valign="top" width="25%"><img src="images/feature4/32_error_no_question.png" width="200" alt="Error: no question typed"><br><b>Error: no question typed</b><br>Asks Alex for a few words; Send is greyed out (E1).</td><td valign="top" width="25%"><img src="images/feature4/33_error_no_supporter.png" width="200" alt="Error: no supporter yet"><br><b>Error: no supporter yet</b><br>Alex can add one or save for later (E2).</td><td valign="top" width="25%"><img src="images/feature4/34_error_supporter_removed.png" width="200" alt="Error: supporter was removed"><br><b>Error: supporter was removed</b><br>Send is replaced by "Choose someone else" (E3).</td><td valign="top" width="25%"><img src="images/feature4/35_error_nothing_chosen.png" width="200" alt="Error: nothing chosen to share"><br><b>Error: nothing chosen to share</b><br>Send to Mei is greyed out (E6).</td></tr>
</table>

---

## 13. AI Prompts Used

These are all the AI prompts used to make Feature 4, copied word for word. Prompt 0 and Prompt B made the first screens in Figma AI. The fix prompts then corrected them. Colours such as amber, green and purple in the early prompts were replaced later, when the feature became black and white.

### 13.1 Figma AI prompts (first draft and fixes)

**Prompt 0: Shared design rules**

```
Design a mobile web app (390 × 844 frames) called "SafeStep" for adults with
intellectual disabilities (PWIDs) to stay safe from online scams, plus a
separate view for their trusted supporter.

Accessibility rules for EVERY screen:
- One main task per screen. Max 3 buttons on a screen.
- Body text 18px minimum, buttons 48px tall minimum, full-width primary button.
- Plain, short sentences (Grade 3–4 reading level). No jargon, no blaming words.
- Use icons + text labels together, never icon-only.
- Risk colours: green = OK, amber = "Pause and read". Do NOT use red alarms.
- Always show a "Back" link top-left and a "Home" icon in a bottom nav.
- Bottom nav: Home, Check, Ask for help, My stuff.
Main user: Alex (PWID). Supporter: Mei.
```

**Prompt B: First version of Feature 4**

```
Using the rules above, create these screens for the "Ask for help" feature.

Use case: Alex creates a private help request, chooses exactly what his
trusted supporter Mei will see, previews it and confirms before anything is
sent. Mei replies in the app. Alex can follow up or close the request. Only
Alex can close. Unsent drafts can be reopened, edited or deleted. Mei never
sees drafts.

Alex screens:
B1 Ask for help — topic chips (Message, Link, Money, App, Other), text box
   "What do you need help with?" with example "Is this really Daniel?",
   optional box "Paste the message you're unsure about". Buttons "Next"
   (primary), "Save for later".
B2 Choose who — list of supporters with avatar; Mei selectable; greyed
   row for a removed supporter with text "No longer your supporter".
B3 What Mei will see — preview card with a checkbox beside each part:
   Topic ✔, My question ✔, Pasted message ✔. Live preview updates.
   Buttons "Send to Mei" (primary), "Save for later", "Back".
B4 Send confirm — "Send this to Mei now?" buttons "Yes, send" (primary),
   "Go back".
B5 Sent — check icon, "Sent. Mei will reply here." button "See my requests".
B6 My help requests — tabs Drafts / Waiting / Answered / Closed; cards
   showing topic, first line, status pill, date.
B7 Conversation — Alex's shared request at top, Mei's reply bubble
   "Don't send money. Call Daniel on the number you already have.",
   reply box, buttons "Reply to Mei", "This helped – close request".
B8 Draft detail — buttons "Edit", "Send", "Delete draft".
B9 Close confirm and Delete confirm dialogs.

Mei (supporter) screens — use a different header colour and label
"Supporter view":
B10 Supporter inbox — list of requests sent to her, status pills.
B11 Supporter request view — banner "You can see only what Alex chose to
   share", the shared fields, quick-reply chips ("Don't send money yet",
   "Call them on a number you know", "Let's talk on the phone"),
   reply box, "Send reply". If closed: "Alex closed this request", no
   reply box.
```

**Fix 1 prompt: Match the team scenario**

```
On all "Private help" and "Supporter view" frames, replace the pasted
message "Daniel: Send me $200." with:
"It's Daniel. I changed my number. Can you send me $50?"
On the "Ask for help" frame, make "Money" the selected topic chip instead of
"Message". Everywhere the topic is shown ("Topic: Message", "Message ·",
card titles in My help requests and Mei's inbox), change it to "Money".
Keep everything else the same.
```

**Fix 2 prompt: Give Mei her own navigation**

```
On the 3 "Supporter view · Mei" frames (Your inbox, Alex's request, Alex's
request closed), replace the bottom navigation with only two tabs:
"Inbox" (inbox icon, active) and "Profile" (person icon).
Remove the Home, Check, Ask for help and My stuff tabs from these frames.
Keep the purple supporter header and all other content.
```

**Fix 4 prompt: Show an error when the question is empty (E1)**

```
Duplicate the "Ask for help" frame and name it "B1 · Error – no question".
Leave the "What do you need help with?" box empty with an amber border.
Under it add an amber warning icon and the text:
"Tell Mei a little about what you need (at least a few words)."
Do not use red. Keep everything else the same.
```

**Fix 5 prompt: Show what happens with no supporter (E2)**

```
Duplicate the "Choose who" frame and name it "B2 · No supporter yet".
Remove the supporter cards. Show a friendly empty card with a person-plus
icon: "You don't have a supporter yet. A supporter is someone you trust."
Primary button: "Add a supporter". Secondary outline button: "Save for later".
Small text under the card: "Your request is saved. Only you can see it."
```

**Fix 6 prompt: Block drafts to a removed supporter (E3)**

```
Duplicate the "Your draft" frame and name it "B8 · Supporter removed".
Under the "Not sent. Only you can see it." banner, add an amber info card:
"Mei is no longer your supporter. Choose someone else to send to."
Replace the buttons with exactly three:
1. "Choose someone else" (filled primary)
2. "Edit" (outline)
3. "Delete draft" (outline)
Remove the "Send" button. Do not use red.
```

**Fix 7 prompt: Stop Alex sending nothing (E6)**

```
Duplicate the "What Mei will see" frame and name it "B3 · Nothing chosen".
Untick all three checkboxes (Topic, My question, Pasted message).
Replace the preview card text with: "Mei won't see anything yet."
Add an amber warning under the preview: "Choose at least one thing to share."
Make "Send to Mei" disabled (grey, 40% opacity). Keep "Save for later" and
"Back".
```

**Fix 10 prompt: Create a “My stuff” screen**

```
Create a new frame "My stuff" in the same style as the "My help requests"
frame. Title "My stuff", subtitle "Your private things."
Two large tappable cards:
1. "My drafts": lock icon, "Replies you saved. Only you can see these."
2. "My help requests": chat icon, "Questions you asked Mei."
Bottom nav the same as other Alex frames, with "My stuff" active.
```

### 13.2 Fixes made by hand (no prompt)

| Fix | What was done |
|---|---|
| Fix 3 | On the Close and Delete screens, removed the “Pause and read” banner. Made “Keep it open” and “Keep draft” the filled buttons, and the final actions the outline ones. |
| Fix 8 | Set the body text to at least 18px in a darker grey (#3A4A44). |
| Fix 9 | On the Sent screen, duplicated the button, changed it to the outline style and renamed it “Go home”. |

### 13.3 Changes made with Claude

After the Figma AI fixes, Claude (an AI assistant) checked the prototype, suggested changes and made them in Figma once they were approved. These are the messages sent to Claude, word for word.

| # | Message to Claude | What changed |
|---|---|---|
| 1 | “Yes, go ahead and make the ui black and white as well” | Feature 4 was changed to black and white, and its links were repaired, in the first team file. |
| 2 | “Yes, make the fixes and also ensure that no other pages would be affected other than mine” | In the final “Check” file: matching tick boxes, black main buttons, clearer wording, and a new “Reply sent” screen for Alex. |
| 3 | “Yes, fix it” | Mei can tap a quick reply, send it and see the request marked Answered. Alex sees the same words. |
| 4 | “So now can you change my section because I got feedback, can you fix all of the dead buttons that is inside of the wireframe, and also can you allow for the user to be able to add media such as files, images, etc and can you also change it so that it is more of a chat like whatsapp or discord rather than it being an email” | Week 9 feedback. Alex's and Mei's screens became a chat with message bubbles. Alex can add a photo or file with the + button (new add sheet, photo picker and file picker). Mei got working quick replies, a Profile screen and chat views. Every button in the section was linked. |
| 5 | “Yes, update both” | This use case was rewritten for the chat design (version 1.1), with new screenshots and a new screens PDF. |
| 6 | “can you include all of the ai prompts inside of the use case” | This section (13) was added. |
