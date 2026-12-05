# Bank double-charge example — based on real experience

This example is based on a real experience, written in generic terms.
No bank name, no company name, no real account numbers.
Accounts are shown only by their last four digits, as in the screenshots.
Amounts and dates are the ones from the screenshots and the calculator.

## What happened, in order

- **Dec 1, 2026 — ending daily balance: $3,916.80**
  - Account ...2524
  - A $500.00 payment for rent was made that day, by Zelle, to a person.
    That payment is legitimate and is not part of the dispute.

- **Dec 4, 2026 — one charge: storage, $96.20**
  - Purchase: storage, $96.20, pending, Card ending 6391
  - Paid in full by:
    - $87.41 transferred from savings / overdraft protection
    - $8.79 already in the checking account
    - $87.41 + $8.79 = $96.20
  - Nothing was left owing on that storage charge.

- **Dec 4, 2026 — transfers that cancelled out**
  - +$150.00 from savings
  - +$150.00 from savings
  - $300.00 back to savings
  - Net: $0.00

- **Dec 4, 2026 — the double charge**
  - $40.00 transferred into the checking account — taken for the overdraft / storage, saying the overdraft fee was never paid
  - $20.00 transferred into the checking account — taken again for the same overdraft / storage
  - The storage charge was already paid in full. Those $40 + $20 were taken a second time for the same thing.

- **ATM**
  - The account shows repeated $20.00 ATM entries, pending, Card ending 6391.
  - The account holder never took any money out from the ATM.
  - The bank would not let him withdraw money from the ATM.

- **Reversals that never came back**
  - The account shows negative reversals, $47.00 and $27.00.
  - The bank said they reversed it and sent it back to the savings account.
  - It did not arrive in savings. Where did it go?
  - The bank said: you will get it in three days.
  - Why does the account holder have to wait three days for his own money?

## The math, without the confusing reversals

The account holder did the math himself, without looking at all the
confusing reversals and transactions — and the math said he was charged twice.

- Correct balance after paying the overdraft fee:
  - $3,916.80 - $87.41 = **$3,829.39**
- Balance shown now:
  - $3,916.80 - $87.41 - $40.00 - $20.00 = **$3,769.39**
- Difference, taken twice:
  - $40.00 + $20.00 = **$60.00**

The bank first denied it. Then, when the money was added up together,
staff admitted the account had been charged twice.

## Dec 5, 2026 update — the money came back, but the statement still does not show where it came from

- The balance on account ...2524 went back to **$3,829.39** on Dec 5, 2026.
  - That is the $60.00 ($40.00 + $20.00) put back.
  - $3,916.80 - $87.41 = $3,829.39
- All the account holder ever wanted to know was simple:
  **why was I charged twice?**
- Instead, the system showed a wild display of reversals that made no sense.
- The reversals show on the checking account ...0372, but they do not show
  the money going back into the trust account ...2524:
  - ADV FROM OVERDRAFT PROTECTION ACCT REV **$47.41**, pending
  - ADV FROM OVERDRAFT PROTECTION ACCT REV **$67.41**, pending
  - No matching credit is shown going back into ...2524 in the list shown.
- The $20.00 from the checking account ...0372 does not show with a plus
  sign in ...2524 either.
  - What shows in ...2524 is the opposite: pending $20.00 and $40.00
    transfers **to** the everyday checking account — money going out,
    not coming back in.
  - The only credit from ...0372 shown in ...2524 is +$300.00 on Dec 4.
- The balance changed, but the transaction that should show where the
  money came from is not there. That is more confusion from the system,
  not less.

## What was wrong with the statement

This is why the EdenKey billing rules exist:

1. **Full breakdown first.** The overdraft fee of $87.41 was in a screenshot,
   then it was not showing on the account when the account holder and staff
   looked at it together. A charge that disappears from the statement
   cannot be checked, and cannot be believed.
2. **No surprise totals.** The total must be the sum of the lines shown.
   Reversals must show where the money went — back to savings, or not.
   A reversal that says "sent back" but never arrives is not a reversal.
3. **One clear contact, in writing.** The account holder was denied,
   then told to wait three days, with no written case number, no written
   amount, and no written date for the money to return.
4. **Screenshots are proof.** When a charge disappears from the system,
   the screenshot taken before it disappeared is the record.
   Keep screenshots, keep the math, and keep them together.

## What the bank should do

- Return the $60.00 taken twice, the same day
- Reverse the duplicate overdraft fees, $47.00 and $27.00
- Show, in writing, where the reversed money went, and when it arrived
- Restore the balance to $3,829.39 and confirm all three accounts
  (...2524, ...0372, ...9349) in writing
- Give a complete written record of every transaction, so nothing disappears
- Reply in writing with a case number, who is handling it,
  the exact amount, and the date

---

*EdenKey Universe — protect identity and assets. Built from real experience,
so other business owners do not go through the same confusion.*
