# Postmark's rules for non-transactional email

Research for [#4](https://github.com/Kushikime/cohort-005-project/issues/4), part of the map in [#3](https://github.com/Kushikime/cohort-005-project/issues/3). Sources read on 2026-12-27. Text marked **Inference** is our reading, not something a source states.

## Answer

- **Stream:** send Nudges on a separate Broadcast stream. Postmark never names re-engagement email, and one of its definitions could cover it as transactional, but the rest of its guidance points to Broadcast.
- **Consent is the largest gap.** Postmark requires Broadcast recipients to have explicitly opted in to that kind of message. Being a customer, or accepting terms of service, does not count.
- **Unsubscribe:** Broadcast mail must have a visible link plus one-click headers. Postmark adds both by default. Using our own instead needs approval from Postmark support.
- **Suppressions are per stream**, so an unsubscribe or spam complaint on a Nudge stream does not block refund emails. On today's shared `outbound` stream it would.
- **A separate stream does not fully isolate refund email.** It separates IPs and suppressions, but Gmail still counts volume per primary domain. Postmark also recommends a separate subdomain.

## 1. Which stream

Postmark's sources, from least to most in favour of Broadcast:

| Source | What it says |
| --- | --- |
| [Message Streams page](https://postmarkapp.com/message-streams) | Transactional mail goes to one recipient and is triggered by "something a user does (or doesn't do)". Broadcast is sent by "you, on your schedule"; examples include daily digests. |
| [Streams how-to](https://postmarkapp.com/support/article/how-to-create-and-send-through-message-streams) | Transactional is "one-to-one emails triggered by a user action (password resets, receipts, shipping updates)". |
| [Bulk email article](https://postmarkapp.com/support/article/can-i-send-bulk-emails) | For transactional mail, "the user expects to receive the message". |
| [ActiveCampaign overview](https://postmarkapp.com/support/article/coming-from-activecampaign-start-here-postmark-overview) | Lists "Session reminders" as a Broadcast example. |
| [Streams Q&A](https://postmarkapp.com/blog/postmark-office-hours) | Bulk mail on a Transactional stream can harm Postmark's transactional IPs; asks senders not to do it. |

**Inference:** "doesn't do" is the only wording that would let a Nudge be transactional. A scheduled job sending near-identical, unrequested, non-urgent mail to every Idle Student matches Broadcast on every other test. Postmark support will rule on a specific case if asked ([Q&A](https://postmarkapp.com/blog/postmark-office-hours)).

Setup facts:

- The stream must be named on each send. Without `MessageStream`, Postmark uses the default Transactional stream ([how-to](https://postmarkapp.com/support/article/how-to-create-and-send-through-message-streams)).
- Broadcast has no extra fee; messages count towards the plan's monthly limit ([Message Streams page](https://postmarkapp.com/message-streams)).
- That page's FAQ tells customers new to Postmark to "request approval" before sending Broadcast mail ([source](https://postmarkapp.com/message-streams)).

## 2. Consent and complaint limits

- Recipients must have "explicitly opted-in for that specific message(s)", by an action such as ticking a box. "General customer/contact lists" and terms-of-service acceptance are excluded ([Q&A, updated October 2025](https://postmarkapp.com/blog/postmark-office-hours)).
- Postmark's [stream quiz](https://form.typeform.com/to/MWIUFyBX), linked from its [bulk email article](https://postmarkapp.com/support/article/can-i-send-bulk-emails), tells senders whose recipients are not expecting the message that Postmark "is not a good fit".
- Google also says to make sure recipients opt in, and advises against forms that are checked by default ([sender guidelines](https://support.google.com/a/answer/81126)).
- Do not send to people you have not been in touch with in the last 3 months. This includes people who signed up long ago and never heard from you ([Broadcast guide](https://postmarkapp.com/guides/best-practices-for-broadcast-sending)).
- Keep spam complaints under 0.1% and bounces under 10%. Beyond that Postmark reserves the right to cancel the account ([terms](https://postmarkapp.com/terms-of-service)).
- Repeatedly mailing unengaged recipients harms sender reputation; Postmark says to weed them out ([Broadcast guide](https://postmarkapp.com/guides/best-practices-for-broadcast-sending)).

**In our code:** the signup form has no opt-in for this kind of email, and we found no consent wording in `app/`.

## 3. Unsubscribe mechanism

| | Postmark-managed (default) | Self-managed ("Custom") |
| --- | --- | --- |
| Availability | Every Broadcast stream | [Needs support approval](https://postmarkapp.com/support/article/managing-your-own-unsubscribe-process) |
| Body link | [Added automatically](https://postmarkapp.com/support/article/1208-how-to-add-an-unsubscribe-link), or placed with `{{{ pm:unsubscribe }}}` | We add it to every message |
| One-click headers | [Added automatically; not editable](https://postmarkapp.com/support/article/1299-how-to-include-a-list-unsubscribe-header) | We add them through the API's `Headers` array |
| Where the opt-out lives | The stream's suppression list | Our database; we must stop sending |
| Landing page | Postmark's, with a re-subscribe option. [No custom page](https://postmarkapp.com/migration-guides/sendgrid) | Ours |
| Keeping Settings in sync | Needs a webhook or the Suppressions API | Already in our database |

Postmark recommends the managed option ([source](https://postmarkapp.com/support/article/1299-how-to-include-a-list-unsubscribe-header)). **Inference:** either option can meet the decision that one-click unsubscribe works without login.

## 4. Suppressions

- An address is suppressed after a hard bounce, spam complaint, unsubscribe or manual addition ([webhook docs](https://postmarkapp.com/developer/webhooks/subscription-change-webhook)).
- Suppression is per stream. Someone who unsubscribes from Broadcast can still get transactional mail ([SendGrid migration guide](https://postmarkapp.com/migration-guides/sendgrid)).
- Sending to a suppressed address returns HTTP 422 with error code 406 ([API overview](https://postmarkapp.com/developer/api/overview)).
- The Subscription Change webhook reports each addition and removal. An unsubscribe arrives as `SuppressionReason: "ManualSuppression"` with `Origin: "Recipient"`; the payload includes `MessageStream` ([webhook docs](https://postmarkapp.com/developer/webhooks/subscription-change-webhook), [API example](https://postmarkapp.com/developer/api/suppressions-api)).
- Hard bounces and unsubscribes can be cleared through the API ([reactivation article](https://postmarkapp.com/support/article/903-an-address-has-been-marked-as-inactive-how-can-i-reactivate-it)). Spam complaints cannot ([Suppressions API](https://postmarkapp.com/developer/api/suppressions-api)); support can do it with evidence that the recipient asked ([complaints article](https://postmarkapp.com/support/article/1157-how-to-fix-spam-complaints)). One [older-style article](https://postmarkapp.com/support/article/what-are-bounces-and-spam-complaints) says complaints can never be reactivated, so Postmark's docs conflict here.

## 5. Effect on refund emails

- **Same stream (today's setup):** a Student who marks a Nudge as spam is suppressed on `outbound`, so their refund emails are refused too.
- **How that would fail:** `sendEmail` throws on any non-2xx response. Both refund routes call it after the refund change has succeeded, so the change stands, the email is lost and the user sees an error.
- **Separate Broadcast stream:** Postmark uses separate IP ranges for the two types ([bulk email article](https://postmarkapp.com/support/article/can-i-send-bulk-emails)) and separate suppression lists.
- **What is still shared:** the domain. Google says high spam rates hurt delivery "for any message type that you send" ([FAQ](https://support.google.com/a/answer/14229414)).
- **Further separation:** Postmark recommends a Broadcast subdomain, with its own DKIM, Return-Path and DMARC records ([Broadcast guide](https://postmarkapp.com/guides/best-practices-for-broadcast-sending)). Google recommends one From address per message category ([guidelines](https://support.google.com/a/answer/81126)). Today everything comes from `hello@cadence.dev`.

## 6. Gmail and Yahoo

| | Gmail | Yahoo |
| --- | --- | --- |
| Who must comply | Senders of about 5,000+ messages a day to personal Gmail accounts, counted across the primary domain and its subdomains. [The status is permanent](https://support.google.com/a/answer/14229414). | "Bulk" senders; Yahoo [will not give a number](https://senders.yahooinc.com/faqs/) |
| What needs one-click | [Marketing and promotional mail, not transactional](https://support.google.com/a/answer/14229414) | [Same](https://senders.yahooinc.com/faqs/) |
| Method | RFC 8058 headers. [`mailto:` does not qualify](https://support.google.com/a/answer/14229414). | RFC 8058 "highly recommended"; [`mailto:` accepted](https://senders.yahooinc.com/best-practices/) |
| Body link | [Also required](https://support.google.com/a/answer/81126); may go to a preferences page | [Also required](https://senders.yahooinc.com/best-practices/); may go to a preferences page |
| Deadline to honour | [48 hours](https://support.google.com/a/answer/14229414) | [2 days](https://senders.yahooinc.com/best-practices/) |
| Spam rate | [Below 0.1%; never 0.3%](https://support.google.com/a/answer/14229414) | [Below 0.3%](https://senders.yahooinc.com/best-practices/) |

Postmark's Broadcast rules apply at any volume, so being under Gmail's threshold does not remove the unsubscribe requirement.

If we manage unsubscribes ourselves, each Nudge needs:

```
List-Unsubscribe: <https://…/unsubscribe/{opaque-token}>
List-Unsubscribe-Post: List-Unsubscribe=One-Click
```

[RFC 8058](https://www.rfc-editor.org/rfc/rfc8058.txt) also requires that:

- the URL is HTTPS and identifies the recipient and the list, ideally with a hard-to-forge token;
- the endpoint works from a POST with no cookies or login, and does not redirect;
- a valid DKIM signature covers both headers.

Postmark's description of the header method unsubscribes on POST only, so that a crawler's GET does nothing ([source](https://postmarkapp.com/support/article/1299-how-to-include-a-list-unsubscribe-header)). **Inference:** the visible body link opens with a GET, so a self-managed design must handle link scanners separately.

## 7. US law (brief)

The [FTC's CAN-SPAM guide](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business) requires commercial email to include a postal address, and opt-outs to be honoured within 10 business days. A menu of message types is allowed only if it includes an option to stop all marketing. Postmark's terms require compliance with this law. Whether a Nudge is legally "commercial" is a question for a lawyer, as are the rules outside the US.

## What this means for open tickets

These are constraints, not decisions.

**[#9](https://github.com/Kushikime/cohort-005-project/issues/9), frequency and stopping point**
- No source sets a maximum frequency.
- Postmark's 3-month rule is about time since last contact, so it does not set an end date for ongoing Nudges. It does bear on the first run, which would reach Students who have been silent for longer.
- At a 0.1% limit, one complaint uses up the allowance for 1,000 emails.
- Yahoo says to match the frequency people signed up for ([best practices](https://senders.yahooinc.com/best-practices/)).

**[#10](https://github.com/Kushikime/cohort-005-project/issues/10), opt-out scope**
- Postmark's suppression covers one email stream. It knows nothing about push.
- Google allows one-click to remove someone from only the list the message belongs to ([FAQ](https://support.google.com/a/answer/14229414)), so neither scope is ruled out by Gmail.
- With Postmark-managed unsubscribes, a Settings toggle must read and write Postmark's suppression state. A Student who complained cannot be turned back on from Settings.

## Not verified

- Whether Postmark would class these Nudges as Broadcast, or accept an opt-in given at signup. Only its support team can confirm.
- Whether Postmark's DKIM signature covers `List-Unsubscribe` headers that we supply ourselves.
- The state of the Cadence Postmark account: approval, existing streams, and DKIM, Return-Path and DMARC records.
- The exact FTC wording. It was read through a summarising fetch tool, so check the original before relying on specifics.
