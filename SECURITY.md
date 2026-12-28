# Security policy

Please don't report a security problem in a public issue.

## How to report

Open a
[private vulnerability report](https://github.com/paysignal/paysignal/security/advisories/new)
on paysignal/paysignal. Only Codesense can see it. Use it for a problem in
any PaySignal repository. If you're unsure whether something qualifies,
report it privately anyway.

Include what you can of:

- the package and its version: `PaySignal`, `PaySignal.DynamoDb` or
  `@paysignal/ui`
- the payment provider, Paddle or Stripe, and the settings that matter
- what an attacker could do, and what they would need first: a checkout
  they open themselves, a request they send to your app's webhook
  endpoint, access to the admin area, or something else
- the smallest code that shows it

## After you report

- We acknowledge a report within 7 days.
- Within 30 days we tell you what we found: when a fix ships, or why the
  report is out of scope.
- Nothing is disclosed before a fix ships, unless we agree otherwise with
  you.
- With your permission, we credit you in the release notes.

## What's covered

- `PaySignal`, the ASP.NET Core backend: the webhook endpoint and how it
  verifies each event, the signals it raises, the calls it makes to the
  provider, the checkout data it signs, and the admin area
- `PaySignal.DynamoDb`, the admin area's delivery log in DynamoDB
- `@paysignal/ui`, the web components
- The spec, where a backend that follows it would be open to an attack

A report is in scope when it breaks something the docs say PaySignal does,
or runs a script through a value PaySignal shows. For example:

- a webhook event PaySignal accepts as the provider's without the
  provider's valid signature
- `Purchased` raised for a checkout your app didn't sign, or for a price
  the signed checkout didn't buy
- the admin area answering a call its `AllowAccess` gate refused
- `WebhookSecret`, `SecretKey` or `CheckoutSigningKey` in a page PaySignal
  serves, or in PaySignal's own log lines
- a script run through a value PaySignal shows, such as a field of a
  webhook event on the admin page

## Out of scope

What PaySignal leaves to your app:

- what a purchase grants, and who may buy what: your handlers
- the routes your app gives the web components, and checking who is asking
  on them
- who your `AllowAccess` rule lets into the admin area
- HTTPS, CORS, and keeping the secrets out of your files

Also out of scope:

- a script your app's own code lets into its pages, such as XSS in your
  app
- a compromised Paddle or Stripe account
- a problem in Paddle or Stripe themselves: report it to the provider
- features not yet built

## Supported versions

PaySignal is before 1.0. Fixes ship in a new release of the latest minor
version. Older versions are not patched, so upgrade to get a fix.

## Bug bounty

There is no bounty programme. Valid reports are credited in the release
notes.

Reports are read in English.
