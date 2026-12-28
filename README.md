# BW Parser — account application prep (works with FBSi)

Offline helper that turns fillable NFS brokerage account applications into FBSi-ready entries.

**Open it:** https://jaybenne2001.github.io/bw-parser/

- Runs entirely in your browser. A Content-Security-Policy in the page blocks every network connection, so nothing you load leaves your computer.
- Client data lives only in the open tab and is cleared with **Clear memory** or by closing it. Only mappings, code translations and rules are saved (browser local storage).
- Reads Fidelity's encrypted fillable forms; the standard NFS Brokerage Account Application (1.866616) is pre-mapped.
- **Checks:** ~30 configurable NIGO rules (CIP, FINRA 4512/3210/2090) and a required-fields list, set under **Rules**.
- **Codes:** 214 translations — NFS registration/account-type codes from published NFS data-feed documentation; other FBSi codes are marked *Suggested* and summarized in one banner until verified. Paste or copy them via Excel.
- **Look:** theme picker (Tampa · Miami · Slate (default) · Dark · custom color) and a "Prepared for" firm name — both saved only in your browser.
- **One-click setup link:** add `?firm=Your%20Firm&color=%23003865` (or `&theme=tampa`, `bayfront` (Miami) or `dark`) to the page address; opening it applies and saves those settings on that computer only.
- **Support:** Diagnostics lists the PDF's structure and each flag's reason type, never client values.
- Click **Try the demo** to see it work on fake data. `samples/` holds fake-data test PDFs.
- To use it fully offline: open the page, then save it (Ctrl+S, "Webpage, Single File" or "Complete") and open the saved file.

**Source:** https://github.com/jaybenne2001/bw-parser · **Version:** v0.3 (Dec 28, 2026)

**Compliance dashboard:** https://jaybenne2001.github.io/bw-parser/compliance.html · **Summary:** [COMPLIANCE.md](COMPLIANCE.md) — data flow, controls, the regulatory checks it supports, and its limitations.

BW Parser is an independent tool. It is not made, endorsed or supported by Fidelity, NFS or any broker-dealer. This is a data-preparation aid. It does not submit anything to Fidelity, NFS or FBSi; the person keying an account is responsible for verifying every value.
