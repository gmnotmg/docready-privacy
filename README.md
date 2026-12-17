# DocReady Privacy Policy

Last updated: 17 December 2026

DocReady is a Confluence app that checks hospital standard operating procedure (SOP/SPO) documents for accreditation readiness.

## What the app reads

Page titles and content in the Confluence space where DocReady is opened, to score document completeness, ownership, review dates, duplicate documents, and approval status. A space check reads up to 200 pages in that space. If a user picks another readable space in the view-only space picker, or asks the DocReady Rovo agent without a current space, the app reads pages in the spaces that user can already see, up to 10 spaces and 200 pages in total for a Rovo answer. All reads run as the signed-in user, so DocReady cannot read pages that user cannot read.

Before a user changes saved DocReady data, such as document metadata, follow-ups, space settings, the regulation watchlist, sample visibility, or bulk owner assignments, DocReady checks that the user has permission to update the relevant page. If that check cannot be completed, the change is refused.

## What the app stores

In Atlassian Forge app storage for the installing site, DocReady stores:

- document metadata entered by users (owner, approval status, evaluation and review dates);
- follow-up entries (assignee, due date, status, and note);
- space settings and a sample-visibility flag;
- the regulation watchlist terms entered for the space;
- the date and time the deadline report was last generated;
- score snapshots: when the DocReady Space page is opened, at most one snapshot per day is recorded automatically, holding the date, average score, ready/needs-attention/at-risk counts, and the score of each SOP document by page ID. The most recent 90 snapshots are kept;
- an audit log of DocReady actions, such as report exports, settings changes, watchlist saves, sample hide/restore, and bulk owner assignments. Each entry holds the action, when it happened, the Atlassian account ID of the user who performed it, and a short detail, for example the exported report title, the saved watchlist terms, or the bulk owner result. The most recent 200 entries are kept.

Metadata, settings, and follow-up records also record the account ID of the user who last updated them and when.

## Pages the app creates

DocReady creates Confluence pages only when a user clicks a button that asks for one: the Create sample SOPs button creates sample SOP pages, and the Tools buttons create report and pack pages (readiness and accreditation reports, deadline report, CSV/JSON data pages, Jira-ready task pack, SOP template, missing-section pack, and training checklist) containing document titles, scores, owners, and follow-up information from the space. These pages are created as that user and are ordinary Confluence pages, so check the space permissions before exporting if the space contains restricted documents, because a report can include titles and scores of restricted pages the exporting user can see. DocReady never edits existing SOP pages on its own.

## What the app does not do

DocReady is not designed for patient data. Do not enter patient data into SOP pages checked by DocReady, its metadata, follow-ups, or watchlist. DocReady does not send data to any server outside Atlassian, and does not use analytics or advertising trackers.

## Retention and data removal

Score snapshots and audit log entries roll over at the limits above. Other saved records stay until they are changed or cleared in the app. Document metadata and follow-up entries can be cleared inside the app. Uninstalling the app removes its access to the site; any app storage that remains after uninstall is handled under Atlassian's Forge platform policies. Clear saved metadata and follow-ups before uninstalling if you want them removed first, and contact us with any removal question.

## Questions

katakansemuanyaindah@gmail.com
