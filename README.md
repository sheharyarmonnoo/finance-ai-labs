<div align="center">

<img src=".github/assets/hero.svg" alt="Finance AI Labs" />

<br/>

[![Made by](https://img.shields.io/badge/built_by-Sheharyar_Monnoo-0a0a0a?style=for-the-badge&labelColor=0a0a0a)](https://p-portfolio-sigma.vercel.app)
[![License: MIT](https://img.shields.io/badge/license-MIT-0a0a0a?style=for-the-badge&labelColor=0a0a0a)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.11+-0a0a0a?style=for-the-badge&labelColor=0a0a0a)](https://www.python.org/)

</div>

---

## Why this exists

Corporate finance is full of work that's mechanical, repetitive, and high-stakes — close packages, LBO models, payor analytics, 13-week cash, board decks, BvA narratives, covenant compliance, PPA memos.

The mechanics shouldn't be where a CFO spends their week. The judgment should be.

**Finance AI Labs** is ten production-shaped agentic AI projects that own the mechanics so finance leaders can own the call. Each repo runs end-to-end on sample data with zero LLM keys required (deterministic offline fallback), and upgrades to LLM-authored deliverables the moment a key is set.

> Built by a healthcare CFO operator. Not built by someone who's never had to sign an MOR.

---

## The labs

<table>
<tr>
  <td align="center" width="33%">
    <a href="https://github.com/sheharyarmonnoo/m-and-a-underwriter">
      <img src=".github/assets/thumbs/m-and-a-underwriter.svg" alt="M&A Underwriter" />
    </a>
    <br/><b>★ M&A Underwriter</b><br/>
    <sub>CIM PDF → LBO model + IC memo</sub>
  </td>
  <td align="center" width="33%">
    <a href="https://github.com/sheharyarmonnoo/gl-autopilot">
      <img src=".github/assets/thumbs/gl-autopilot.svg" alt="GL Autopilot" />
    </a>
    <br/><b>GL Autopilot</b><br/>
    <sub>Bank/card → GL coding agent</sub>
  </td>
  <td align="center" width="33%">
    <a href="https://github.com/sheharyarmonnoo/payor-analytics-agent">
      <img src=".github/assets/thumbs/payor-analytics-agent.svg" alt="Payor Analytics Agent" />
    </a>
    <br/><b>Payor Analytics Agent</b><br/>
    <sub>835/837 → mix, denials, rate variance</sub>
  </td>
</tr>
<tr>
  <td align="center">
    <a href="https://github.com/sheharyarmonnoo/earnings-intel">
      <img src=".github/assets/thumbs/earnings-intel.svg" alt="Earnings Intel" />
    </a>
    <br/><b>Earnings Intel</b><br/>
    <sub>10-K/Q + transcripts → peer comp</sub>
  </td>
  <td align="center">
    <a href="https://github.com/sheharyarmonnoo/covenant-watch">
      <img src=".github/assets/thumbs/covenant-watch.svg" alt="Covenant Watch" />
    </a>
    <br/><b>Covenant Watch</b><br/>
    <sub>Credit agreement → breach forecast</sub>
  </td>
  <td align="center">
    <a href="https://github.com/sheharyarmonnoo/13-week-cash">
      <img src=".github/assets/thumbs/13-week-cash.svg" alt="13-Week Cash" />
    </a>
    <br/><b>13-Week Cash</b><br/>
    <sub>AR + AP + payroll → rolling forecast</sub>
  </td>
</tr>
<tr>
  <td align="center">
    <a href="https://github.com/sheharyarmonnoo/board-deck-agent">
      <img src=".github/assets/thumbs/board-deck-agent.svg" alt="Board Deck Agent" />
    </a>
    <br/><b>Board Deck Agent</b><br/>
    <sub>KPIs → director-grade narrative</sub>
  </td>
  <td align="center">
    <a href="https://github.com/sheharyarmonnoo/bva-narrator">
      <img src=".github/assets/thumbs/bva-narrator.svg" alt="BvA Narrator" />
    </a>
    <br/><b>BvA Narrator</b><br/>
    <sub>Budget vs actual → driver attribution</sub>
  </td>
  <td align="center">
    <a href="https://github.com/sheharyarmonnoo/diligence-qna">
      <img src=".github/assets/thumbs/diligence-qna.svg" alt="Diligence Q&A" />
    </a>
    <br/><b>Diligence Q&A</b><br/>
    <sub>VDR → buyer Q&A with citations</sub>
  </td>
</tr>
<tr>
  <td align="center" colspan="3">
    <a href="https://github.com/sheharyarmonnoo/ppa-allocator">
      <img src=".github/assets/thumbs/ppa-allocator.svg" width="250" alt="PPA Allocator" />
    </a>
    <br/><b>PPA Allocator</b><br/>
    <sub>Post-close FVA + goodwill + audit memo</sub>
  </td>
</tr>
</table>

★ = flagship (full end-to-end MVP with Streamlit UI). The other nine are working scaffolds with real schemas, real domain logic, sample data, and tests — designed to be extended into MVPs.

---

## Design principles

| | |
|---|---|
| **Outputs over interfaces** | Every lab produces an artifact a CFO would actually sign — a memo, a workbook, a deck, a forecast — not a JSON blob. |
| **Deterministic by default** | Every agentic deliverable has an offline fallback that runs without an API key. The LLM upgrades, it doesn't gate. |
| **Schema-first** | Pydantic v2 contracts at every boundary. An LLM hallucination becomes a `ValidationError`, not a corrupted close. |
| **Tested where it matters** | Math is unit-tested; LLM output is validated by the schema, not the test suite. |
| **One small package per repo** | No monorepo. Each lab installs, runs, and ships independently. |

---

## Common stack

`pydantic v2` · `openai` + `anthropic` (provider-toggled) · `pandas` · `openpyxl` · `pytest` · `ruff` · Python 3.11+

The flagship adds `streamlit` and `pypdf`. Nothing exotic.

---

## Quickstart (any lab)

```bash
git clone https://github.com/sheharyarmonnoo/<lab>.git
cd <lab>
pip install -e ".[dev]"
python -m <module_name> examples/<sample>.json
pytest -q
```

No key needed for the default run. To enable LLM-authored deliverables:

```bash
cp .env.example .env  # fill in OPENAI_API_KEY or ANTHROPIC_API_KEY
```

---

## Who built this

[**Sheharyar Monnoo**](https://p-portfolio-sigma.vercel.app) — CFO-track operator in healthcare. Day job: running finance at a multi-site neurology practice. Side work: building the tools I wished I'd had at every prior close.

If you're on a finance leadership search or running a PE-backed CFO seat, the live portfolio lives at [**p-portfolio-sigma.vercel.app**](https://p-portfolio-sigma.vercel.app).

---

<div align="center">
<sub>License: MIT · No customer data is used in any of these labs.</sub>
</div>
