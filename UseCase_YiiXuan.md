# SafeStep — Message Checker & Guided Checker

**Student:** Yii Xuan  
**Member:** 1  
**Week:** 9  
**Feature:** Incoming Message and Link Safety Checks

---
## Business Needs Addressed

| ID | Business Need | How SafeStep Addresses It | Use Case |
|---|---|---|---|
| BN1 | Reduce exposure to scams and financial exploitation. | Identify warning signs and introduce protective friction before users act. | UC-01, UC-02 |
| BN2 | Support users with different cognitive and literacy abilities. | Provide simple language, Read aloud, image input and guided questions. | UC-01, UC-02 |
| BN3 | Promote independent decision-making while allowing optional support. | Provide actionable guidance and allow users to decide when to seek help. | UC-01, UC-02 |
| BN4 | Support users who cannot provide the original message. | Allow users to assess situations through step-by-step questions without submitting the original content. | UC-02 |
| BN5 | Maintain privacy and user control over personal information. | Allow users to privately save, review, edit and delete their checks. | UC-03 |
| BN6 | Improve awareness of common manipulation techniques. | Explain specific warning signs and their potential consequences to support future recognition. | UC-01, UC-02 |

## 1. UC-01 — Check an Incoming Message or Link

**Actor:** Alex (Person with Intellectual Disabilities)

**Goal:** Identify warning signs in a received message or link before taking action.

**Preconditions:**

- Alex has received a message, link, screenshot or QR code.
- Alex has access to SafeStep.
- Alex can perform a check without signing in.
- A supporter is not required.

**Scenario:**

Alex receives a message from an unfamiliar number.

> "It's Daniel. I changed my number. Can you send me $50?"

Alex wants to help his friend but is unsure whether the request is genuine.

### 1.1 Main Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| M1 | Alex selects Check a message I got. | Display the message input screen. |
| M2 | Alex types or pastes the message. | Display the submitted content for review. |
| M3 | Alex selects Check. | Analyse the submitted content for warning signs. |
| M4 | A changed number and payment request are detected. | Display High risk — Wait before sending money. |
| M5 | The warning is displayed. | Reassure Alex that it is OK to check before helping someone. |
| M6 | Guidance is presented. | Recommend calling the person using a number Alex already had. |
| M7 | Warning signs are explained. | Highlight the changed number and payment request with their possible consequences. |
| M8 | Alex selects Close without saving. | Return Home without creating a saved record or sharing information. |

### 1.2 Alternative Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| A1 | Alex selects Add an image. | Allow a screenshot or QR code to be submitted for review. |
| A2 | Alex selects Read aloud. | Provide reading, pause and continue controls. |
| A3 | Alex submits a changed-number message without a payment request. | Display Medium risk and recommend verifying the sender. |
| A4 | Alex submits a message with no detected warning signs. | Explain that no warning signs were detected and safety is not guaranteed. |
| A5 | Alex submits a dangerous website. | Advise Alex to leave it closed and find the official website separately. |
| A6 | Alex submits an unknown website. | Explain the uncertainty and recommend asking for help. |
| A7 | Alex submits a trusted website. | Explain that the website is recognised while retaining any separate message warnings. |
| A8 | Alex selects Ask for help. | Open Feature 4 without automatically sharing the message. |
| A9 | Alex selects Save privately. | Request sign-in if necessary and save the check in My checks. |
| A10 | A payment-related High risk result is displayed. | Display "Already sent money? Ask for help now." above the Ask for help button. |

### 1.3 Exception Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| E1 | Alex selects Check with empty input. | Highlight the input field and request content. |
| E2 | The submitted QR code is unreadable. | Request a clearer image. |
| E3 | The message check fails. | Retain the input and offer Try again or Edit text. |
| E4 | The website checker fails. | Display Check incomplete and offer recovery options. |
| E5 | Saving fails. | Display an error and allow Alex to retry or exit. |

### 1.4 Postconditions

- Alex receives a result and recommended next steps after a successful check.
- No submitted link is automatically opened.
- No information is shared without Alex's decision.
- A record is created only if Alex successfully saves the check.
- SafeStep does not confirm the sender's identity.

