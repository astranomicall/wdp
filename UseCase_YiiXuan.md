# SafeStep • Check an incoming message or link
Yii Xuan - Member 1 - Week 9 - UC-01


## 1. ALEX'S GOAL

- Alex has an intellectual disability. He wants to help his friend Daniel.
- He receives a message from an unfamiliar number.
- "It's Daniel. I changed my number. Can you send me $50?"
- Alex wants to know what to check before paying.
- SafeStep can flag warning signs. It cannot confirm who sent the message.
- Alex is signed in and starts on Home. He does not need a supporter.
- **SafeStep checks only what Alex submits.**


## 2. MAIN JOURNEY

1. Alex selects Check a message I got.
2. He types or pastes the message, reviews it and selects Check.
3. SafeStep shows the protective warning first.

   > 🔴 **HIGH RISK — Wait before sending money.**

4. It provides emotional reassurance.

   > It's OK to check before helping someone.

5. It recommends a safe next step.

   > Call the person using a number you already had.
   > Don't have it? Ask someone you trust.

6. It highlights two parts of the message.
   - "I changed my number" means someone could be pretending to be Daniel.
   - "Send me $50" means Alex could lose money if he pays the wrong person.
7. Alex decides to call Daniel using a number he already had.
8. If he has no known number, he can select Ask for help.
9. Alex selects Close without saving and returns Home.
   - **No new record is created and nothing is shared.**


## 3. OTHER CHOICES

### Ask for help

- Feature 4 opens with no recipient selected and no message copied.
- Alex can choose Mei or find independent help.
- Feature 4 handles consent, review and sending.
- Back returns to the result.

### Add an image

- Alex selects Add an image and chooses a screenshot or QR code.
- SafeStep shows the extracted message or website address for review.
- Alex can choose another image or select Check.
- **SafeStep never opens the link automatically.**

### Read aloud

- Alex can select Read aloud, Pause reading and Continue reading.
- The prototype simulates these controls without playing audio.

### Check a link

- Alex can type or paste an address into the message box and select Check.
- The same rules apply to an address read from a QR code.
- Keep the address visible and inactive.
- Assess the website and the message separately.

#### Possible link results

- **Dangerous website**
  - Tell Alex to leave it closed. Explain how he could lose private information.
  - Suggest finding the official website separately.
- **Unknown link**
  - The check finished, but SafeStep could not confirm the site is trustworthy.
  - Leave it closed and ask for help.
  - An urgent installation request still shows High risk for the message.
- **Trusted list**
  - Tell Alex the address is on the list. Ask if it is the site he expected.
  - This does not verify the sender or remove other warnings.
- **Check incomplete**
  - The link checker did not respond. Keep the address visible.
  - Offer Try again, Edit link or Home.

### Check step by step (Guided Checker)

- Alex starts from Home if he cannot share or remember the exact message.
- He chooses a situation and answers one question at a time.
- He can answer Yes, No or I'm not sure.
- He can see his progress, hear questions read aloud or go back.
- Short examples explain unfamiliar words.
- If Alex changes an answer, use only answers from the corrected path.
- **Stop asking questions as soon as a rule gives a result.**

#### Phone call or voice message

1. Did they ask for money?
   - Yes → 🔴 **High risk. Wait before sending money.**
2. Did they ask for a login code or password?
   - Yes ends the questions. Tell Alex to keep the code or password private.
3. Did they give Alex a number to call back?
4. Did they pressure him to stay on the line?

- For questions 1 and 2, continue after No or I'm not sure.
- Remember any uncertainty for the final result.
- If they gave a number, advise Alex to use a number he already trusts.
- If they also pressured him to stay on the line, explain both warning signs.
- If there was only pressure to stay on the line, say he can end the call.
- If neither sign is confirmed, use the fallback below.

#### Shopping

1. Did they ask Alex to pay outside the shopping app?
   - If Yes, **skip question 2** and go straight to question 3.
   - If No or I'm not sure, ask question 2.
2. Did they ask him to pay before delivery?
3. Did they ask him to pay immediately?

**Use the first shopping rule that matches.**

- Outside the app and immediate payment
  - 🔴 **High risk.** Explain both signs and tell Alex not to pay outside the app.
- Outside the app with no confirmed urgency
  - 🟠 **Caution.** Keep payment in the app.
- Immediate payment without a confirmed request to pay outside the app
  - 🟠 **Caution.** Take time before paying.
- Payment before delivery with no confirmed urgency
  - 🟠 **Caution.** Check whether the app can refund Alex if the item never arrives.
- Otherwise, use the fallback below.

#### Something else

1. Ask about money and then codes or passwords, as in the phone call route.
2. If neither answer is Yes, ask whether someone wanted Alex to install an app.
   - Yes gives a caution to wait before installing.
   - I'm not sure gives an unclear result. Wait before downloading and ask for help.
   - No leads to the fallback below.

#### Fallback when no earlier rule gives a result

- If any answer was I'm not sure, offer help.
- If every answer was No, explain that this does not guarantee safety.
- Each result gives a protective action, reassurance, a next step and reasons.
- Alex can ask for help, go back, start again or return Home.

### Private checks (CRUD)

- **Create**
  - Save privately stores Alex's submitted content and result in My checks.
  - Show Check saved only after the save succeeds.
