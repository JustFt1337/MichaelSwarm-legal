---
title: MichaelSwarm — Privacy Policy (draft)
---

# MichaelSwarm — Privacy Policy (draft)

**Application:** [@MichaelSwarm_game](https://t.me/MichaelSwarm_game)  
**Operator:** Independent developer known as 6ImToGoodForYou7  
**Contact:** tochnonesupersecretnayapochta@gmail.com  
**Draft date:** December 9, 2026

## 1. Purpose and scope
MichaelSwarm is an independent Telegram bot. It allows users to link their own Roblox accounts and view their account information. The operator may use a separate administrative function to process requests to join the operator's Roblox group. The planned profile display will show the linked user’s Roblox username, display name and avatar. In-game statistics from the operator’s own Roblox experience are a future feature, not part of the current release. Before introducing that feature, the operator will update this policy to describe the data, purpose, access and retention, and review applicable platform requirements.

## 2. Information processed
When a user interacts with the bot, Telegram provides account and chat identifiers and the content of commands, messages and button interactions needed to respond. During account linking, Roblox OAuth authorization data, including the authorized user identifier, is processed temporarily. The requested profile scope may return the username, display name, avatar image URL and other basic profile metadata. The current code uses the Roblox identifier; the planned profile display will use the username, display name and avatar without adding them to the persistent account-link database. The persistent account-link database stores the Telegram user ID and Roblox user ID as a pair. OAuth access and refresh tokens are not persistently stored in the reviewed implementation. The bot does not request Roblox passwords, session cookies or two-factor authentication codes.

In the separate administrator-only payment test environment, test invoice identifiers, Telegram user IDs and test transaction information may be processed and stored. This environment does not make real charges or grant Roblox access. The normal bot does not accept payments in the reviewed implementation.

## 3. Purposes and legal basis
Information is processed to provide requested profile and account-linking functions, respond to support requests, prevent unauthorized account linking, and carry out authorized group administration. Where applicable, processing is based on providing the requested service, consent for optional account authorization, legitimate interests in security and abuse prevention, and compliance with legal obligations. Users can decline optional authorization.

The service must not sell Roblox data, use personal information for advertising profiles or AI training, or track players across Roblox experiences. User identifiers must not be made available to unrelated third parties.

## 4. Service providers and transfers
The bot communicates with Roblox and Telegram through their official interfaces and is hosted on Bothost. These services may process information as necessary for their respective roles. Their own policies apply to their independent processing: [Roblox Privacy Policy](https://www.roblox.com/privacy) and [Telegram Privacy Policy](https://telegram.org/privacy). Hosting location and any applicable international transfer safeguards must be confirmed before publication.

## 5. Retention and security
Account-link records persist between bot restarts. The operator must remove records when no longer necessary, when deletion is requested, when the service ends, or when Roblox API access is lost, subject to applicable law. Temporary authorization attempts are designed to expire after ten minutes. Test payment records are separate from the account-link database.

The application uses HTTPS and a short-lived, account-bound authorization flow. Stored user data must be encrypted at rest, with encryption keys held separately, and access restricted to authorized operators. The actual storage encryption, log and backup retention periods, and deletion procedures must be verified before this policy takes effect. Applicable breach notification requirements must be followed.

## 6. User choices and rights
Users may contact the operator to request access, correction, account unlinking or deletion, and may revoke Roblox authorization in their Roblox account settings. Depending on applicable law, users may also have rights to object, restrict processing, obtain a copy of their data, withdraw consent, or complain to a competent data protection authority. The operator must respond to requests within applicable legal deadlines. Revoking authorization alone may not remove an existing stored link; contact the operator for deletion.

## 7. Eligibility
Users must satisfy the applicable age and eligibility requirements of Roblox, Telegram and relevant law. Roblox OAuth requires an eligible account aged 13 or older. Telegram's regional age requirements may be higher.

## 8. Updates and contact
Material changes to this policy must be communicated before the relevant new processing takes place. For privacy, support or deletion requests, email tochnonesupersecretnayapochta@gmail.com.
