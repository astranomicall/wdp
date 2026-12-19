Main Use Case:
The main actor is Alex. The Reply Checker is the system that looks for risky details.
Mei, his supporter, never sees his drafts. That's a privacy rule.

Alex taps "Check my reply", types his message and taps Check. The system checks it against our risk rules. If it finds something, he gets paused and shown what part of the message was risky. He edits, checks again, and when it's returns "Looks OK" he can copy the reply or save it as a draft.
Checking a reply doesn't store it. It's only saved if Alex chooses to save it.

# Use Case — Feature 2: Outgoing Reply Checks

> **Author:** Aspard · **Version:** 1.0 (draft for Week 9)
> **AI assistance:** First draft structured with Claude (LLM). Reviewed and revised by the author — see `AI_Record_Aspard.md` for what was changed.

---

## 1. Summary

Before Alex sends a reply to someone online, he can paste or type it into the **Reply Checker**. The checker spots personal or risky details (being home alone, address, times, money, passwords, OTPs, NRIC, bank details) and explains **in simple, non-judgemental words** what the reply reveals and why it might be risky. Alex chooses what to do: edit and check again, copy the reply anyway, or save it as a **private draft** that only he can see.

**Problem statement links (Section 2.2):**
| Requirement | How this feature addresses it |
|---|---|
| Protective friction when sharing sensitive information | A "pause and check" step before a risky reply is sent |
| Explain risk in simple, non-judgemental ways | Plain-language explanation per detail; Alex always keeps the final choice |
| Protect privacy and independence | Drafts are private to Alex; supporters never see them; no automatic alerts |
| Support different independence levels | Explanation detail follows Alex's support preferences (Feature 3) |

---

## 2. Actors

| Actor | Type | Description |
|---|---|---|
| **Alex (PWID)** | Primary | Adult with intellectual disability who uses messaging apps. Wants to stay independent but sometimes overshares. |
| **Reply Checker (system)** | System | Rule-based checker inside the Flask app that matches risky patterns and builds explanations. |
| **Support Preferences (Feature 3)** | Supporting system | Provides Alex's reading level / explanation style. Read-only for this feature. |
| **Mei (Trusted Supporter)** | Off-stage | **Never** sees Alex's reply drafts. Listed here to make the privacy boundary explicit. |

---

## 3. Preconditions
1. Alex has an account and is logged in (session active).
2. Alex's profile has a support level set (Feature 3); if not, the default "Simple" explanation style is used.
3. The risk rule list (patterns + plain-language explanations) is loaded in the database.

## 4. Postconditions
- **Success (checked only):** Alex sees a result: either "Looks OK" or a list of flagged details with explanations. Nothing is stored unless Alex saves.
- **Success (saved):** A private `ReplyDraft` record exists, owned by Alex, with its text, latest check result and timestamp.
- **Failure:** No draft is created or changed; Alex sees a friendly error message and his typed text is kept on screen.

---

## 5. Main Flow — Check a reply (Create + Retrieve)

| # | Alex (PWID) | System |
|---|---|---|
| 1 | Taps **"Check my reply"** on the home screen. | Shows a large text box with the hint *"Type or paste what you want to send."* |
| 2 | Types: *"I'm home alone until 8. Can you come over?"* and taps **Check**. | Validates input (not empty, ≤ 1,000 characters). |
| 3 | | Runs the text against risk rules. Finds **"home alone"** (being alone) and **"until 8"** (time you are alone). |
| 4 | | Shows the result screen: amber **"Pause and read"** banner; each risky part is highlighted; one plain sentence per item, e.g. *"This tells the person you are alone and when. Someone you don't know well could use this to visit."* |
| 5 | Reads the explanation. | Shows three choices: **Edit my reply**, **Copy anyway**, **Save as private draft**. |
| 6 | Taps **Edit my reply**, deletes the first sentence, taps **Check** again. | Re-runs the check on *"Can you come over?"* |
| 7 | | Shows a green **"No risky details found"** result. The earlier warning is gone. |
| 8 | Taps **Copy reply**. | Copies text to clipboard and shows *"Copied. You can paste it in your chat app."* |

## 6. Alternate Flows

**A1 — Save as private draft (Create)**
At step 5 or 7 Alex taps **Save as private draft** → system asks for an optional short name (default: first 30 characters) → saves `ReplyDraft` (owner = Alex, text, risk result, created time) → shows *"Saved. Only you can see this."*

**A2 — View saved drafts (Retrieve)**
Alex opens **My drafts** → system lists only Alex's drafts (name, date, green/amber badge) newest first → Alex taps one to see its text and last check result.

**A3 — Edit a saved draft (Update)**
From a draft, Alex taps **Edit** → changes text → taps **Check and save** → system re-checks, updates text, risk result and "last updated" time.