---

## 2. UC-02 — Check a Situation Step by Step

**Actor:** Alex (Person with Intellectual Disabilities)

**Goal:** Identify possible warning signs when Alex cannot provide or remember the exact message.

**Preconditions:**

- Alex has experienced a situation that makes him uncertain.
- Alex has access to SafeStep.
- Alex does not need to provide the original message.
- Signing in and having a supporter are not required.

**Scenario:**

Alex receives a phone call asking him to send money. After the call ends, he opens SafeStep to check what happened.

### 2.1 Main Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| M1 | Alex selects Check step by step. | Display available situations. |
| M2 | Alex selects Phone call or voice message. | Display the relevant guided questions. |
| M3 | Alex views the first question. | Ask whether someone requested money, with a short example. |
| M4 | Alex selects Yes. | Stop unnecessary questions and display High risk. |
| M5 | The result is displayed. | Advise Alex to wait before sending money. |
| M6 | The warning is presented. | Provide emotional reassurance and a practical next step. |
| M7 | Alex reviews the explanation. | Explain why the request could be risky. |
| M8 | Alex selects Home. | Return to the Home screen. |

### 2.2 Alternative Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| A1 | Alex selects No. | Continue to the next relevant question. |
| A2 | Alex selects I'm not sure. | Retain the uncertainty and continue where required. |
| A3 | Alex reports a request for a password or login code. | Stop questioning and advise him to keep it private. |
| A4 | Alex reports an unfamiliar callback number. | Recommend using a previously trusted number. |
| A5 | Alex reports pressure to remain on a call. | Explain that he can end the call. |
| A6 | Alex selects Shopping. | Ask shopping-related questions. |
| A7 | Alex reports payment outside the shopping app. | Skip the payment-before-delivery question and check urgency. |
| A8 | Alex confirms outside payment and urgency. | Display High risk and advise against payment outside the app. |
| A9 | Alex reports a non-urgent shopping concern. | Display relevant caution and payment guidance. |
| A10 | Alex selects Something else. | Ask about money, passwords and unfamiliar applications. |
| A11 | Alex changes an earlier answer. | Recalculate the result using only the corrected path. |
| A12 | Alex selects Read aloud. | Provide reading controls. |
| A13 | Alex selects Ask for help. | Open Feature 4. |
| A14 | Alex selects Start again. | Restart the guided check. |

### 2.3 Exception and Fallback Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| E1 | Alex cannot confidently answer a question. | Allow I'm not sure without forcing a Yes or No answer. |
| E2 | No earlier rule matches and uncertainty remains. | Explain the uncertainty and recommend seeking help. |
| E3 | All answers are No. | Explain that no warning signs were identified but safety is not guaranteed. |

### 2.4 Postconditions

- Alex receives guidance based on his answers.
- Uncertainty is considered when determining the result.
- Unnecessary questions stop once sufficient information is available.
- Alex can independently decide whether to seek further help.

---

## 3. UC-03 — Manage Saved Checks (CRUD)

**Actor:** Alex

**Goal:** Save, review, correct or remove previously checked messages.

**Preconditions:**

- Alex is signed in.
- A completed check is available for saving.
- An existing saved check is required for reading, updating or deleting.

### 3.1 Main Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| M1 | Alex selects Save privately. | Create a private record containing the submitted content and result. |
| M2 | Saving succeeds. | Display Check saved. |
| M3 | Alex opens My checks. | Display his saved checks. |
| M4 | Alex selects a saved check. | Display the original message, warning signs and advice. |
| M5 | Alex selects Edit and check again. | Display the existing message for editing. |
| M6 | Alex removes the $50 request and checks again. | Recalculate the risk from High to Medium. |
| M7 | Alex selects Save changes. | Update the existing record. |
| M8 | Alex selects Delete check. | Display a confirmation screen. |
| M9 | Alex confirms Delete. | Remove the selected record and its findings. |

