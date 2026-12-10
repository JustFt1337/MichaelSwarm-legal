---
title: MichaelSwarm — Privacy Policy (draft)
---

# MichaelSwarm — Privacy Policy (draft)

**Application:** [@MichaelSwarm_game](https://t.me/MichaelSwarm_game)  
**Operator:** Independent developer known as 6ImToGoodForYou7  
**Contact:** tochnonesupersecretnayapochta@gmail.com  
**Revision:** December 10, 2026 · v2.0 draft

This revision describes account linking, profile display and support, and separately explains the proposed Stars payment feature. Real sales remain disabled pending platform approval and launch checks. This draft does not authorize or announce the opening of sales.

## 1. Purpose and scope

MichaelSwarm is an independent Telegram bot that allows users to link their own Roblox accounts, view account information and contact support. Authorized administrators may process applications to join the operator's Roblox group. Profile display uses the linked account's public username, display name and avatar where available. In-game statistics and macro statistics remain future features; their data processing will be described before introduction.

## 2. Information processed

- **Telegram interactions:** account and private-chat identifiers, commands, button interactions and message content needed to respond. Ordinary chat history is not stored as a general message archive.
- **Roblox authorization and profile:** temporary OAuth authorization information, the authorized Roblox ID, public username, display name and avatar URL. The account-link database stores the Telegram and Roblox IDs as a pair. OAuth access and refresh tokens are not persistently stored. The bot does not request passwords, session cookies or authentication codes.
- **Support:** when users explicitly submit a ticket or reply to a support prompt, the bot stores the ticket number, Telegram ID of its owner, message text or caption, sender role, timestamps and status. For photos and documents, it stores the Telegram file identifier, type and size. The application does not download the file contents to Bothost; Telegram stores and resends them when an authorized person opens the attachment. Administrators may read and answer tickets. Do not send confidential information or unrelated third-party personal data.
- **Test payments:** the separate administrator-only Telegram test environment stores test invoice and confirmation identifiers, the Telegram ID, amount and currency, and expiry information. These tests do not charge real Stars or grant Roblox access.
- **Future real payments, only if launched:** a Stars order will contain the Telegram ID and the original linked Roblox ID, a random order number, amount and currency (XTR), checkout and transaction identifiers, creation and activity timestamps, and payment, fulfilment and refund status. Telegram processes the payment. The bot does not collect card numbers or banking credentials. The account ID recorded at purchase is used to check and accept the matching Roblox group application; changing the linked account later does not change that order's recipient.

## 3. Purposes and legal basis

The operator processes information to provide the requested bot features, verify account ownership, display profiles, administer group applications, respond to support requests and prevent abuse or unauthorized access. If real sales are launched, processing also serves order formation, payment verification, fulfilment, dispute resolution, refunds and required accounting.

Where the GDPR or comparable law applies, processing necessary to provide requested contractual services relies on performance of a contract or steps requested before contracting; optional processing based on consent relies on freely given consent; proportionate security and fraud-prevention processing may rely on legitimate interests; mandatory records rely on applicable legal obligations. Optional Roblox authorization may be declined or revoked. Revocation does not affect the lawfulness of processing before withdrawal.

The operator does not sell personal information, use Roblox data for advertising profiles or AI training, or track players across Roblox experiences. The bot does not require users to submit private messages unrelated to the requested service.

## 4. Recipients, providers and transfers

Telegram processes bot communications, message content, attachment storage and, if enabled, Stars payments. Roblox processes authorization, public profile requests and group applications through its official interfaces. Bothost hosts the application and its active databases. The operator and authorized service personnel may access information only as necessary to perform their duties. The support email provider processes messages sent by email. Information may also be disclosed where required by law.

The providers' own handling is subject to their applicable policies, including [Telegram Privacy Policy](https://telegram.org/privacy) and [Roblox Privacy Policy](https://www.roblox.com/privacy). These services may process data in other countries. The operator must confirm hosting locations, relevant processor arrangements and any required international-transfer safeguards before finalizing this notice; details may be requested using the contact above.

## 5. Retention and security

The following describes the current code and proposed payment processing. The actual hosting and backup configuration requires operator verification.

| Data | Retention and handling |
| --- | --- |
| Telegram and Roblox account-link IDs | Until unlinking, deletion or 180 days without profile activity, whichever occurs first. Profile activity renews the period no more than once per day. |
| Public Roblox profile data and avatar URL | In memory for five minutes by default (configurable from 15 to 900 seconds; incomplete results may expire sooner). Telegram may retain displayed profiles, previews and images separately. |
| OAuth authorization attempts and action confirmations | In memory for up to ten minutes for authorization and five minutes for menu confirmations. OAuth tokens are processed temporarily and not persistently stored. |
| Support tickets and attachment references | 30 days from the last recorded activity, or earlier deletion of the ticket or personal data. Expired tickets are unavailable through the bot. Active database cleanup runs approximately once per minute while the bot is operating. |
| Pending support input | In memory for up to five minutes; only an explicitly submitted reply is stored. |
| Test payments | Up to seven days after the 15-minute test invoice expires, or earlier deletion. |
| Future real payments: unpaid and unauthorized invoices | Expire after 15 minutes; removed during cleanup, or earlier on account unlinking or deletion. |
| Future real payments: authorized or confirmed orders, fulfilment and refund records | The current implementation has no automatic deletion period for these records. Before launch the operator must establish and implement justified retention and archiving criteria for outstanding orders, access entitlements, disputes, refunds and applicable accounting obligations. The final retention schedule must be published before real sales begin. |
| Logs, email support and backups | The application is designed not to write message content or credentials to its own logs. Hosting logs, email correspondence and backup retention are not yet verified. Seven days is a proposed target for operator-managed backups, not a confirmed provider guarantee. |

Persistent account links, support messages and attachment references, and payment records are encrypted at record level using AES-256-GCM, with separate cryptographic domains and keyed indexes. This is not end-to-end encryption or encryption of every database byte. Some technical metadata (such as record count, size, opaque indexes, status and timestamps) remains visible. The encryption key is managed separately from the database. The application uses HTTPS, scoped authorization and access checks. The operator must verify deployment configuration, access controls, logging, backups and recovery procedures. No security method guarantees absolute protection.

## 6. User choices and rights

Use the profile settings or /my_data to view information about stored data, and /delete_my_data to request deletion. You can unlink Roblox, delete individual support tickets or contact the operator for access, correction, a copy of your data or other requests. Revoking Roblox authorization and removing a local account link are separate actions; neither automatically removes Roblox group membership.

Deleting data removes applicable records from the active bot database. It does not erase copies already held by Telegram, Roblox, email services, hosting backups or recipients. Support participants can save messages and attachments or take screenshots. Future authorized and confirmed payment records are not automatically deleted by /delete_my_data because they may be required to complete the transaction, resolve disputes or comply with legal obligations. The operator must assess individual deletion requests and remove information no longer needed, subject to lawful exceptions.

Where applicable, you may request access, rectification, erasure, restriction or portability, object to processing, withdraw consent, and lodge a complaint with a competent data protection authority. The operator will handle requests within applicable legal time limits. Account linking and payment verification use automated checks of identifiers and transaction status; users can request human review through support. The bot does not use this information for advertising profiling.

## 7. Eligibility

Users must meet the applicable eligibility and age rules of Roblox, Telegram and local law. Roblox OAuth requires an eligible account; Telegram's regional age requirements may be higher. If consent from a parent or guardian is legally required, it must be obtained before the relevant processing or purchase. The bot does not collect date of birth for age verification.

## 8. Updates and contact

Material changes must be communicated before the relevant new processing begins. For privacy, support, deletion or payment-related questions, use the bot's Help section (including /paysupport for payment issues) or email tochnonesupersecretnayapochta@gmail.com.

**Operator review before final publication:** confirm the operator's legally required identity and contact information, applicable jurisdiction, hosting/transfer safeguards, and actual log, email and backup retention. The real-payment retention schedule and platform permission must be resolved before opening sales.