**A4 — Delete a draft (Delete)**
Alex taps **Delete** → system shows *"Delete this draft? You can't undo this."* with **Yes, delete** / **Keep it** → on Yes, the draft is removed and Alex returns to **My drafts** with *"Draft deleted."*

**A5 — Copy anyway**
At step 5 Alex taps **Copy anyway** → system shows a one-step confirm *"This reply still shares: being home alone. Copy anyway?"* → on Yes, copies it. (Protective friction, but Alex keeps the final decision.)

**A6 — Learn more**
Alex taps **Why is this risky?** → system shows a short example and, if available, a link to a related lesson (Feature 5).

## 7. Exception Flows

| ID | Trigger | System response |
|---|---|---|
| E1 | Alex taps Check with an empty box | *"Please type your reply first."* Check button stays on screen. |
| E2 | Text over 1,000 characters | *"This is a long message. Please check it in smaller parts."* Text is kept. |
| E3 | Draft name over 50 characters | Shows the limit under the field; does not save. |
| E4 | Alex opens a draft ID that is not his (e.g. edits the URL) | Returns 404 page *"We couldn't find that draft."* Never reveals other users' drafts. |
| E5 | Session expired | Redirects to login, keeps the unsaved text in the form where possible. |
| E6 | Database error while saving | *"Sorry, we couldn't save right now. Your text is still here — try again."* No partial record. |

## 8. Business Rules
- BR1. Drafts are **visible only to their owner**. No supporter, admin or other feature can read them.
- BR2. Checking does **not** store the text unless Alex chooses Save.
- BR3. The checker never blocks Alex — it warns and adds a confirm step only.
- BR4. Explanations are ≤ 2 short sentences, no blaming words (avoid "wrong", "stupid", "careless").
- BR5. Detected categories (v1): being alone, home address / postal code, times & schedule, phone numbers, NRIC/FIN, bank / card numbers, passwords & OTP codes, money offers.

## 9. CRUD Summary
| Operation | What | Route idea (finalised in Week 15) |
|---|---|---|
| Create | Save reply draft | `POST /replies/drafts` |
| Retrieve | List / view my drafts | `GET /replies/drafts`, `GET /replies/drafts/<id>` |
| Update | Edit text + re-check | `POST /replies/drafts/<id>/edit` |
| Delete | Delete a draft | `POST /replies/drafts/<id>/delete` |
| (Non-stored) | Run a check | `POST /replies/check` |

## 10. Classes (OOP preview)
- `RiskRule` — pattern, category, explanation text, severity.
- `ReplyChecker` — holds a list of `RiskRule`; `check(text) -> CheckResult`.
- `CheckResult` — flagged items, overall level (`ok` / `pause`).
- `ReplyDraft` — id, owner_id, title, text, last_result, created_at, updated_at; `validate()`.

## 11. User Journey — Alex

| Stage | Doing | Thinking / feeling | Design response |
|---|---|---|---|
| 1. Trigger | Chatting with someone he met in an online game. | "They're nice. I want them to visit." 🙂 | Easy "Check my reply" button on home screen. |
| 2. Check | Pastes reply, taps Check. | "Is this OK to send?" 😐 | One big text box, one button. |
| 3. Warning | Sees amber "Pause and read". | "Did I do something bad?" 😟 | Calm colours, no red alarm, no blame words. |
| 4. Understand | Reads 1-sentence explanation. | "Oh — they'd know I'm alone." 🤔 | Highlight the exact words; simple reason. |
| 5. Fix | Removes first sentence, checks again. | "Let me try again." 🙂 | Edit keeps text; re-check in one tap. |
| 6. Relief | Sees green result, copies reply. | "Now it's safer. I did it myself." 😊 | Positive confirmation; Alex stays in control. |

**Pain points addressed:** not knowing what counts as "personal info"; fear of being judged; having to ask someone every time.

**AI prompts:**
Under Design Safestep app
Prompt 1: Design a mobile web app (390 × 844 frames) called "SafeStep" for adults with intellectual disabilities (PWIDs) to stay safe from online scams, plus a separate view for their trusted supporter. 
Accessibility rules for EVERY screen: - One main task per screen. Max 3 buttons on a screen. - Body text 18px minimum, buttons 48px tall minimum, full-width primary button. - Plain, short sentences (Grade 3–4 reading level). No jargon, no blaming words. - Use icons + text labels together, never icon-only. - Risk colours: green = OK, amber = "Pause and read". Do NOT use red alarms. - Always show a "Back" link top-left and a "Home" icon in a bottom nav. - Bottom nav: Home, Check, Ask for help, My stuff. Main user: Alex (PWID). Supporter: Mei.

