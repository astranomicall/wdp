# Feature 3 – Use Case: Add a Trusted Supporter

**Feature:** Profile, Support Preferences and Consent
**Screens:** D3–D10 (My supporters → Invite a supporter → What can Mei receive? → Invite sent → Mei / Accept invite → Supporter settings → Remove supporter)

## Actors

- **Alex**: the main actor (the user).
- **Mei**: the supporter Alex invites.
- **Consent Manager**: the part of the system that decides what Mei is allowed to receive.

## Privacy rule

Mei can never see Alex's chats or drafts. Alex can't turn this off.

## Use Case

Alex opens **My stuff**, goes to **My supporters** and taps **"Add a supporter"**. He enters Mei's name and phone or email, picks how he knows her (Friend) and taps **Next**.

He then chooses what Mei can receive. Both options start off:

- his help requests
- a note when he saves a risky check (the note never includes the message text)

He taps **Send invite**.

Nothing is shared until Mei accepts. Until then she shows as waiting and gets nothing. Mei sees what Alex chose to share and taps **Accept** or **Not now**. Once she accepts, she shows as **Active**, and Alex can change what she receives at any time.

## Alternate flow: Remove supporter

If Alex removes Mei, she gets nothing from then on, and his drafts stay private and aren't deleted. If he had a help request ready for Mei, it isn't sent. The draft is kept so he can choose someone else to send it to.

## Short version

> Alex taps "Add a supporter", enters Mei's details and chooses what she can receive. Everything starts off. Nothing is shared until Mei accepts, and he can change or remove her access at any time. Removing her doesn't delete his drafts.
