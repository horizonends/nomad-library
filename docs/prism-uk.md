# UK Prism searches

**Please leave [issue #40](https://github.com/Chrisgpresents/nomad-library/issues/40) open and hold off on merging.** As of 30 December 2026, permission to access and reuse catalogue data for North Tyneside and Lancashire is still pending.

## What readers see

| Library | Behaviour on this branch |
| --- | --- |
| North Tyneside | **Check at** opens a title search in North Tyneside’s catalogue. |
| Lancashire | **Check at** opens a Lancashire search and keeps any branch selected in the original link. Preston is the example below. |
| South Tyneside | The [library service confirmed on 29 December 2026](https://github.com/Chrisgpresents/nomad-library/issues/40#issuecomment-8227392661) that it no longer stocks DVDs or Blu-rays. Links explain this and Nomad skips library requests and notification sign-ups for this council. |

North Tyneside and Lancashire share a Prism host. Nomad saves separate cards for each council and branch. It keeps the selected branch when sharing a card or opening a watchlist, and discards old search terms and sign-in details.

Readers can remove an old South Tyneside card, even their last one, without losing favourites or watchlists.

<img src="screenshots/prism-south-tyneside.png" width="235" alt="South Tyneside link showing why disc searches are unavailable"> <img src="screenshots/prism-saved-cards.png" width="235" alt="A disabled South Tyneside card with a remove button alongside a usable North Tyneside card"> <img src="screenshots/prism-lancashire.png" width="235" alt="A film with a Check at Preston button for Lancashire Libraries">

These screenshots use simulated cards and placeholder covers. The films come from Nomad’s popular shelf.

## What remains open

The first automated request to North Tyneside returned HTTP 403. No further automated requests went to Prism. Search links follow [Prism’s published format](https://blogs.librarymanagementcloud.co.uk/prism/2010/04/15/new-stockprepared-searches/). Live results and stock remain unverified. Nomad does not import Prism catalogues or report local availability.

## Verification

The branch passed 29 resolver tests and 309 browser checks across 40 scenarios. All Prism traffic was mocked. The five Prism scenarios cover pasted and shared links, branch filters, switching cards, and restoring or removing old cards.

With Chrome installed, follow the [local setup instructions](../README.md#run-it-on-your-computer) using the `feat/prism-uk` checkout. Run the resolver tests and the Prism browser checks from the project root.

```sh
node --test test/resolver.mjs
node test/browser.mjs Prism
```
