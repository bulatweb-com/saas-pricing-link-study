# SaaS pricing links: billing period persistence

When someone shares a pricing link after switching between monthly and annual billing, does the recipient see the same selection?

On 18 December 2026 (UTC), I tested address-bar links from 50 public SaaS pricing pages. In a clean browser session, **47 of 50** pages reverted to their default billing period when the non-default option was shared.

| Outcome in a clean session | Pages |
| --- | ---: |
| Monthly selection reopened as annual | 42 |
| Annual selection reopened as monthly | 5 |
| Selection retained | 3 |
| Total | 50 |

- [Full study, including the methodology and individual results](https://bulatweb.com/notes/pricing-links-billing-period)
- [Archived dataset (Zenodo)](https://zenodo.org/records/25702793) · [DOI](https://doi.org/10.5281/zenodo.25702793)

Two pages (Todoist and HeyGen) appeared to preserve the choice in a new tab of the same profile but reset in a clean session.

## Method

For each page, both billing periods were tested while signed out. The sender copied the address-bar URL after choosing a period. The link was then opened in a new tab in the same browser profile and in a separate clean browser session.

The primary outcome is the clean-session test of the non-default period, once per site. The 200 comparisons also include both billing choices and both receiver contexts. A matching default does not demonstrate that a choice was preserved.

This was a convenience sample, not a representative survey. These are historical observations, not a claim about current site behavior or conversion impact. Dedicated in-page sharing features were not tested.

## Files

- [`data/Bulat-Web-SaaS-50-Site-Outcomes.csv`](data/Bulat-Web-SaaS-50-Site-Outcomes.csv): one outcome per site.
- [`data/Bulat-Web-SaaS-50-Audited-Data.zip`](data/Bulat-Web-SaaS-50-Audited-Data.zip): the 200 comparisons, an evidence index of 350 screenshots with SHA-256 checksums, exclusion and retest notes, and the original research checkpoint README. The screenshot images themselves are not included.
- [`demo/index.html`](demo/index.html): a small standalone implementation example. Serve the demo folder over a local HTTP server (for example, `python -m http.server 8000 -d demo` from the repository root), open `http://localhost:8000/` and switch the billing period. The URL changes, and the selection survives reloads and can be shared. An invalid or missing billing parameter defaults to monthly. The prices are fictional.
- `CITATION.cff`: dataset citation metadata.

The data files match the archived Zenodo release byte for byte. The original research checkpoint has been kept unchanged.

## How to cite

Absaliamov, Bulat (Bulat Web). *Billing period persistence in 50 public SaaS pricing pages: dataset and methodology*. Zenodo, 19 December 2026. https://doi.org/10.5281/zenodo.25702793

## Author and licensing

Bulat Absaliamov, [Bulat Web](https://bulatweb.com/).

The research data is licensed under [CC BY 4.0](data/LICENSE.md). The standalone implementation example is licensed under [MIT](demo/LICENSE). The Bulat Web name, logo and other brand assets are excluded from both licenses. Third-party names and trademarks remain the property of their respective owners. See [LICENSE.md](LICENSE.md).
