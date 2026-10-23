How the figures in Aperture come about, so you can check them and explain them to a fiduciary or the tax office.
Aperture keeps simplified records for a self-employed sole trader in Switzerland. It doesn't give tax advice: when in
doubt, ask your fiduciary or the cantonal tax office. All amounts are in CHF, to the Rappen.

## Shoots

| Status | Meaning |
|---|---|
| **Inquiry** | A client asked; the date is held. Time and location may still be unknown. |
| **Booked** | Confirmed by the client. |
| **Shot** | Photographed; the images are still being edited. |
| **Delivered** | The client has the final images. |
| **Cancelled** | Kept for the records; it no longer blocks the date. |

**Money per shoot:**
- **Quote:** the agreed fee, set by hand, from a package, or by accepting a quote (its total before VAT).
- **Costs:** what the shoot cost you. Each is either *covered by the quote* (it reduces your margin and isn't on the
  invoice) or *billed to the client* (its own invoice line, at cost or with your margin on top).
- **Total** = quote + billed costs; once an invoice is issued, the invoice's total.
- **Margin** = total − all costs.
- **Received:** the payments recorded for the shoot.
- **Open** = total − received, never below zero.

## Quotes

1. **Draft:** created from the shoot with its package and price. A later quote for the same shoot starts as a copy of
   the last one.
2. **Finished:** numbered (`Q-2026-001`), frozen, and its PDF archived with the shoot's files. Valid for 30 days unless
   you change the date.
3. **Accepted** books an inquiry and sets the shoot's fee to the quote's total before VAT; **declined** cancels an
   inquiry.

Quotes aren't bookkeeping: they don't count as income.

## Invoices

1. **Draft:** created from the shoot, with the fee (or the accepted quote's lines) and the billed costs. No number
   yet; it can be changed or deleted.
2. **Issued:** numbered (`2026-001`), frozen with a copy of both addresses, and its PDF archived.
3. **Cancelled:** keeps its number, so the sequence has no gaps. Create a new invoice to replace it.

```
  sum of lines (each rounded to the Rappen)
+ VAT, only if you're registered (Settings, default 8.1%)
± rounding to 5 Rappen
= total
− already paid when the invoice was issued (e.g. a deposit)
= amount due, also the amount on the QR-bill
```

The **QR-bill** carries an RF creditor reference made from the invoice number, so your bank statement shows which
invoice was paid. Payments still have to be entered in Aperture by hand. An invoice is **overdue** once its due date
(default: 30 days, in Settings) has passed and the shoot isn't paid in full.

## Income statement

**Finance** shows one year on a **cash basis**, the method of simplified bookkeeping for small businesses: income
counts in the year the money arrived, and costs in the year you paid them. A shoot in December that's paid in January
counts in January's year.

```
  income
− costs, by category (shoot costs and business costs such as software, phone, website)
− depreciation of equipment
± result from selling equipment (sale price − remaining book value)
= profit or loss
```

## Equipment and depreciation

Equipment that lasts several years isn't a cost in the year you buy it. Each year, a share of its remaining value
counts as a cost: the **declining-balance method** (*degressiv, vom Buchwert*). The default rates are the maximums from
the ESTV's *Merkblatt A 1995*, which the canton of St. Gallen also applies (StB 41 Nr. 1). Each item keeps its own rate,
and a lower one is always allowed.

| Category | Rate |
|---|---|
| Cameras & lenses, lighting & studio, other | 30% |
| Computer & software, vehicle | 40% |
| Furniture, bags & cases | 25% |

- **Year of purchase:** the full rate, as St. Gallen allows. If your canton or fiduciary wants it by month, switch off
  *Full annual depreciation in the year of purchase* in Settings; the month of purchase then counts in full.
- **Year of sale:** by month, up to the month of sale (which doesn't count). The difference between the sale price
  and the remaining book value is a gain or a loss.
- **Bought and sold in the same year:** only the months actually held.
- **Below CHF 1,** the rest is written off.

Example: a lens for CHF 2,000 at 30%, bought in March 2026, is depreciated by 600.00 in 2026, 420.00 in 2027 and 294.00
in 2028, leaving a book value of 686.00.

## Tax export

**Finance → Tax export** creates, per year, one ZIP, or each part on its own:
- **Statement (PDF):** the income statement, costs by category, the equipment list and every line.
- **Accounts (Excel):** the same lines, a sheet each for the summary, income, costs and equipment.
- **Documents:** every receipt, payslip and invoice of the year, numbered (`R001`, …) to match their lines in the PDF
  and in Excel.

Swiss law requires business records to be kept for 10 years. The daily backup keeps one database copy per month for
good, and never deletes receipts.

## VAT

Registering for VAT (MWST) is mandatory from CHF 100,000 of yearly turnover. Until then, leave it off in Settings and
invoices show no VAT. Once you're registered, enter your VAT number and rate, and invoices show both. Aperture doesn't
create VAT returns.