### 3.2 Alternative Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| A1 | Alex cancels editing. | Keep the original record unchanged. |
| A2 | Alex selects Keep check. | Cancel deletion and retain the record. |
| A3 | No saved checks remain. | Display the empty state. |

### 3.3 Exception Flow

| **ID** | **Trigger** | **System response** |
| ------ | ----------- | ------------------- |
| E1 | Saving fails. | Display an error without showing false confirmation. |
| E2 | Updating fails. | Retain the original record and offer retry. |
| E3 | Deletion fails. | Retain the existing record and offer retry. |

### 3.4 Postconditions

- Successful changes are reflected in My checks.
- Cancelled or failed updates leave the original record intact.
- Saved checks remain private to Alex.

---

## 4. Design Rationale

### Message Checker & Guided Checker

Both checkers support PWID in making safer decisions independently.

The result screen follows a deliberate sequence.

1. **Pause first (Protective friction)** — Encourages Alex to pause before taking a potentially harmful action.
2. **Emotional reassurance (Empathy)** — Addresses potential guilt or anxiety about questioning someone he trusts.
3. **What to do next (Actionable guidance)** — Provides a practical action before detailed explanations to reduce cognitive load.
4. **Explain why (Understanding)** — Connects warning signs to possible consequences and supports future recognition.

Additional design considerations:

- **Guided questions** — One question at a time with examples and an uncertainty option.
- **Accessibility** — Simple language, symbols and Read aloud support different reading abilities.
- **Consistency** — Both checkers use a familiar result layout.
- **Error recovery** — Retained input and reversible actions reduce unnecessary repetition.
- **Autonomy and privacy** — Alex decides whether to save, leave or request help.

### Screen Mapping

Select a screen name to open its Figma frame. Flow IDs refer to the use case in each row. T numbers refer to the walkthrough checks in Section 6. Branching questions link to representative screens.

| Use case | Flow or test | Figma screens |
|---|---|---|
| UC-01 | M1–M3 | [Shared Home](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12189) · [Message input](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12236) |
| UC-01 | M4–M8, A2, A8–A10, T1 | [High risk and recovery guidance](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12301) |
| UC-01 | A1 | [Image selection](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-15471) · [Screenshot review](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-15512) · [QR code review](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-15557) |
| UC-01 | A3–A4 | [Medium risk](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-14775) · [No warning detected](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12904) |
| UC-01 | A5–A7 | [Dangerous link](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12764) · [Unknown link with installation request](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12832) · [Trusted link](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-15666) |
| UC-01 | T2–T4 | [Home address request](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-14133) · [Friendship pressure](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-16098) · [Account closure threat](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-16215) |
| UC-01 | T5–T7 | [Application installation](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12832) · [No warning detected](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12904) · [Prize fee](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-14909) |
| UC-01 | E1–E2 | [Empty input](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12966) · [Unreadable QR code](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-15891) |
| UC-01 | E3–E5 | [Check failed](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-13034) · [Website check incomplete](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-15848) · [Save failed](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-13077) |
| UC-02 | M1–M3, A1–A2, E1 | [Situation selection](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-16663) · [Call — money](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17294) |
| UC-02 | M4–M8, A12–A14 | [Wait before sending money](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-16686) |
| UC-02 | A3–A5 | [Call — code or password](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17318) · [Call — callback number](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17342) · [Call — pressure to stay](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17886) |
| UC-02 | A3–A5 results | [Keep your code private](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-16796) · [Use a trusted number](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17718) · [End the call](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17773) |
| UC-02 | A6–A7, A11 | [Shopping — outside payment](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17533) · [Shopping — payment before delivery](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17603) · [Shopping — urgency](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17580) |
| UC-02 | A8–A9 | [Do not pay outside the app](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17016) · [Keep payment in the app](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17074) · [Check before paying](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17129) · [Take time before paying](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17184) |
| UC-02 | A10 questions | [Other — money](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17414) · [Other — code or password](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17437) · [Other — installation](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17461) |
| UC-02 | A10 installation results | [Pause before installing](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-16851) · [Uncertain installation](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-16961) |
| UC-02 | E2–E3 | [Risk unclear](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-16906) · [All answers No](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-17239) |
| UC-03 | M1–M4 | [High risk and recovery guidance](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12301) · [My checks after saving](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12378) · [Saved details](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12500) |
| UC-03 | M5–M7, A1 | [Edit message](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12581) · [Recheck result](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12621) · [Updated saved details](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-13258) |
| UC-03 | M8–M9, A2–A3 | [Delete confirmation](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12683) · [No saved checks](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-12728) |
| UC-03 | E1–E3 | [Save failed](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-13077) · [Update failure](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-13151) · [Delete failure](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=1-13210) |

