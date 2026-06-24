# einvoice-examples

A small, practical collection of **EN 16931** European e-invoice samples — one
clean valid invoice per format, plus a set of *deliberately broken* invoices that
each trip exactly one validation rule.

If you're building or debugging a Factur-X, ZUGFeRD, XRechnung, UBL, or Peppol BIS
integration, these files are useful as fixtures: drop a broken file into your
validator and confirm it reports the rule you expect.

All invoices are **synthetic** — fictional companies, fictional VAT numbers,
fictional IBANs. Safe to copy, fork, and share.

## Layout

```
valid/
  peppol-bis3-ubl.xml      Peppol BIS Billing 3.0 (UBL)   — valid reference
  factur-x-cii.xml         Factur-X / ZUGFeRD 2.x (CII)   — valid reference
  xrechnung-ubl.xml        XRechnung 3.0 (UBL)            — valid reference

invalid/
  br-co-9-vat-missing-country-prefix.xml
  br-co-15-vat-total-mismatch.xml
  br-co-16-amount-due-incorrect.xml
  br-s-2-seller-vat-missing.xml
  br-1-customizationid-missing.xml
  br-de-15-buyer-reference-missing.xml
```

Each file in `invalid/` is the matching `valid/` invoice with **exactly one change**.
The header comment in every broken file points to the single line at fault, so you
can diff it against the valid reference and see precisely what each rule checks.

## The rules

These are the rules most people hit first when going live with e-invoicing —
particularly French businesses ahead of the **September 2026** Factur-X mandate and
German suppliers ahead of the **January 2027** XRechnung mandate.

| File | Rule | What's wrong | Applies to |
|---|---|---|---|
| `br-co-9-…` | **BR-CO-9** | VAT number missing its ISO country prefix (`FR…`, `BE…`, `DE…`) | All EN 16931 formats |
| `br-co-15-…` | **BR-CO-15** | Invoice total with VAT ≠ net total + VAT total | All EN 16931 formats |
| `br-co-16-…` | **BR-CO-16** | Amount due ≠ total − prepaid + rounding (deposit invoices) | All EN 16931 formats |
| `br-s-2-…` | **BR-S-2** | Standard-rated VAT present but seller VAT identifier missing | All EN 16931 formats |
| `br-1-…` | **BR-1** | `CustomizationID` (specification identifier) missing | All EN 16931 formats |
| `br-de-15-…` | **BR-DE-15** | `BuyerReference` missing (mandatory in XRechnung) | XRechnung only |

### Rule details

- **BR-CO-9** — Seller (BT-31), tax representative (BT-63), and buyer (BT-48) VAT
  identifiers must start with the two-letter country code. `12345678901` →
  `FR12345678901`. A very common error when migrating VAT numbers from legacy
  systems that stored the digits without the prefix.
  → https://www.baseinvoice.eu/en/errors/br-co-9

- **BR-CO-15** — The invoice total with VAT (BT-112) must equal the total without
  VAT (BT-109) plus the total VAT (BT-110). Usually caused by per-line rounding
  accumulating into a cent-level mismatch on the total.
  → https://www.baseinvoice.eu/en/errors/br-co-15

- **BR-CO-16** — The amount due for payment (BT-115) must equal total with VAT
  (BT-112) minus prepaid amount (BT-113) plus rounding (BT-114). Trips up deposit
  / down-payment invoices where the prepayment isn't subtracted.
  → https://www.baseinvoice.eu/en/errors/br-co-16

- **BR-S-2** — If any line is standard-rated (VAT category `S`), the seller VAT
  identifier (BT-31) or tax representative VAT identifier (BT-63) must be present.
  → https://www.baseinvoice.eu/en/errors/br-s-2

- **BR-1** — Every EN 16931 invoice must carry a specification identifier (BT-24 /
  `CustomizationID`) declaring its profile: Factur-X, Peppol BIS, XRechnung, etc.
  → https://www.baseinvoice.eu/en/errors/br-1

- **BR-DE-15** — XRechnung (the German public-sector profile) makes
  `BuyerReference` (BT-10) mandatory, even though core EN 16931 does not. For
  public buyers this is the *Leitweg-ID* routing code.
  → https://www.baseinvoice.eu/en/errors/br-de-15

## Checking a file

Each broken file violates its named rule under the EN 16931 standard. Validate
them against your own Schematron / EN 16931 toolchain, or drop one into the
in-browser validator at **baseinvoice.eu** — it reports the matching rule code
and runs entirely client-side, so your XML never leaves your machine:

https://www.baseinvoice.eu/en/validate

## Contributing

Spotted an inaccuracy, or want a sample for another rule (BR-CO-10, BR-DE-1,
reverse-charge category `AE`, intra-community `K`)? Open an issue or a PR with the
format, the rule ID, and the single-line change that triggers it.

## Licence

Released under [CC0 1.0](LICENSE) — public domain. Use them however you like.