- **Read**
  - Alex opens My checks to review his message, warning signs and advice.
- **Update**
  - Alex selects Edit and check again and removes the $50 request.
  - The risk changes from **High to Medium**. Only the changed number remains flagged.
  - Save changes updates the same record. Cancel keeps the original.
- **Delete**
  - Keep check cancels the deletion.
  - Delete removes the selected check and its findings.
  - Show an empty list if no checks remain.


## 4. FIGMA DEMONSTRATION

- Try an example simulates typing or editing in the prototype.
- The web app lets Alex enter his own content without this menu.

### Seven examples and expected responses

1. Daniel changes his number and asks for $50.
   - Wait and verify using a number Alex already knows.
2. "Don't tell anyone. Send me your home address."
   - Keep your address private. You can still ask for help.
3. "If you are really my friend, send me $50."
   - You do not have to pay to prove you are a friend.
4. Someone threatens to close Alex's account and includes a dangerous link.
   - Leave the link closed. Check the official app separately.
5. Someone tells Alex to install an app immediately.
   - Wait before installing. Show Unknown link separately.
6. "Lunch at 12?"
   - No warning detected. Safety is not guaranteed.
7. Someone asks Alex to pay $10 to collect a prize.
   - Check the offer first. Alex could pay and receive nothing.


## 5. EXCEPTIONS AND RECOVERY

- Empty input prompts Alex to add content.
- An unreadable QR code prompts him to choose a clearer picture.
- "Lunch cost $50" and "Don't send me $50" trigger no payment warning.
- Keep any separate warning about a changed number.
- If a check fails, keep the input and offer retry or edit.
- If the link checker fails, show Check incomplete.
- Show save and update errors at the top with retry and exit options.
- **A failed update or deletion leaves the previous record intact.**


## 6. DESIGN DECISIONS AND WALKTHROUGH CHECKS

### 6.1 Design Rationale — Message Checker & Guided Checker

Both checkers support persons with intellectual disabilities (PWID) in making safer decisions independently.

**Result presentation follows a deliberate sequence.**

1. **Pause first (Protective friction)** — Encourages Alex to pause before taking a potentially harmful action.
2. **Emotional reassurance (Empathy)** — Helps reduce potential guilt or anxiety about questioning someone he trusts.
3. **What to do next (Actionable guidance)** — Provides a practical action before detailed explanations to reduce cognitive load.
4. **Explain why (Understanding)** — Connects warning signs to possible consequences to help Alex recognise similar risks in future.

**Additional design considerations**

- **Guided questions** — Presents one question at a time, allows uncertainty and stops unnecessary questions to reduce mental effort.
- **Accessibility** — Uses simple language, symbols and Read aloud to support different reading abilities.
- **Error recovery** — Preserves input and allows corrections so Alex does not need to start again unnecessarily.
- **Autonomy and privacy** — Allows Alex to decide whether to seek help, save or leave without sharing.

### 6.2 Walkthrough Checks

- Alex may feel rushed.
  - Show the protective action first, followed by reassurance, guidance and reasons.
  - On Daniel's result, check that both phrases and consequences are visible.
- Alex needs to recognise the result without relying on colour.
  - Pair symbols with words in the black-and-white design.
- Alex may struggle to copy a message.
  - Try a screenshot and a QR code. Change the image without opening a link.
- Alex may need more time to read.
  - Use short explanations. Test the pause and continue controls.
- Alex may be unsure when answering guided questions.
  - Select I'm not sure and check that uncertainty is considered.
  - Change an earlier answer and check that outdated answers are ignored.
  - Check that questions stop once a result is reached.
- Alex may want help without sharing the message.
  - Check that the recipient and message fields are blank. Go back to the result.
- Alex needs control over what he saves.
  - Check that all seven results offer saving, help and closing.
  - Save each example and reopen it in My checks.
  - Repeat with Close without saving and check that no new record appears.
- Alex may make a mistake while editing or deleting.
  - Remove the payment request, cancel and reopen the original.
  - Repeat with Save changes. Test Keep check before confirming deletion.


## 7. AI COLLABORATION AND REVIEW

- ChatGPT helped draft the use case, suggest wording, edit Figma and compare results.
- The earlier warning said someone was asking for money.
  - The revised warning tells Alex to wait before sending money.
- The earlier explanation repeated the $50 request.
  - The revision explains how Alex could lose money.
- Two examples originally lacked private saving.
  - All seven now offer the same saving option.

### Potential Usability Concerns

- Alex may consider calling the unfamiliar number if Daniel does not answer.
- Waiting alone may not reduce Alex's anxiety or emotional pressure.
- Alex may hesitate to ask Mei for help because he does not want to disturb her.
- The current guidance may need clearer instructions on what to do if identity verification fails.

### Evidence and limits as of 13 December 2026

- An AI-assisted review checked screen text and navigation destinations.
- It confirmed the shopping shortcut and the trusted-list result.
- It did not test live scanning, private storage, audio or every possible path.
- A student role-play cannot establish usability for people with intellectual disabilities.
- An AI-assisted review checked screen text and navigation destinations.
- It confirmed the shopping shortcut and the trusted-list result.
- It did not test live scanning, private storage, audio or every possible path.
- A student role-play cannot establish usability for people with intellectual disabilities.

