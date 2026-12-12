# Wikibrain life archive

The archive starts with the record of what happened, what Dan remembers, and what
Sammy observed or inferred. Record the small things too. A preference, passing
thought, ordinary errand, or change in someone's wording may pay off years later.
Dan's account of his experience is represented as his account in the timeline,
even when the collection contains no second source. A search result adds context
to the account.

## Source review

| Existing component | Finding | Direction |
| --- | --- | --- |
| `bin/wb-ingest` | Captures original bytes and makes a source node. Extraction remains a worksheet for an agent. | Give Sammy one report contract with original bytes and repeatable intake. |
| `bin/ingest-pack`, `bin/ingest-apply` | A second path picks a few wiki pages and writes whole files before linting. | Derive readable views from archive entries and regenerate them after corrections. |
| `kb/` | The evidence graph can trace conclusions to sources. Its testimony rules make attribution part of getting a record into the graph. | Capture direct accounts with speaker attribution at intake. Use the graph as a downstream view during migration. |
| `wiki/`, `llm/pages/`, `kb/` | Human prose, machine-readable copies, and extracted claims can carry the same content. The ingest notes document corrections that failed to reach all copies. | Keep a stable report and entry reference in each projection. Regenerate affected projections from the shared record. |
| `bin/wb-corroborate`, `raw/SOURCES.md` | Search has format-specific paths and uneven date coverage. The source inventory includes unavailable and stale collections and byte-identical files. | Track coverage per adapter and source revision. Group exact duplicates under their hash while retaining origin references. |

## First working slice

Run from the checkout with Python 3. The default SQLite file is in the user's
local data directory. Use `--db /path/to/archive.sqlite3` before the subcommand
to select a different archive. Keep the database and derived exports outside
the public checkout.

```sh
bin/wb-life ingest 2026-12-12 /path/to/sammy-report.md
bin/wb-life ingest 2026-12-12 /path/to/sammy-report.json
bin/wb-life sync /private/sammy-reports
bin/wb-life show
bin/wb-life show --format json --source-root raw --source-root corpus
bin/wb-life raw REPORT_ID
```

A UTF-8 text report can be captured as-is. A JSON report adds timeline entries
to the same transaction. Sammy can produce this envelope directly.

```json
{
  "report": "Dan said the coffee tasted burnt. Sammy recorded it as a preference note.",
  "entries": [
    {
      "speaker": "Dan",
      "topic": "coffee",
      "text": "The coffee tasted burnt to him.",
      "quote": "Dan said the coffee tasted burnt."
    }
  ]
}
```

Use the exact report date in the command. Use one entry per detail, a consistent
topic label across reports, and a verbatim excerpt for each entry. Use Sammy's
name for her observations and inferences, with wording that makes an inference
clear. The intake validates that each excerpt exists in the report. It accepts
entries without outside corroboration. Retrying a day with identical bytes
returns the same ID. A changed report gets its own ID and remains visible
alongside the earlier version. The raw command emits the original bytes.

For folder delivery, Sammy can write `YYYY-MM-DD.json` or
`YYYY-MM-DD-label.md` in a private drop folder. The sender can write to a
temporary file first, then rename it after the report is complete. Run
`sync` from the receiver on a schedule or when delivery finishes. It
scans existing files on every run, leaves originals in place, and reports
per-file import results. An invalid report produces a nonzero exit status
while other reports in the folder continue to import.

The views group entries across all captured days and carry report IDs and entry
numbers. With source roots present they search readable UTF-8 files for literal
quote occurrences and list skipped paths. Each matched file digest supplies
the first matching excerpt, its line range, and all byte-identical paths
encountered in the search. Different digests can still contain copies of the
same record. These are leads for review. Plain text intake preserves the whole
report for later extraction.

To refresh both views from one archive read, run the following on the private
receiver. Repeat `--source-root` for each available raw collection. Use a
separate output folder so the generated views do not appear in their own
source searches.

```sh
bin/wb-life refresh --inbox /private/sammy-reports \
  --source-root /private/raw --output /private/wikibrain-views --interval 900
```

This scans on startup and then waits 15 minutes between scans. Each refresh
replaces `archive.md` and `archive.json` individually and gives both the same
UTC refresh timestamp. Omit `--interval` for a one-shot refresh from an
external scheduler. The JSON carries any rejected report filenames and errors.
During an interval run, file metadata identifies unchanged sources and the
process reuses their search results. New report excerpts trigger searches for
the newly introduced quotes. Each pass rebuilds the visible source paths so
deleted files drop out of the views. A restart reads the sources again.

Use `bin/wb-life sources --source-root /private/raw` to inventory a collection
before connecting it. The JSON lists searchable text by byte hash and size,
with all matching paths and the reasons other paths were skipped. This command
can run before any reports have been imported. The inventory describes the
selected folders as held on disk, including their current gaps.

On the Cloud checkout at `45d53fdc`, the inventory of `raw/` and `corpus/`
found 10,652 searchable paths with 6,455 distinct byte hashes. Another 4,894
paths needed adapters, mostly images, audio, and video, plus 47 PDFs and 39
DOCX files. These counts apply to that checkout and do not measure remote
collections or the date spans represented by each file.

The document adapters subsequently made 42 of those PDFs and all 39 DOCX
files searchable on the same checkout. PDF extraction uses `pdftotext` if
installed. The remaining five PDFs yielded no text and need OCR or another
source. DOCX extraction covers main-document paragraphs. Citations for both
formats give line numbers in the extracted text.

## Cross-topic synthesis

An agent can read `bin/wb-life packet --source-root /private/raw` to get the
full UTF-8 payload of every captured report, attributed entries, and available
source matches. The packet includes plain text reports awaiting extraction.
Keep this export with the private archive.

After reviewing the packet, write a synthesis and record it with
`bin/wb-life save-synthesis /private/synthesis.json`. Use the actual report
IDs from the packet. A citation to a plain text report can omit the entry
ordinal.

```json
{
  "title": "Coffee rituals across the archive",
  "author": "Sammy",
  "reports": ["REPORT_ID_1", "REPORT_ID_2"],
  "sections": [
    {
      "text": "A narrative observation based on the two reports.",
      "citations": [
        {"report_id": "REPORT_ID_1", "ordinal": 1},
        {"report_id": "REPORT_ID_2"}
      ]
    }
  ]
}
```

Both views show the saved synthesis and its references. Revised documents
receive new IDs. The views show reports outside each synthesis's review set,
so a reader can see when the archive has outgrown a review.

For automated drafting, pass `--synthesis-agent /path/to/executable` to
`refresh`. The configured executable receives the packet as JSON on stdin and
returns one synthesis document on stdout. Return the packet's report IDs in
sorted order. The receiver runs it when the packet changes and remembers
successful inputs across restarts. A failed draft is reported in the views
and retried on the next run. Choose an executable that can handle the
archive's size and is authorized to receive the private packet.

## Processing still to build

1. Connect Sammy's live delivery location to the folder importer. Confirm the
   location, delivery schedule, and format before processing the real feed.
2. Import the historical source inventory with an adapter per format. Record
   the reachable files, covered time ranges, hashes, and missing material.
   Keep original timestamps and timezone assumptions while normalizing dates.
3. Replace repeated filesystem scans with a persistent source index. Refresh
   affected assessments on source changes. Add disagreement annotations beside
   the original entries and run the refresh on the live receiver.
4. Configure the live receiving agent and check its drafts against the private
   archive. Regenerate affected legacy wiki views when sources or interpretations change.
