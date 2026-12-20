# Use Case — Feature 5: Account and Sign-in Management

> **Author:** Hong Yu · **Project:** SafeStep · **Version:** 2.1 (matches the team's final Figma file, "Check", 14 Dec 2026)
> **AI assistance:** Research, the first draft of this use case and the Figma refinements were made with Claude (LLM). The first wireframe draft came from Figma AI. I reviewed and revised all of it. Every prompt, what the AI produced, and what I changed are in Section 17.

---

## 1. Summary

Alex has a severe intellectual disability and reads very little. Signing in must never stop him from checking a scam, and it must never become the scam.

- **No passwords and no codes.** On a new phone, Alex chooses **Use my PIN**, **Use my other phone** or **Ask Mei for help**.
- **Picture matching.** The new phone shows one picture. Alex taps the same picture on his other phone, or Mei taps it after she calls him.
- **"Only continue if you started this sign-in."** If someone else tries to sign in, **This is not me** or a wrong picture rejects the request.
- **Alex stays in control.** He chooses his helpers, changes his PIN, signs out or deletes his account.
- **Easy Read:** a picture beside every message, short sentences, and a **Listen** button.

**Use cases:** UC-5A Create my account · UC-5B Sign in on a new phone · UC-5C Stop a sign-in that isn't me · UC-5D Mei helps Alex sign in · UC-5E Manage my account

## 2. Business need (team need 5: simple, safe sign-in)

| Problem | Analysis | Key fact (source) | How Feature 5 meets it |
|---|---|---|---|
| Codes are easy to give away | Scammers ask for one-time codes to get into accounts. A PWID may not see the trick. | Scam victims often give away their one-time codes without knowing (Singapore Police Force advisory, 2020; ScamShield) | No codes after set-up (BR4). The trusted phone says "Only continue if you started this sign-in." |
| Passwords are a memory test | Alex can't rely on remembering a password. | Sign-in must not depend on a memory test alone (WCAG 2.2, SC 3.3.8) | Stays signed in; picture matching; a short 4-number PIN |
| Help must come in time | Adults with intellectual disability fix lockouts with family help and check with a trusted person before acting. | Johnson et al., ASSETS 2026 | **Ask Mei for help** is one of 3 sign-in choices (B2) |
| Help without losing privacy | Helper features can be misused. | Same study | Alex chooses his helpers; they only answer his requests and never see his PIN or data |
| Plain "yes" approvals get tapped without thinking | Matching what's on the other screen stops blind approval. | Microsoft number matching (2023); CISA (2022) | Approve by tapping the matching picture, 1 of 3 |

## 3. Actors

| Actor | Type | Goal |
|---|---|---|
| Alex | Primary: adult with a severe intellectual disability | Get in quickly and safely; keep strangers out |
| Mei | Secondary: Alex's supporter and sign-in helper | Help Alex sign in when he asks, without seeing his PIN or data |
| Set-up helper | Secondary: Mei or a MINDS staff member | Help Alex create his account while he picks his own PIN |
| Scammer | Attacker | Open Alex's account from another phone |
| Features 1–4 | System (team) | Ask Alex to sign in, send Mei's invite (F3), show Mei's requests and alerts (F4) |
| SafeStep | System | Sign people in and protect accounts |

## 4. Scenarios

**Main: new phone.** A message says "It's Daniel. I changed my number. Send me $50." Alex wants to check it, but he's on a new phone. He taps **Sign in to continue**, types his number and taps **Use my other phone**. The new phone shows an apple. On his other phone, he taps the apple ("Sign-in approved"), and the new phone says "You are in!"

**Scam.** A scammer tries to open Alex's account. Alex's phone says "Match the picture. Only continue if you started this sign-in." He didn't start it, so he taps **This is not me**: "Sign-in rejected." Mei gets an alert: "Someone tried to open Alex's SafeStep."

## 5. UC-5A: Create my account

- **Preconditions:** Alex has the app, a phone number and internet. A helper may be with him.
- **Postconditions:** Success: his account exists (name, number, photo, PIN stored as a hash), and he is signed in. Failure: nothing is saved.

**Main flow**
- M1. [W1 · Welcome](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-92): "Stay safe from scams." → **Create an account**.
- M2. [A1 · What name would you like to use?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-164) → types "Alex" → **Next**.
- M3. [A2 · Your phone number](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-196) (+65) → **Next**.
- M4. [A3 · Check your texts. Tap the link.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-231) (a one-time link, no code to type).
- M5. [A4 · Take a photo of you](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-262) → **Take photo** or **Skip**.
- M6. [A5 · Pick a PIN](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-295) (4 numbers; the helper looks away).
- M7. [A6 · Type your PIN again](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1194).
- M8. [A7 · Your account is ready.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-358) → **Go to Home**.

**Alternate flows**
- A1. **Tips for my helper** (on A1) → [H1 · Helping someone sign up?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-121): ask what name they want; look away during the PIN; never ask for the PIN.
- A2. Mei joins from Alex's invite (Feature 3) → [S9M · Hi Mei](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2183) → her number, filled in → [S10M · You are all set, Mei.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2255) → Feature 3's Accept invite.
- A3. **Continue without signing in** (W1) → Home. Alex signs in later, when a feature needs it.
- A4. **Show PIN** on A5/A6; **Back** keeps what was typed.

**Exception flows**
- E1. Number already used → [A2e](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1080) "This number has an account already." → **Sign in instead**.
- E2. Link not tapped within 15 minutes → **Send a new text**.
- E3. PIN too easy (1111, 1234) → [A5e](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1123) "Too easy to guess. Pick other numbers."
- E4. PINs not the same → [A6e](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1257) "The PINs are not the same." → **Pick again**.
- E5. No internet → "No internet right now. Try again soon." (typed text is kept).

## 6. UC-5B: Sign in on a new phone

- **Preconditions:** Alex has an account and is not signed in on this phone.
- **Postconditions:** Success: he is signed in here, and his other phone is signed out (one phone at a time). Failure: nothing changes.

**Main flow (use my other phone)**
- M1. W1 **Sign in** (or **Sign in to continue** from Features 1 and 2) → [B1 · Your phone number](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1327) → **Next**.
- M2. [B2 · How would you like to sign in?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-384) → **Use my other phone**.
- M3. New phone: [B3 · Check your other phone](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-425), showing a big apple and "Choose this picture there."
- M4. Other phone: [C1 · Match the picture](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-719) → taps the apple → [C2 · Sign-in approved](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-644).
- M5. [B7 · You are in!](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-584) → **Go to Home**, or back to the feature he came from.

**Alternate flows**
- A1. **Use my PIN** → [B5 · Type your PIN.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-492) → B7.
- A2. **Ask Mei for help** → [B4 · We asked Mei. Show Mei this picture.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-456) → UC-5D.
- A3. **Try another way** (B3 → B2), or **Cancel** (→ Home).

**Exception flows**
- E1. No account → [B1e](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1362) "No account has this number." → **Try again** / **Create an account**.
- E2. No reply → [B9 · Still waiting](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1481) → **Try again** / **Use my PIN** / **Ask Mei for help**.
- E3. Wrong picture → the request is rejected ([C3 · Sign-in rejected](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-761)), and Alex chooses another way on B2.
- E4. Wrong PIN → [B5e](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1410) "That PIN is not right. Try again." (no count of tries is shown).
- E5. 5 wrong PINs → [B6 · Let's take a break](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-555) → **Ask Mei** (big) or **OK**; PIN sign-in pauses for 15 minutes.
- E6. No internet → [B10 · No internet right now](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1514) → **Try again**.

## 7. UC-5C: Stop a sign-in that isn't me

- **Preconditions:** Alex is signed in, and someone chose **Use my other phone** for his account.
- **Postconditions:** Not Alex: the request is rejected, new-phone requests are blocked for 24 hours, and Mei is alerted. Alex: the new phone is signed in.

**Main flow**
- M1. [C1 · Match the picture](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-719) on Alex's phone: "Trusted phone · Samsung, 3:15 pm", "Only continue if you started this sign-in.", Apple / Bus / Cat, "Didn't ask to sign in? Stop the request."
- M2. Alex taps **This is not me**.
- M3. [C3 · Sign-in rejected. This sign-in was not approved.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-761) → **Done**.
- M4. Mei gets [M4 · Someone tried to open Alex's SafeStep.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-878) → **Call Alex**.

**Alternate flows**
- A1. It is Alex: he taps the apple → [C2 · Sign-in approved](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-644).
- A2. He ignores it: the request ends after 10 minutes. Doing nothing is safe.

**Exception flow**
- E1. A wrong picture (Bus or Cat) → C3 "Sign-in rejected."

## 8. UC-5D: Mei helps Alex sign in

- **Preconditions:** Mei is Alex's supporter and his chosen helper, and Alex tapped **Ask Mei for help**.
- **Postconditions:** Alex is signed in. Mei never sees his PIN or data.

**Main flow**
- M1. [M1 · Alex wants to sign in on a new phone.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-794) "Call Alex first to check it's really him."
- M2. Mei taps **Call Alex** and asks which picture he sees.
- M3. She taps the apple → [M2 · Alex is in. Thank you.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-850) Alex sees B7.

**Alternate flows**
- A1. **No, stop this.** → [M3 · You stopped it. Alex's account is safe.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1604) Alex goes back to B2.
- A2. With two helpers, the first answer counts.

**Exception flows**
- E1. Wrong picture → M3.
- E2. The request ends after 10 minutes.

## 9. UC-5E: Manage my account

- **Preconditions:** Alex is signed in.
- **Postconditions:** the change is saved, he is signed out, or the account is deleted.

**Main flow (helpers)**
- M1. [E1 · My account](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-905) → **My helpers**.
- M2. [E2 · My helpers](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-981): "Mei · Helped you on 9 Dec" → **Remove Mei**.
- M3. [E4 · Remove Mei as a helper?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1047) → **Keep Mei** (big) or **Remove**.
- M4. [E2b · You have no helpers yet.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1632)

**Alternate flows**
- A1. **Add a helper** → [E3 · Add a helper](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1688) (from his supporters in Feature 3; up to 3).
- A2. **Change PIN** → [E5 · Type your PIN first.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1749) → [A5c · Pick a new PIN](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1812) → [A6c · Type your new PIN again](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1875) → [E1c · PIN changed.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1938)
- A3. **Sign out** → [E6 · Sign out of this phone?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2019) → **Stay signed in** (big) or **Sign out**.
- A4. **Delete account** → [E7 · Talk to Mei first?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2052) → **Keep my account** (big) or **Delete anyway** → [E8 · Type your PIN to delete.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2093) → [E9 · Your account is deleted.](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2156)

**Exception flows**
- E1. Wrong PIN on E5/E8 (the same 5-try pause).
- E2. No supporters to add.
- E3. No internet: nothing is saved.

## 10. Business Rules

- BR1. One account per phone number.
- BR2. PINs are stored only as a hash.
- BR3. 5 wrong PINs → a 15-minute pause, with **Ask Mei** offered.
- BR4. SafeStep never shows, sends or asks for a sign-in code.
- BR5. A new phone signs in only by a picture match (other phone or helper) or the PIN.
- BR6. One phone at a time.
- BR7. Up to 3 helpers, chosen by Alex. Helpers only answer his requests and never see his PIN or data.
- BR8. **This is not me** or a wrong picture rejects the request, blocks new-phone requests for 24 hours, and alerts Mei.
- BR9. Every Alex screen uses Easy Read and has a **Listen** button.
- BR10. Deleting the account asks "Talk to Mei first?", then needs the PIN.

## 11. CRUD Summary

| Operation | What | Screens | Route idea (finalised in Week 15) |
|---|---|---|---|
| Create | Account; helper; sign-in request; session | A1–A7; E3; B3, B4; B7 | `POST /signup`, `/account/helpers`, `/signin/request`, `/signin/pin` |
| Retrieve | My account; my helpers; requests on the trusted phone or Mei's phone | E1, E2; C1, M1 | `GET /account`, `/account/helpers`, `/requests/<id>` |
| Update | PIN; approve or reject a request | E5–A6c; C2, C3, M2, M3 | `POST /account/pin`, `/requests/<id>/answer` |
| Delete | Helper; session (sign out); account | E4; E6; E7–E9 | `POST /account/helpers/<id>/delete`, `/signout`, `/account/delete` |

## 12. Classes (OOP preview)

- `User` (base) → `MemberUser`, `SupporterUser`. Supporters land on the supporter view (polymorphism in `home_page()`).
- `Session`: user_id, device_name, created_at; `end()`.
- `SignInRequest`: user_id, method, picture, status (`waiting` → `approved` / `rejected` / `ended`); `approve(picture)`, `reject()`, `is_expired()`.
- `SignInHelper`: user_id, helper_id; at most 3 per user.
- `PictureSet`: 12 everyday pictures; `pick()` returns 1 to show and 2 more for the trusted phone.

## 13. User Journeys

### Alex (new phone)

| Step | Alex does | Feels | SafeStep shows |
|---|---|---|---|
| 1 | Wants to check Daniel's message on his new phone | Worried | **Sign in to continue** → W1 → B1 |
| 2 | Taps **Use my other phone** | Sure what's next | B3: a big apple |
| 3 | Taps the apple on his other phone | Careful, then proud | C1 → C2 "Sign-in approved" |
| 4 | Checks the message | Focused | B7 "You are in!" → back to the check |

### Mei (helper)

| Step | Mei does | Feels | SafeStep shows |
|---|---|---|---|
| 1 | Gets "Alex wants to sign in" | Alert | M1: "Call Alex first to check it's really him." |
| 2 | Calls Alex and asks which picture he sees | Sure it's him | — |
| 3 | Taps the apple | Useful | M2 "Alex is in. Thank you." |
| 4 | Later, gets "Someone tried to open Alex's SafeStep" | Concerned | M4, with **Call Alex** |

## 14. Screen Mapping

Each link opens the frame in the team's final Figma file. Flow IDs refer to the use case in each row. T numbers refer to the walkthrough checks in Section 15.

| Use case | Flow or test | Figma screens |
|---|---|---|
| UC-5A | M1–M8, T1 | [W1 · Welcome](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-92) · [A1 · Your name](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-164) · [A2 · Phone number](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-196) · [A3 · Check your texts](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-231) · [A4 · Take a photo](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-262) · [A5 · Pick a PIN](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-295) · [A6 · PIN again](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1194) · [A7 · Account ready](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-358) |
| UC-5A | A1–A2, T5 | [H1 · Tips for my helper](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-121) · [S9M · Hi Mei](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2183) · [S10M · Mei is all set](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2255) |
| UC-5A | E1, E3–E4, T2–T4 | [A2e · Number used](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1080) · [A5e · Too easy](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1123) · [A6e · Not the same](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1257) |
| UC-5B | M1–M5, T6 | [B1 · Phone number](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1327) · [B2 · How would you like to sign in?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-384) · [B3 · Check your other phone](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-425) · [C1 · Match the picture](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-719) · [C2 · Sign-in approved](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-644) · [B7 · You are in](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-584) |
| UC-5B | A1–A2, T7 | [B5 · Type your PIN](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-492) · [B4 · We asked Mei](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-456) |
| UC-5B | E1–E6, T8–T10 | [B1e · No account](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1362) · [B9 · Still waiting](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1481) · [C3 · Sign-in rejected](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-761) · [B5e · PIN not right](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1410) · [B6 · Take a break](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-555) · [B10 · No internet](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1514) |
| UC-5C | M1–M4, E1, T11–T12 | [C1 · Match the picture](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-719) · [C3 · Sign-in rejected](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-761) · [M4 · Someone tried (Mei)](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-878) |
| UC-5D | M1–M3, A1, T13–T14 | [M1 · Alex wants to sign in (Mei)](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-794) · [M2 · Alex is in (Mei)](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-850) · [M3 · You stopped it (Mei)](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1604) |
| UC-5E | M1–M4, T15 | [E1 · My account](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-905) · [E2 · My helpers](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-981) · [E4 · Remove Mei](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1047) · [E2b · No helpers](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1632) |
| UC-5E | A1–A4, T16–T18 | [E3 · Add a helper](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1688) · [E5 · PIN first](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1749) · [A5c · New PIN](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1812) · [A6c · New PIN again](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1875) · [E1c · PIN changed](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-1938) · [E6 · Sign out?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2019) · [E7 · Talk to Mei first?](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2052) · [E8 · PIN to delete](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2093) · [E9 · Account deleted](https://www.figma.com/design/1CvBhfWt7NF7cJOiuCTB2D/Check?node-id=35-2156) |

**Links to other features:**
- **Sign in to continue** (Features 1 and 2) → W1.
- **My account** (Feature 2) → E1.
- **Open invite as Mei** (Feature 3) → S9M; S10M → Feature 3's Accept invite.
- **Sign-in request** → M1 and **Sign-in alert** → M4 (Feature 4, Mei's view).
- A7, B7, C3, E6 and E9 → the shared Home.

## 15. Prototype Walkthrough Checks

### 15.1 Create an account (UC-5A)

| **ID** | **Test scenario** | **Expected result** |
| ------ | ----------------- | ------------------- |
| T1 | Alex creates an account with a helper beside him. | Name, phone number, link, photo, PIN twice, then "Your account is ready." and Home. |
| T2 | Alex picks 1234 as his PIN. | "Too easy to guess. Pick other numbers." |
| T3 | Alex types a different PIN the second time. | "The PINs are not the same." with Pick again. |
| T4 | Alex uses a number that already has an account. | "This number has an account already." with Sign in instead. |
| T5 | Mei opens Alex's invite. | Hi Mei, her number filled in, "You are all set, Mei.", then Feature 3's Accept invite. |

### 15.2 Sign in and stop a stranger (UC-5B, UC-5C)

| **ID** | **Test scenario** | **Expected result** |
| ------ | ----------------- | ------------------- |
| T6 | Alex signs in on a new phone with his other phone. | The new phone shows an apple; he taps the apple on his other phone; "Sign-in approved", then "You are in!" |
| T7 | Alex signs in with his PIN. | "You are in!", then back to the feature he came from. |
| T8 | His other phone doesn't answer. | "Still waiting", with Try again, Use my PIN and Ask Mei for help. |
| T9 | Alex types a wrong PIN, then 5 wrong PINs. | "That PIN is not right. Try again." No count of tries. After 5: "Let's take a break", with Ask Mei as the big button. |
| T10 | Alex types a number with no account. | "No account has this number." with Create an account. |
| T11 | Someone else starts a sign-in for Alex's account. | Alex taps This is not me; "Sign-in rejected"; Mei gets "Someone tried to open Alex's SafeStep." |
| T12 | The wrong picture (Bus) is tapped. | "Sign-in rejected." Nothing in the account changes. |

### 15.3 Mei helps, and manage my account (UC-5D, UC-5E)

| **ID** | **Test scenario** | **Expected result** |
| ------ | ----------------- | ------------------- |
| T13 | Alex asks Mei for help. | Mei is told to call Alex first; she taps the apple; "Alex is in. Thank you."; Alex sees "You are in!" |
| T14 | Mei taps No, stop this. | "You stopped it. Alex's account is safe."; Alex goes back to choose another way. |
| T15 | Alex taps Remove Mei, then Keep Mei. | Mei stays a helper. Remove instead shows "You have no helpers yet." |
| T16 | Alex changes his PIN. | Old PIN first, new PIN twice, then "PIN changed." |
| T17 | Alex taps Sign out, then Stay signed in. | He stays signed in. Sign out instead goes to Home. |
| T18 | Alex taps Delete my account. | "Talk to Mei first?" with Keep my account as the big button; Delete anyway needs his PIN, then "Your account is deleted." |

---

## 16. Review and Limitations

### Potential Usability Concerns

**Signing in**

- Alex may not have his other phone nearby when he needs to sign in.
- Alex may tap the wrong picture by mistake and be rejected, then need to try another way.
- A scammer on the phone could tell Alex which picture to tap. The extra question "Is someone telling you to do this?" is future work.
- Alex may forget his PIN. Ask Mei for help is always one of the 3 choices.

**Mei and managing the account**

- Mei may tap the picture without calling Alex first, even with the warning on her screen.
- Alex may remove Mei by mistake. Keep Mei is the big button, and he can add her back.
- Alex may not understand that deleting can't be undone. "Talk to Mei first?" asks him to pause.

### Prototype Limitations

- Tapping the keypad stands for typing the right PIN; wrong-PIN screens are shown separately.
- View my other phone stands for Alex picking up his other phone, and Mei's phone opens after 3 seconds.
- Listen controls are simulated without actual audio.
- The text message link, the 24-hour block, the 15-minute pause and the 10-minute request time need implementation testing.
- My photo (E1) and "We told Mei" (C4) are not linked in the team prototype.
- Walkthrough checks describe expected behaviour and do not establish successful usability testing.
- AI-assisted review and student role-play cannot establish usability for PWID.

---

## 17. AI Collaboration Record

**AI tools:** Claude (LLM) and Figma AI

**Student responsibility:** I set the requirements, reviewed every AI output, found the problems and decided which changes to keep.

### 17.1 Prompts used

**P1: Research and redesign (Claude, 09 Dec), my original wording:**

> i think this feature is not optimised and might not help pwids that much use what i uploaded and create a new one but feature is still log in and account management

- **AI output:** a research summary (Section 2) and a new use case built around no codes, picture matching, Mei as a helper and Easy Read.
- **My decision:** keep the feature as log-in and account management; no fingerprint sign-in.

**P2: Use case → wireframe (Figma AI, 09 Dec).** This prompt was built from this use case (Sections 5–10), within Figma AI's 2,000-character limit. Copied word for word:

```
"SafeStep" mobile app (390x844) for Alex, who has severe intellectual disability and reads little, and Mei, his supporter. Easy Read: a picture beside every message, max 10 words. Black and white, no red. Title 30px, text 18px, 54px full-width buttons, max 3, safe choice = big button. Alex's top bar: Back, Listen, SafeStep. No Back on end screens. Grey "Pause and read" box only for warnings. Every end screen has a button. W1 "Stay safe from scams." Sign in, I'm new; H1 helper checklist "Helping Alex set up?" Start; A1 "What is your name?" A2 "Your phone number" +65; A3 "Check your texts. Tap the link." Send a new text; A4 "Take a photo of you" Take photo, Skip; A5 "Pick a PIN" 4 dots, 64px keypad, Show PIN; A7 "You are all set, Alex." his photo. Go to Home; B2 "Hi Alex" his photo; 3 big picture buttons: My old phone, Ask Mei, My PIN; B3 big apple "Look at your old phone. Tap this picture there."; B4 big apple "We asked Mei. Show Mei this picture." Call Mei; B5 "Type your PIN." like A5; B6 "Let's take a break" Ask Mei, OK; B7 big check "You are in!" Go to Home; B8 "That did not match. We stopped it." Try again, Ask Mei; Alex's old phone: C1 phone picture "Someone wants to open your SafeStep on another phone." "Samsung, 3:15 pm" "Is it you?" No, not me / Yes, it's me; C2 call picture "Is someone telling you to do this?" No, it's just me / Yes, someone told me; C1b "Tap the picture you see on your new phone." apple, bus, cat; C3 "We stopped it. Your account is safe." Tell Mei, Done; Mei's phone: M1 "Alex wants to sign in on a new phone." warning "Call Alex first to check it's really him." Call Alex, apple/bus/cat, No, stop this. M2 "Alex is in. Thank you." Done. M4 "Someone tried to open Alex's SafeStep." Call Alex; Bottom nav Home, Check, Ask for help, My stuff: E1 My account: photo, name, cards My helpers, My PIN, My photo; Sign out; link Delete my account. E2 My helpers: Mei, Remove; Add a helper. E4 "Remove Mei as a helper?" Keep Mei, Remove
```

- **AI output:** 25 screens in black and white, with every label word for word.

**P3: Matching the team's final file (Claude, 14 Dec), my original wording:**

> add links to match the md to the teams figma 

- **AI output:** this use case was updated to match the screens and links in the team's final Figma file.

### 17.2 Evaluation of the AI wireframe and refinements

| # | Problem in the Figma AI output | Why it matters for Alex | Refinement |
|---|---|---|---|
| 1 | No screen was linked | The prototype couldn't be clicked through | Every flow linked, including links to Features 1–4 |
| 2 | Choice buttons on B2 were small | Alex needs big targets | 96px buttons with large icons |
| 3 | Picture tiles on C1 and M1 were small | Matching must be easy to see | Larger picture tiles |
| 4 | "Remove" on E2 was unclear | A button should say what it does | "Remove Mei" |
| 5 | M4 had no Done button | Dead end for Mei | **Done** added |
| 6 | Photo-real AI faces | Not real people; distracting | Grey photo placeholders |
| 7 | A helper checklist that didn't match the use case | The screen must come from the use case | Rewritten as 3 short tips (H1) |
| 8 | 28 screens missing (errors, Mei's side, manage account) | Exception flows had no screens | Added from Sections 5–9 |

**Team merge (14 Dec):** when the Figma files were merged, the team simplified the new-phone sign-in. "Is this you?" and "Is someone telling you to do this?" became "Match the picture" with **This is not me**. I kept the team's version, so all features look the same. The extra question "Is someone telling you to do this?" is future work.

### 17.3 AI suggestions I rejected

- Fingerprint sign-in.
- Photo-real faces from Figma AI.

### 17.4 My own decision

Kept or changed after my own review: kept the team's simpler 'Match the picture' screen instead of my 'Is this you?' version, so every feature looks and works the same for Alex

## 18. Rubric self-check (Guidebook 3.2, Week 9)

| Criterion (Excellent, A) | Evidence in this file |
|---|---|
| **Use case:** "comprehensively defines all actors, scenarios, pre/post-conditions, and exception flows" | Actors (§3), 2 scenarios (§4), pre- and postconditions plus main, alternate and exception flows for all 5 use cases (§5–9) |
| **Use case:** "user journey is detailed, accurate, and directly usable as a structured AI prompt input" | Journeys for Alex and Mei (§13); every step names its screen (§14); the use case was used as the Figma AI prompt (§17.1 P2) |
| **AI-assisted prototype:** "excellently derived from a well-engineered use case prompt" | The prompt was built from §5–10 (§17.1 P2) |
| **AI-assisted prototype:** "AI output thoroughly evaluated, annotated, and refined" | 8 problems found and fixed (§17.2); notes beside the screens in Figma |
| **AI-assisted prototype:** "user flow is complete, logical, and validated against user needs" | Every flow is mapped to linked screens (§14); 18 walkthrough checks with expected results (§15); usability concerns and limitations (§16) |

Read by me: yes
