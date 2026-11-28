# Privacy Policy

**Bot name:** 大福#1811 (Discord ID: 820960088629444609)

**Effective date:** November 29, 2026

**Last updated:** November 29, 2026

**Contact:** iza\_34 (Discord)

## 1. Introduction

This Privacy Policy explains what information 大福#1811 (Discord ID: 820960088629444609) ("the Bot", "we", "us") collects, how it is used, how long it is kept, and what choices you have. The Bot connects chat between Discord servers ("guilds") by relaying messages through webhooks. By using the Bot, or by being a member of a server where the Bot is installed and a cross-guild chat link is active, you acknowledge this policy.

The Bot is not affiliated with or endorsed by Discord Inc. Your use of Discord remains subject to [Discord's Terms of Service](https://discord.com/terms) and [Privacy Policy](https://discord.com/privacy).

## 2. What the Bot Does

The Bot links a main channel in one server with one or more sub channels in other servers. When a link is active, the Bot:

- Transfers (relays) chat messages between linked channels via webhooks.
- Relays replies so that reply context is preserved across servers.
- Mirrors emoji reactions added to a message onto the corresponding message in the linked servers.
- Mirrors pinned messages.
- Removes the relayed copies in other servers when the original (main or sub) message is deleted.

The Bot is a **private bot**. It can only be added to a server by invitation, and the functions described in this policy have been communicated to the owner of every server that invited it.

Each cross-guild link is **unique to the servers involved and is created manually**. The Bot never links channels automatically, and it does not relay messages from any channel that has not been set up this way.

## 3. Discord Privileged Intents We Use

The Bot requests the following privileged gateway intents from Discord, and uses them only for the purposes described below.

### 3.1 Message Content Intent

Required so the Bot can read the text of messages posted in linked channels and relay that text to the other linked channels. Without it, the Bot cannot copy or reply to messages. The Bot only processes messages posted in channels that have been explicitly linked by a server administrator. Messages in all other channels are not stored or relayed.

### 3.2 Server Members Intent

Required so the Bot can identify the author of a message and resolve member information (such as the member's display name or server nickname and avatar) so the relayed webhook message can be shown with the correct sender identity in the receiving server. This information is used in real time to display the message and is not used for profiling, analytics, or any other purpose.

## 4. Information We Collect and Store

We only store the minimum data needed to keep relayed messages synchronized. The data stored is limited to:

| Data | Purpose |
| --- | --- |
| **Message content** (chat text) | To relay messages to linked servers and keep relayed copies consistent. |
| **Message ID** | To map an original message to its relayed copies, so replies, pins, reactions and deletions can be matched correctly. |
| **Author ID** (Discord user ID) | To associate a message with its sender, and to attribute the relayed message correctly. |
| **Emoji ID** | To record which emoji were added to a message, so reactions can be displayed on the relayed copies and removed when needed. |

**We do not collect or store:** email addresses, IP addresses, passwords, payment information, direct messages, voice or video data, location data, your friend lists, or any data from channels that are not linked to the Bot.

## 5. Information Processed but Not Stored

To display relayed messages correctly, the Bot may temporarily process information such as your display name, server nickname, and avatar. This information is passed to Discord through webhooks at the time of relaying and is **not saved** in the Bot's storage.

Relayed messages are posted by webhooks into other servers. Once a message is posted there, it is hosted by Discord and visible to members of those servers, in the same way as any other message. Please be aware of this before posting in a linked channel.

## 6. How We Use the Information

The stored information is used **only** to operate the features described in Section 2, specifically:

- Relaying messages and replies between linked channels.
- Mirroring reactions and pins.
- Deleting relayed copies when the source message is deleted.

We do **not** use your data for advertising, marketing, profiling, analytics, training machine-learning models, or any purpose unrelated to the Bot's functionality. We do **not** sell, rent, or trade your data.

## 7. Data Retention

The Bot keeps a **maximum of 100 messages** in its save files at any time.

- When the limit is reached, the oldest saved message record is automatically removed to make room for the new one.
- Once a message record has been removed from the save files, the Bot no longer has any link to it. As a result, that message **can no longer be edited, reacted to, pinned, or deleted through the Bot's synchronization** (the relayed copies remain as ordinary messages in each server and must be managed manually by server staff or the author).
- Stored records are also removed when the original message or its relayed copy is deleted, as part of the deletion-sync feature.
- If the Bot is removed from a server, or a link is removed, no new data is collected from that server. The Bot has no automatic removal function, because every cross-guild link is created and linked manually. Records already saved for that server are therefore deleted only once the removed server informs us and asks for removal (see Section 14). Until then, they remain subject to the 100-message limit and are overwritten as newer messages are saved.

## 8. Data Sharing and Disclosure

We do not share stored data with third parties. The only disclosures that occur are inherent to the Bot's function:

- **Other linked servers:** Message content you post in a linked channel is relayed to every channel linked to it, and will be visible to members of those servers.
- **Discord:** The Bot communicates with Discord's API and webhooks to read and post messages. Discord's own privacy policy applies to this processing.
- **Storage:** The Bot's save files are stored on a server operated by the Bot's operator. For security reasons, the hosting location is not disclosed.
- **Legal requirements:** We may disclose information if required by law or a valid legal process.

## 9. Data Security

We take reasonable measures to protect stored data, including limiting storage to a small set of fields, keeping the retention window very short (100 messages), encrypting the save files at rest using AES-based symmetric encryption with the encryption key stored separately from the data, and restricting access to the save files to the Bot's operator. However, no method of storage or transmission is completely secure, and we cannot guarantee absolute security.

## 10. Your Rights and Choices

Depending on where you live, you may have rights over your personal data, such as the right to access, correct, or delete it. Because the Bot stores only a small, rolling set of records, most data is removed automatically. You can:

- **Request deletion:** Contact us (see Section 14) with your Discord user ID and we will remove any records associated with you.
- **Delete your messages:** Deleting your original message will also remove its relayed copies in linked servers, as long as the message is still within the Bot's 100-message window.
- **Opt out:** Do not post in linked channels, or ask a server administrator to unlink the channel or remove the Bot.
- **Revoke the Bot's access:** Server administrators may remove the Bot from their server at any time.

If you are in the EEA, UK, or similar jurisdictions, the legal basis for our processing is our legitimate interest in providing the cross-server chat functionality you have chosen to participate in. You may object to this processing by contacting us.

## 11. Server Administrators' Responsibilities

Administrators who link a channel to the Bot are responsible for informing their members that messages in that channel are relayed to other servers, and for ensuring they have the right to enable such a link in their community.

## 12. Children's Privacy

The Bot is intended for users who meet Discord's minimum age requirement (13 years old, or the higher age required in your country). We do not knowingly collect data from children below that age. If you believe such data has been collected, please contact us and we will delete it.

## 13. Changes to This Policy

We may update this Privacy Policy from time to time. The "Last updated" date at the top will reflect any changes. Continued use of the Bot after an update means you accept the revised policy. Significant changes may be communicated to the owners of the servers that use the Bot.

## 14. Contact Us

If you have questions, concerns, or data requests, contact us at:

- **Discord:** iza\_34
- **Bot:** 大福#1811 (ID: 820960088629444609)
