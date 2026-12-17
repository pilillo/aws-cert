# Saved source pages

The `.txt` files in this folder are copies of public documentation pages, kept as evidence for the facts in [`../facts.json`](../facts.json). They are **not** covered by this repository's MIT license.

- **AWS documentation** (every file here; the first line of each gives its `https://docs.aws.amazon.com/` URL): © Amazon Web Services, Inc. or its affiliates. Licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/), as stated in the [AWS Site Terms](https://aws.amazon.com/terms/). These copies are redistributed under the same license.

**Changes made:** each page was downloaded by [`tools/check_facts.py`](../../tools/check_facts.py) and converted from HTML to plain text: markup, scripts and page navigation were removed, and headings are marked with `§`. The first line of each file gives the original URL and the date it was downloaded. No other edits were made. The pages are provided as is, without warranty, and the current version at the URL takes precedence.

Pages under the general AWS Site Terms (aws.amazon.com marketing and pricing pages) don't allow downloading or redistribution. They are never saved or quoted here. Facts that rely on them are listed under `manual_sources` in `facts.json`, with a description in our own words of what a person checks on the page.