---

## 5. AI Collaboration Record

**AI tools:** ChatGPT and Figma AI

**Student responsibility:** Define requirements, review suggestions, identify problems and decide which changes to accept.

The following prompts are selected from previous interactions.
Original excerpts retain the student's wording. Reconstructed prompts
summarise earlier instructions where the full wording was unavailable.

### 5.1 AI-Assisted Design Prompts

These prompts were used to create or modify the prototype.

#### D1 — Shared starting point

**Student prompt (original):**

> Why seperate starting point, I want same starting point,but prob different input for the text field,so its easier for a clickable prototype

**Design decision:**

Use a shared starting point with different example inputs to simplify the clickable demonstration.

#### D2 — Low-fidelity wireframe

**Student prompt (original):**

> Make the wireframe black and white color

**Design decision:**

Use a black-and-white wireframe and communicate risk through symbols and words.

#### D3 — Message input and accessibility

**Student prompt (reconstructed):**

> Allow Alex to type or paste a message, add an image or QR code and use Read aloud.

**Design decision:**

Support users with different reading abilities and difficulties copying messages.

#### D4 — Risk communication

**Student prompt (reconstructed):**

> Show the protective warning first, followed by emotional reassurance, what the user can do and why the message is risky.

**Design decision:**

Prioritise immediate safety guidance while acknowledging emotional pressure.

#### D5 — Differentiating website results

**Student prompt (original excerpt):**

> Change the link word to make it noticible Like a safe link, unknown link, and a dangerous link is easily differentiatable

**Design decision:**

Provide distinguishable website results and appropriate guidance for each classification.

#### D6 — Guided Checker accessibility

**Student prompt (reconstructed):**

> Add short examples below unfamiliar questions for PWID. Use the same result layout as the Message Checker and include emotional reassurance.

**Design decision:**

Reduce misunderstanding and maintain consistency between both checking methods.

#### D7 — Realistic phone-call scenario

**Student prompt (original):**

> The problem is i would not open scam app while calling, make it after he called

**Design decision:**

Allow Alex to review a suspicious interaction after the call has ended.

#### D8 — Interface consistency

**Student prompt (original):**

> Do not create new flow,just join them together by buttons.

**Design decision:**

Connect existing features through consistent navigation without introducing unnecessary workflows.

#### D9 — Private check management

**Student prompt (reconstructed):**

> Allow users to save, reopen, edit, recheck and delete their own checks.

**Design decision:**

Support independent record management and correction of mistakes.

### 5.2 AI-Assisted Checking and Review Prompts

These prompts were used to question AI-generated output, identify weaknesses and decide improvements.

#### C1 — Missing risk classifications

**Student prompt (original):**

> How about the error high risk mid risk or low risk part,its not included in use case

**Issue identified:**

The earlier use case did not clearly explain different risk outcomes.

**Student decision:**

Include alternative outcomes and explain how the advice changes according to the detected warning signs.

#### C2 — Incorrect identity assumptions

**Student prompt (reconstructed):**

> How does SafeStep know the sender is Daniel? What if someone is pretending to be him?

**Issue identified:**

Personalised guidance could incorrectly suggest that the sender's identity was verified.

**Student decision:**

Recommend contacting the person through a previously known number without confirming their identity.

#### C3 — False positive payment warnings

**Student prompt (reconstructed):**

> What happens if someone says "Lunch cost $50" or "Don't send me money"?

**Issue identified:**

Detecting payment-related words alone could produce unnecessary warnings.

**Student decision:**

