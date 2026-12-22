# REX-IO Authors Atlas

**Open the atlas: https://atlas-science.github.io/REX-IO_atlas/**

A map of the people of **REX-IO, the Workshop on Re-envisioning Extreme-Scale I/O for Emerging Hybrid HPC Workloads**: a workshop on reading and writing data (input/output, I/O) on the largest supercomputers.

- Every circle is a person who wrote a paper or gave a talk at REX-IO.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's REX-IO papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

REX-IO has its own organizers and programme committee, but it always met together with a bigger
conference (its *host*). It began in 2021 with IEEE CLUSTER (online) and met with CLUSTER every year until 2025; in 2026 it met with HPDC (Cleveland).

| Host | Conference | Years |
|---|---|---|
| CLUSTER | The IEEE International Conference on Cluster Computing | 2021-2025 |
| HPDC | The ACM International Symposium on High-Performance Parallel and Distributed Computing | 2026 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the REX-IO galaxy
lies partly inside each host galaxy that is already in the joint atlas, as much as its share of the editions
held there.

## What is inside

The papers of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the current
build are in [`data/stats.json`](data/stats.json).

- **Papers** and **talks** come from the programme pages of the workshop's web site (https://sites.google.com/view/rexio/), every year.
  When dblp lists a paper (in the book of the host conference), its authors are taken from dblp, which gives
  every author an id of their own; otherwise they are written as the programme prints them.
- **Talks**: keynotes, invited and expert talks, work-in-progress talks and panels are shown with a label and
  counted apart from the papers.
- **Not complete yet**: the session chairs (the programmes do not name them).

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
