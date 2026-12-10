---
title: MichaelSwarm — Privacy Policy (draft)
---

# MichaelSwarm — Privacy Policy (draft)

**Application:** [@MichaelSwarm_game](https://t.me/MichaelSwarm_game)  
**Operator:** Independent developer known as 6ImToGoodForYou7  
**Contact:** tochnonesupersecretnayapochta@gmail.com  
**Revision:** December 11, 2026 · v2.1 draft

This revision describes account linking, profile display, support, Roblox group membership checks and admission to the [MichaelSwarm access-restricted Telegram chat](https://t.me/MichaelSwarm), and separately explains the proposed Stars payment feature. Real sales remain disabled pending platform approval and launch checks. This draft does not authorize or announce the opening of sales.

## 1. Purpose and scope

MichaelSwarm is an independent Telegram bot that allows users to link their own Roblox accounts, view account information and contact support. Authorized administrators may process applications to join the operator's Roblox group. The bot checks current membership in that group to recognize existing game access, prevent unnecessary repeat purchases and determine eligibility to join the access-restricted Telegram chat. These membership and chat checks can operate while Stars sales are disabled. Profile display uses the linked account's public username, display name and avatar where available. In-game statistics and macro statistics remain future features; their data processing will be described before introduction.

## 2. Information processed

- **Telegram interactions:** account and private-chat identifiers, commands, button interactions and message content needed to respond. Ordinary chat history is not stored as a general message archive.
- **Roblox authorization and profile:** temporary OAuth authorization information, the authorized Roblox ID, public username, display name and avatar URL. The account-link database stores the Telegram and Roblox IDs as a pair. OAuth access and refresh tokens are not persistently stored. The bot does not request passwords, session cookies or authentication codes.
- **Roblox group membership and access:** the bot uses the linked Roblox ID to query membership in the operator's configured group through Roblox's official interface. Membership is checked after account linking, when displaying the profile and relevant shop screens, and, if sales are enabled, before invoicing and payment authorization. Existing membership is recognized as access, not as evidence of a Stars payment. An unavailable or inconclusive check does not authorize a purchase.
- **Telegram chat admission:** when a user requests to join the configured MichaelSwarm chat, Telegram provides the applicant's user ID, chat ID and other join-request information. The bot uses the applicant's Telegram ID, current linked Roblox ID, current group membership and, where available, relevant refund status to decide whether to approve the request. The bot sends Telegram the chat ID and applicant's Telegram ID when approving a request. Unlinked applicants, non-members, accounts requiring refund review and inconclusive checks are left pending for possible manual review rather than automatically rejected. The bot does not archive chat conversations or create a separate database of join requests. Telegram independently processes and retains chat membership and requests.
- **Support:** when users explicitly submit a ticket or reply to a support prompt, the bot stores the ticket number, Telegram ID of its owner, message text or caption, sender role, timestamps and status. For photos and documents, it stores the Telegram file identifier, type and size. The application does not download the file contents to Bothost; Telegram stores and resends them when an authorized person opens the attachment. Administrators may read and answer tickets. Do not send confidential information or unrelated third-party personal data.
- **Test payments:** the separate administrator-only Telegram test environment stores test invoice and confirmation identifiers, the Telegram ID, amount and currency, and expiry information. These tests do not charge real Stars or grant Roblox access.
- **Future real payments, only if launched:** a Stars order will contain the Telegram ID and the original linked Roblox ID, a random order number, amount and currency (XTR), checkout and transaction identifiers, creation and activity timestamps, and payment, fulfilment and refund status. Telegram processes the payment. The bot does not collect card numbers or banking credentials. The account ID recorded at purchase is used to check and accept the matching Roblox group application; changing the linked account later does not change that order's recipient.

## 3. Purposes and legal basis

The operator processes information to provide the requested bot features, verify account ownership, display profiles, administer group applications, recognize existing game access, prevent unnecessary purchases, administer admission to the access-restricted Telegram chat, respond to support requests and prevent abuse or unauthorized access. If real sales are launched, processing also serves order formation, payment verification, fulfilment, dispute resolution, refunds and required accounting.

Where the GDPR or comparable law applies, processing necessary to provide requested contractual services relies on performance of a contract or steps requested before contracting; optional processing based on consent relies on freely given consent; proportionate security and fraud-prevention processing may rely on legitimate interests; mandatory records rely on applicable legal obligations. Optional Roblox authorization may be declined or revoked. Revocation does not affect the lawfulness of processing before withdrawal.

The operator does not sell personal information, use Roblox data for advertising profiles or AI training, or track players across Roblox experiences. The bot does not require users to submit private messages unrelated to the requested service.

## 4. Recipients, providers and transfers

Telegram processes bot communications, message content, attachment storage, chat join requests and membership, and, if enabled, Stars payments. Roblox processes authorization, public profile requests, group membership checks and group applications through its official interfaces. Telegram chat administrators may review pending requests and manage membership. Other chat participants may see a member's Telegram profile and messages according to Telegram's settings and the chat's configuration; the bot does not publish linked Roblox IDs or payment details to the chat. Bothost hosts the application and its active databases. The operator and authorized service personnel may access information only as necessary to perform their duties. The support email provider processes messages sent by email. Information may also be disclosed where required by law.

The providers' own handling is subject to their applicable policies, including [Telegram Privacy Policy](https://telegram.org/privacy) and [Roblox Privacy Policy](https://www.roblox.com/privacy). These services may process data in other countries. The operator must confirm hosting locations, relevant processor arrangements and any required international-transfer safeguards before finalizing this notice; details may be requested using the contact above.

## 5. Retention and security

The following describes the current code and proposed payment processing. The actual hosting and backup configuration requires operator verification.

| Data | Retention and handling |
| --- | --- |
| Telegram and Roblox account-link IDs | Until unlinking, deletion or 180 days without profile activity, whichever occurs first. Profile activity renews the period no more than once per day. |
| Public Roblox profile data and avatar URL | In memory for five minutes by default (configurable from 15 to 900 seconds; incomplete results may expire sooner). Telegram may retain displayed profiles, previews and images separately. |
| OAuth authorization attempts and action confirmations | In memory for up to ten minutes for authorization and five minutes for menu confirmations. OAuth tokens are processed temporarily and not persistently stored. |
| Support tickets and attachment references | 30 days from the last recorded activity, or earlier deletion of the ticket or personal data. Expired tickets are unavailable through the bot. Active database cleanup runs approximately once per minute while the bot is operating. |
| Roblox group membership checks and Telegram join-request processing | Processed transiently when checking access or handling a request. No separate persistent membership-check or join-request history is maintained by the bot. Existing account-link and payment records remain subject to their own retention periods. Telegram and Roblox retain their own membership and request records separately. |
| Pending support input | In memory for up to five minutes; only an explicitly submitted reply is stored. |
| Test payments | Up to seven days after the 15-minute test invoice expires, or earlier deletion. |
| Future real payments: unpaid and unauthorized invoices | Expire after 15 minutes; removed during cleanup, or earlier on account unlinking or deletion. |
| Future real payments: authorized or confirmed orders, fulfilment and refund records | The current implementation has no automatic deletion period for these records. Before launch the operator must establish and implement justified retention and archiving criteria for outstanding orders, access entitlements, disputes, refunds and applicable accounting obligations. The final retention schedule must be published before real sales begin. |
| Logs, email support and backups | The application is designed not to write message content or credentials to its own logs. Hosting logs, email correspondence and backup retention are not yet verified. Seven days is a proposed target for operator-managed backups, not a confirmed provider guarantee. |

Persistent account links, support messages and attachment references, and payment records are encrypted at record level using AES-256-GCM, with separate cryptographic domains and keyed indexes. This is not end-to-end encryption or encryption of every database byte. Some technical metadata (such as record count, size, opaque indexes, status and timestamps) remains visible. The encryption key is managed separately from the database. The application uses HTTPS, scoped authorization and access checks. The operator must verify deployment configuration, access controls, logging, backups and recovery procedures. No security method guarantees absolute protection.

## 6. User choices and rights

Use the profile settings or /my_data to view information about stored data, and /delete_my_data to request deletion. You can unlink Roblox, delete individual support tickets or contact the operator for access, correction, a copy of your data or other requests. Revoking Roblox authorization and removing a local account link are separate actions; neither automatically removes Roblox group membership or existing Telegram chat membership. Leaving the Roblox group, unlinking an account or receiving a refund does not currently trigger automatic removal from the Telegram chat. Users may leave the chat through Telegram or contact its administrators. Requests already pending in Telegram may require manual review or resubmission after account linking or a temporary service failure.

Deleting data removes applicable records from the active bot database. It does not erase copies already held by Telegram, Roblox, email services, hosting backups or recipients. Support participants can save messages and attachments or take screenshots. Future authorized and confirmed payment records are not automatically deleted by /delete_my_data because they may be required to complete the transaction, resolve disputes or comply with legal obligations. The operator must assess individual deletion requests and remove information no longer needed, subject to lawful exceptions.

Where applicable, you may request access, rectification, erasure, restriction or portability, object to processing, withdraw consent, and lodge a complaint with a competent data protection authority. The operator will handle requests within applicable legal time limits. Account linking, access verification, chat admission and payment verification use automated checks of identifiers, group membership and, where applicable, transaction status. Applicants whose access cannot be confirmed remain pending and may request human review through support. Users can also ask the operator to correct an erroneous access decision. The bot does not use this information for advertising profiling.

## 7. Eligibility

Users must meet the applicable eligibility and age rules of Roblox, Telegram and local law. Roblox OAuth requires an eligible account; Telegram's regional age requirements may be higher. If consent from a parent or guardian is legally required, it must be obtained before the relevant processing or purchase. The bot does not collect date of birth for age verification.

## 8. Updates and contact

Material changes must be communicated before the relevant new processing begins. For privacy, support, deletion or payment-related questions, use the bot's Help section (including /paysupport for payment issues) or email tochnonesupersecretnayapochta@gmail.com.

**Operator review before final publication:** confirm the operator's legally required identity and contact information, applicable jurisdiction, hosting/transfer safeguards, and actual log, email and backup retention. The real-payment retention schedule and platform permission must be resolved before opening sales.
