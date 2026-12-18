# AI use log

This log records how the coding agent was used to build this portfolio. The agent was Claude (model: Haiku 5.5), run in the Claude desktop app. The owner chose the projects, supplied the content, and reviewed every change before it was published.

## Tools and models
- Claude, model Haiku 5.5, in the Claude desktop app (Code tab), with the built-in browser for GitHub and Canvas.
- Python for data checks and for generating the analysis pages.

## What the agent did
- Built the static HTML pages (no build step, no JavaScript) and the home page.
- Read the owner's course files (PowerPoint, PDF, Excel, notebooks) and wrote summary pages from them.
- Counted words in the 10-K filings for the Duolingo risk page, then replaced those counts with the group's figures after the owner asked for them.
- Calculated the pass-through and elasticity figures on the course's synthetic AWG dataset.
- Uploaded files to the GitHub repository through the browser.

## Data and what it came from
- **Real and public:** Duolingo 10-K filings (SEC EDGAR) and the group's governance report and policy. The Duolingo risk page uses the group's figures, which the group reported; the agent did not re-count them.
- **Real, owned by the author:** the undergraduate thesis summary, written from the thesis text. The full thesis is not published.
- **Team project:** the BADM 554 EV screening page, based on the team's presentation. The team agreed to publish it.
- **Synthetic:** the two AWG pages use the course's synthetic practice dataset. The real AWG data was not used.
- **Removed:** a fund holdings page that used simulated numbers was taken down because it was not a real work.

## Corrections made during the work
- The agent first wrote a market-reaction figure that did not match the group's report. It was corrected to match the report.
- The agent first wrote a sentence saying a table was sorted by relative change. It was changed to describe the chart correctly.
- The agent's own keyword count of AI risk words gave different totals from the group's figures. The page was changed to the group's figures.
- A thesis passage gives a 2024 revenue change of +51.95%, which contradicts the revenue figures in the same thesis. The summary uses the figure consistent with the revenue numbers, and the owner was told to have the advisor confirm it.

## Multiple rounds of revision
- Round 1: first version of the home page and the EV project page.
- Round 2: flattened the upload folder so GitHub could take single-file uploads, and fixed the internal links.
- Round 3: added the Duolingo, AWG and thesis pages, and corrected claims in the pages.
- Round 4: replaced the Duolingo risk counts with the group's figures and removed the simulated fund page.
