# BW Parser — Compliance & Security Summary

Dec 28, 2026 · Prepared for broker-dealer compliance / IT review · Author: Jay Bennett · Version reviewed: v0.3 · Source: https://github.com/jaybenne2001/bw-parser · Hosted: https://jaybenne2001.github.io/bw-parser/

## What it is

A single, self-contained web page (one HTML file) that reads fillable account-application PDFs, formats the values the way FBSi expects, and flags likely NIGO problems before entry. It is a **data-preparation aid**: it does not connect to, submit to, or change anything in Fidelity, NFS or FBSi. The operator still keys and verifies every value.

## Data flow

1. Operator opens the page (hosted link or a saved local copy).
2. Operator selects application PDFs from their own PC with the browser’s file picker.
3. The PDFs are read **in browser memory only** — including Fidelity’s encrypted forms, which are decrypted in memory.
4. Formatted values are shown on screen and copied to the clipboard one at a time.
5. **Clear memory** (or closing the tab) discards all client data.

No client data is uploaded, transmitted, logged, or stored by the tool or by any third party.

## Security controls

| Control | How it works | Verified |
| --- | --- | --- |
| Network block | A Content-Security-Policy built into the file blocks every outbound connection (connect-src ‘none’, no external scripts, fonts, images or workers). | Live page: zero network requests while processing; a deliberate test connection was blocked. |
| No client-data storage | Only mappings, code translations and rule settings are saved (browser local storage). Client values are never written to storage. | Automated test: storage contains no client values. |
| Data disposal | Clear memory discards loaded applications and overwrites the clipboard. | Tested. |
| Screen privacy | Mask mode hides SSNs and dates of birth on screen. | Tested. |
| Support without exposure | Diagnostics report describes PDF structure, failed checks and each flag's reason type only — no client values. | Automated test: no client values in report. |
| Single reviewable file | All code (including the open-source pdf.js engine) is inside one file that IT can inspect. | — |

## Regulatory checks the tool supports

These are pre-entry checks that **support** the firm’s obligations; they do not satisfy them on their own.

- **CIP (31 CFR 1023.220):** flags P.O. Box / mail-drop legal addresses, expired or future-dated IDs, malformed SSN/TIN, unreadable dates, missing identity fields.
- **FINRA 4512:** flags a missing trusted contact when no opt-out is indicated.
- **FINRA 3210 / 407:** flags broker-dealer, exchange and family affiliations, and control persons without a symbol.
- **FINRA 2090 / 2111:** flags missing objective, risk tolerance, income and net-worth data.
- **Regulation S-P:** no customer information is transmitted to or held by a service provider; data is disposed of on demand.

All checks are configurable by the firm (NIGO stop, reminder, or off), along with the list of required fields.

## Limitations

- **No certification:** no SOC 2, ISO 27001 or third-party security assessment.
- **No records:** creates no books-and-records entries or audit trail (SEC 17a-4 / FINRA 4511 not applicable to the tool itself).
- **Supervision:** does not replace FINRA 3110 supervisory review.
- **Codes:** registration codes come from published NFS data-feed documentation; other FBSi codes are suggestions until the firm verifies them.
- **Change control:** the hosted page can be updated by its maintainer. Recommended: the firm uses a reviewed, saved copy.
- **Endpoint:** browser extensions and the clipboard on the operator’s PC are outside the tool’s control (same as for any web page, including FBSi).

## Recommended firm actions

1. IT reviews the single file and approves a frozen version for internal use.
2. Operations verifies the suggested FBSi codes and exports the approved settings.
3. Compliance confirms the rule settings and the required-field list.
4. Use is limited to pre-entry preparation; FBSi entry and supervisory review are unchanged.

## Contact

Jay Bennett, independent developer of BW Parser · source and issue tracker: https://github.com/jaybenne2001/bw-parser
