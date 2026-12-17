# krkpay/.github

KRKPay's GitHub organization profile. `profile/README.md` is shown to everyone at github.com/krkpay, so this repository is public and everything in it is published.

## Layout

| Path | Role |
|---|---|
| `profile/README.md` | The organization profile |
| `profile/krkpay-lockup-on-light.svg`, `profile/krkpay-lockup-on-dark.svg` | The lockups the profile shows, copied from the brand repo by its sync script. Never edit them here. |
| `README.md` | What this repository is |

## Rules for this repo

- **Say only what is public.** Everything in the profile must already be true and published on krkpay.xyz: what is built, what is planned (as the docs mark it), the contact addresses and the legal pages. Check each claim against the live docs before changing it.
- **Link only to public places:** krkpay.xyz and its pages, and public repositories of this organization. Never link or name a private repository.
- **The sandbox status line** ("The sandbox is open. Live payments aren't available yet.") changes the day live payments open, together with the docs.
- The logo goes in a `<picture>` with the dark lockup for `prefers-color-scheme: dark` and the light one otherwise, as the brand guidelines require. Mint is never used for text or links.

## Definition of done

- Every link in `profile/README.md` answers 200.
- Nothing in it names a customer, partner, person or private repository, and it has no local machine paths.
- After a push, look at github.com/krkpay signed out, in light and dark: the logo shows in each, and nothing renders as raw HTML.

<!-- krkpay-rules:start -->
## KRKPay rules

These apply to every public KRKPay repository. They're maintained centrally and copied here, so change them at the source rather than in this file.

- **This repository is, or will be, public.** Write code, comments, docs, commit messages and PR text as if a customer will read them.
- **Describe KRKPay in its own terms.** Don't name other payment or fraud companies, compare KRKPay to them, or describe it as modeled on them. Don't reuse another product's distinctive feature names or API conventions.
- **Nothing private.** Don't include customer, prospect or partner names, unannounced plans or negotiations, people's names, links to private repositories, or local machine paths.
- **Money:** amounts are decimal types (`Decimal`, `BigDecimal`, decimal strings in JSON), never binary floating point.
- **Card data never touches KRKPay code.** Card entry happens in the processor's hosted page or SDK. KRKPay code keeps only processor tokens and masked display data.
- **A client-side result is never payment confirmation.** Redirects, closed sheets and SDK callbacks are UI signals. Only the backend learns that money moved: from a verified webhook, or from KRKPay's API read by the backend itself.
- **Names:** KRKPay is the display name, `krkpay` the handle, path and package name, and krkpay.xyz the domain. The positioning line is "Payment infrastructure for marketplaces."
- **Done means verified.** Run this repo's Definition of done and report exactly what passed. Never say something works without running it.
- **Commits:** an imperative subject of 72 characters or fewer, and a body that says why.
<!-- krkpay-rules:end -->