Consider the meaning of the message and distinguish payment requests from ordinary or negative statements.

#### C4 — Unknown website classification

**Student prompt (original):**

> How about unknown links not found on urlhaus and google? Is it still classify as safe?

**Issue identified:**

An undetected website may still be dangerous.

**Student decision:**

Treat unknown websites cautiously and avoid guaranteeing safety.

#### C5 — Guided Checker logic

**Student prompt (original excerpt):**

> can change prototype to reach this one,and check if any logical error

**Issue identified:**

Incorrect branching could introduce unnecessary questions or inconsistent results.

**Student decision:**

Review question order, early stopping, uncertainty handling and corrected answers.

#### C6 — Excessive decision complexity

**Student prompt (reconstructed):**

> Would a second level of follow-up questions become too complicated for PWID?

**Issue identified:**

Deep decision trees could increase cognitive demand.

**Student decision:**

Keep follow-up guidance simple and avoid unnecessary branching.

#### C7 — Business needs and independence

**Student prompt (original):**

> Does it Support different levels of independence, cognitive accessibility needs and changing support arrangements.

**Issue reviewed:**

Whether users with different support needs can complete the checking process.

**Student decision:**

Retain independent checking, optional assistance, accessible input methods and voluntary sharing.

---

## 6. Prototype Walkthrough Checks

### 6.1 Message Checker

| **ID** | **Test scenario** | **Expected result** |
| ------ | ----------------- | ------------------- |
| T1 | Daniel changes his number and requests $50. | High risk. Wait and verify using a known number. |
| T2 | Someone requests Alex's home address. | Advise Alex to keep his address private. |
| T3 | Someone pressures Alex using friendship. | Explain that friendship does not require payment. |
| T4 | Someone threatens account closure with a dangerous link. | Leave the link closed and check the official website separately. |
| T5 | Someone requests immediate app installation. | Wait before installing and display the website assessment separately. |
| T6 | Alex receives a lunch invitation. | No warning detected. Safety is not guaranteed. |
| T7 | Someone requests payment to collect a prize. | Explain the potential financial loss. |

### 6.2 Guided Checker

| **ID** | **Test scenario** | **Expected result** |
| ------ | ----------------- | ------------------- |
| T8 | Alex confirms a payment request during a previous call. | Display High risk immediately. |
| T9 | Alex selects I'm not sure. | Retain uncertainty without forcing an answer. |
| T10 | Alex confirms payment outside a shopping app. | Skip the unnecessary question and check urgency. |
| T11 | Alex changes an earlier answer. | Ignore answers from the previous path. |
| T12 | Alex answers No to every question. | Avoid guaranteeing safety. |

### 6.3 CRUD and Recovery

| **ID** | **Test scenario** | **Expected result** |
| ------ | ----------------- | ------------------- |
| T13 | Save and reopen a check. | Display the original content and result. |
| T14 | Remove the payment request and recheck. | Risk changes from High to Medium. |
| T15 | Cancel an update. | Original record remains unchanged. |
| T16 | Select Keep check. | Deletion is cancelled. |
| T17 | Confirm deletion. | Selected record is removed. |
| T18 | Close without saving. | No new record is created. |
| T19 | Submit empty input. | Display corrective guidance. |
| T20 | Simulate a failed check. | Retain the input and offer recovery. |

---

## 7. Review and Limitations

### Potential Usability Concerns

**Message Checker**

- Alex may still trust the unfamiliar sender despite the warning.
- Alex may misunderstand No warning detected as a guarantee of safety.
- Alex may be unsure what to do if the trusted contact does not answer.

**Guided Checker**

- Alex may struggle to select the correct situation.
- Alex may misunderstand a question and receive an inaccurate result.
- Alex may select No instead of I'm not sure to finish faster.

### Prototype Limitations

- Try an example is provided for prototype demonstration.
- Read aloud controls are simulated without actual audio.
- Live message analysis, website scanning and database persistence require implementation testing.
- Walkthrough checks describe expected behaviour and do not establish successful usability testing.
- AI-assisted review and student role-play cannot establish usability for PWID.