Prompt 1 Annotations: This generated the first wireframes. (The first row of wireframes). Not feature-exclusive yet but it helped to form the ui that followed after every prompt.

Prompt 2: Using the rules above, create these screens for the "Check my reply" feature.Use case: Before sending a reply, Alex types it in. The app highlights
personal or risky details (being home alone, times, address, phone, NRIC,
bank details, passwords/OTP) and explains each in one simple sentence.
Alex can edit and check again, copy the reply, or save it as a PRIVATE draft
that only he can see. Supporters never see drafts.

Screens:

A1 Home — big buttons "Check a message I got", "Check my reply",

  "Ask for help".

A2 Check my reply — large text box (hint: "Type or paste what you want to

  send"), character counter /1000, primary button "Check".

A3 Result: Pause and read — amber banner. Show the reply

  "I'm home alone until 8. Can you come over?" with "home alone" and

  "until 8" highlighted. Under it, 2 cards, each with an icon and one

  sentence, e.g. "This tells them you are alone." / "This tells them how long

  you'll be alone." Link "Why is this risky?". Buttons: "Edit my reply"

  (primary), "Save as private draft", "Copy anyway".

A4 Edit — the text box pre-filled, now showing only "Can you come over?",

  button "Check again".

A5 Result: Looks OK — green banner "No risky details found", buttons

  "Copy reply" (primary), "Save as private draft".

A6 Copy anyway confirm — dialog "This reply still shares: being home

  alone. Copy anyway?" buttons "Go back and edit" (primary), "Copy anyway".

A7 Save draft — optional name field (max 50), lock icon with

  "Only you can see this", button "Save".

A8 My drafts — list cards: name, date, green/amber badge, lock icon.

  Empty state: "No drafts yet."

A9 Draft detail — text, last check result, buttons "Edit", "Copy",

  "Delete".

A10 Delete confirm — "Delete this draft? You can't undo this."

  buttons "Keep it" (primary), "Yes, delete".
A11 Error state on A2 — empty box message "Please type your reply first."

Prompt 2 Annotations: This helped to generated the second row of wireframes and made it start to look more like my features and started to make it more feature-exclusive. It kept the overall UI and rules but changed the first set of wireframes drastically to add my feature-exclusive screens.

Under “Create risk explanation wireframe”

Section 1 Prompt: Help make another screen wireframe that depicts the screen showed when "Why is this risky?' clicked.
Annotations: This helped make a screen for when the “Why is this risky?” is clicked

Section 1 Prompt: Create a shared "My stuff" hub screen linking to both My drafts and My help requests
Annotations: Made my drafts and my help requests share a screen in “My stuff”

Section 1 Note*: For every other change unstated in the prompt, it is manually done by me.


Under “Wire interactive prototype”

Section 1 Prompt: Make this screen a wired prototype (interactable)
Annotations: Made it interactable

Section 1 Prompt: Remove the previous prototype links and ensure you make an interactable prototype through and within what is selected only. Do not link it to the other screens outside what's selected.
Annotations: I asked it to remove the previous links because it was linking to the other sections instead of linking only what is selected


Under “Update message-check screens”

Notes: I copied pasted section 1 and renamed it to section 2 to experiment. *THERE ARE SOME PARTS IN THIS SECTION IS OUT OF MY FEATURE SCOPE

Section 2 Prompt: For check a message, and the ask for help page, ensure you don't feature anything in the app in third person and make it as if it's like an actual app itself; therefore remove "Tap to load an example request" and instead show a blank box with an input box. Ensure the screens are consistent: eg but limited to instead of "Change example" write "Check another message I got" which leads to B1 again.
Annotations: Ensured the app doesn’t seem like it is breaking the 4th wall and made it more like an actual app.

Section 2 Prompt: I wasn't looking for this. I wanted you to have shown the possible texts in the input boxes after I click on the empty box. I liked that when I wanted to click the empty to textbox to simulate typing something inside, it showed the text; add it back and I disliked that you removed it. I want you to add back the Copied to clipboard. Everything should have a clear flow and not there for the sake of the AI prompt. Add everything from "A" screens before back; eg A11, etc.. I like what you did for the "Check a message I got" and "Ask for help"; keep it. Ensure the "Check a message I got" and "Ask for help" buttons work in screen A1. Remove screen A2c since it is in third person, instead after clicking on "Check  another message I got", it shows the box for the safer reply.  Ensure there's a screens for the safe and unsafe reply each for when "Ask for help" is clicked.
Annotations: Fixing the flow of prototype and ensuring my “Copied to clipboard” page is readded.

Section 2 Prompt: I've changed some buttons, therefore I want you reconfigure the prototype and add a Ask for help blank textbox screen before having the safer example shown in it.
Annotations:

Section 2 Prompt: I got advice to fix any errors there are. Fix accordingly:



\*What's good:\*

- All 11 screens from Prompt A are there (Aspard renumbered them), plus extras like "Why is this risky?", named drafts and the over-limit error.

- Linking is very thorough: 455 links, nothing broken.

- Only "A13 · My drafts (empty)" has no direct link into it. It's probably reached through the conditional "My drafts" button, but worth one click to check.

- No red, no text under 16px, amber and green used correctly.

- The Delete confirm has "Keep it" as the safe main button.

- "Pause and read" highlights the exact risky words.



\*Problems:\*

1. \*Section 2 also has its own copies of Features 1 and 4.\* There are B1–B4 "Check a message I got" screens and C1–C8 "Ask for help" screens. They clash with the real F1 (Yii Xuan) and F4 (Mervyn) designs:

- The help request goes "To: A trusted contact" instead of Mei, with no choosing who and no "What Mei will see" preview.

- It uses a verification-code example instead of the team's Daniel $50 message.

- \*"B" and "C" are already the team's codes for F4 and F1\*, so the names will confuse markers.



  They're fine as Aspard's own stand-ins, but they shouldn't go into the team file.

2. \*The team file has an older version of F2.\* Section 2 here has newer screens that the team file's F2 section doesn't: A9a and A10a (named drafts) and the renamed A2b. Aspard needs to copy the F2 screens from Section 2 into the team file, replacing the old section. The connector can't copy between files, so he has to do it by hand.

3. \*"Check" in the bottom bar goes to Check my reply.\* Everywhere else in the team file it opens Check a message. The team needs to agree on one.

4. \*Some screens share a name.\* There are two "A3 · Reply needed" and two "A5 · Edit my reply". Rename them, e.g. "A3a · Over the limit".

5. \*Page 1 is cluttered with old work.\* There are 22 loose old frames (e.g. "Alex · Home", "Confirmation area"), the old Section 1, and duplicate flows ("SafeStep · Reply check" vs "… 1", "Flow 1"). Delete them, or move them to Page 2 as "AI drafts" evidence for the AI record.

6. \*A2 has three separate "Back" hotspots\* going to A1, A2b and A3. Presumably these are demo shortcuts. Make sure the visible Back goes to A1, or the demo may jump somewhere unexpected.

7. \*A small mismatch with UseCase\_Aspard.md.\* The over-limit message differs: the screen says "over the character limit… shorter reply", while E2 in the use case says "This is a long message. Please check it in smaller parts." One of them should be updated to match the other.



\*Missing pages\* (exceptions in the use case with no screen):

- \*E3 · Draft name too long:\* the field shows "51 / 50" with a message and Save doesn't work.

- \*E4 · Draft not found:\* "We couldn't find that draft."

- \*E6 · Save failed:\* "Sorry, we couldn't save right now. Your text is still here – try again."



Optional: the use case says "Why is this risky?" links to an F5 lesson. A4a explains it on the spot instead. Either change the use case, or add a "Learn more" link to the lesson in the team file.



These are Aspard's screens and count toward his individual prototype mark. It's best if he makes these fixes himself, or at least logs any AI-made ones in his AI record. I can add the three missing exception screens in this file if he's happy for me to.
Annotations: Fixing errors. Added:

E3 · Draft name too ... shows 51 / 50, explains the limit, and disables Save until the name is corrected.
E4 · Draft not found shows “We couldn’t find that draft.” and offers Back to my drafts.
Click Conditional
E6 · Save failed keeps the draft name and reply intact. Try again returns to the normal save flow.
Click Set variable



Section 2 Prompts:
-How come when I open View prototype, it shows an static unclickable image?
-What's the prototype flow name in section 2?
Annotations: Clarifying and checking my flows.


Update feature scope

Feature 2 Fixed Prompt: Only include my feature which is outgoing reply checker. Keep all the drafts feature. Remove message checker and ask for help feature.
Annotations: Kept all screens that includes ONLY my features, removed everything else that isn’t. The mistake is that it removed all the buttons instead of just making it static.

Feature 2 Fixed Prompt: Keep the buttons for the removed features just ensure it is unlinked since the pages are my teammate's role
Annotations: Readded the buttons that linked to the other features. Kept everything else. 

Fixing missing copy screen:
Prompt: For ONLY THIS SECTION ITSELF (Feature 2), WITHOUT AFFECTING THE OTHERS WIREFRAME. Help me link the A14b and A14 screens to their duplicate copy screens; when I click "Copy" in the screens it brings me to their respective duplicate screens however with the temporary popup "Copied to clipboard". ONLY AFFECT THE MENTIONED SCREENS AND NOTHING ELSE.
Annotations: It added the proper links between the correct screens, however had to manually configure some settings like the delay time for the flow the screens to be more consistent and feel more natural.
