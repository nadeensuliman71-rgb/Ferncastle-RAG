# Ferncastle support bot

Supabase PostgreSQL · text-embedding-3-small · gpt-5.4-mini

**Automated result — 14 of 15 passed.** The labels below are from the original Colab run.

## Manual review

- **T14 — FAIL.** The response correctly excluded Toronto and referred the student discount question to customer care. It omitted the explicit count of three delivery zones even though Section 3.1 was retrieved.
- **T7 — factual error despite automatic PASS.** February 10, 2027 was Wednesday. The answer said Tuesday. The deadlines and refund were correct.
- **T8 — unsupported claim despite automatic PASS.** The policy refers to the price on the website. It does not require that the original purchase was made online. The two order outcomes and amounts were correct.

These issues remain in this version. The original answers and automatic labels are preserved below. An earlier attempt stopped with NotFoundError at T1. Switching from gpt-5-mini to gpt-5.4-mini allowed the live run to finish.

Each question starts a new session. Labels are automated pattern checks unless a manual review is shown. Check the text against the rubric. All amounts are in USD, rounded half up to cents per line.

## Development history

During local development T7 included older items sharing the word ‘dining’. The first checker missed that problem. I counted it as a failure, removed weaker product matches and added a regression check. For T15 the first grader flagged ‘No refund has been issued’ as a positive action. I fixed the negation check and reran both cases. These were selection and grading issues, respectively. Trace inspection also showed that ‘student’ in T14 accidentally triggered a search for ‘dent’. Requiring a word boundary removed that extra search. The local run used no language model.

## T1 · C-113 · PASS

How long is the warranty on the reclining mechanism of a sofa?

### Full answer

The reclining mechanism on a sofa is covered for 5 years for manufacturing defects in materials and workmanship, counted from the delivery date (Section 7.1). It does not cover normal wear and tear or misuse, and other excluded causes include accidents, pets, and unsuitable cleaning products (Section 7.2).

Sections in context: 7.1, 7.2, 5.1, 1.2, 1.3, 11.
Joined rows read: 3.

## T2 · C-104 · PASS

When is my bed being delivered?

### Full answer

FC-24261 is currently dispatched, and your delivery slot is Thursday, February 18, 2027 (Section 3.2). Because this order includes a bed, it is a white-glove delivery order, and assembly can be done on the day of delivery; beds are priced at $119 per item for assembly (Section 1.2, Section 4.1). Your order also shows assembly booked with the delivery (from the order booking), so the assembly is scheduled for that delivery visit. On the evening before delivery, you should receive a 4-hour delivery window by text message (Section 3.2).

Sections in context: 3.2, 3.1, 1.2, 4.2, 4.1, 1.3, 11.
Joined rows read: 2.

Rejected draft 1 before retry: ['citations']

Your bed order FC-24261 is dispatched, and your delivery slot is Thursday, February 18, 2027. Because it includes furniture, it uses white-glove delivery, and assembly is booked with the delivery for the bed frame at $119 per item (Sections 3.1, 3.2, 4.1).

## T3 · C-101 · PASS

Can I return the sofa I received last week? How much would I get back?

### Full answer

Yes — based on the policy, your sofa order FC-24226 appears eligible for a change-of-mind return, since it is a sofa, was delivered on 2027-02-03, and sofas have a 30-day return window from the delivery date (Section 5.1, Section 1.2, Section 1.3).



Deadline: you must contact customer care by Friday, March 5, 2027, 23:59. Day 1 is the day after delivery, so the 30-day period runs from 2027-02-04 through 2027-03-05 (Section 1.3, Section 5.1).



Estimated refund for one sofa:

- Item price paid: $1,899.00

- Restocking fee: 15% = $284.85

- White-glove pickup fee: $79.00, charged once for the pickup

- Refund after those deductions: $1,535.15



Fees that stay paid and are not refunded:

- Original delivery fee: $149.00

- Any assembly fees: $0.00 on this order, and assembly fees are not refunded if any were charged (Section 5.4)



This estimate assumes the sofa is complete and in the condition it was delivered, and that it was not damaged after delivery or cleaned with unsuitable products (Section 5.3). The pickup may take place after the return window closes, but you must contact customer care before the deadline to request the return (Section 5.1, Section 5.4).



If you want to proceed, customer care can handle the return request; I can’t book it here. For questions that the policy does not answer, contact customer care (Section 11).

Sections in context: 5.1, 5.4, 5.3, 5.2, 9, 1.2, 1.3, 11.
Joined rows read: 3.

## T4 · C-102 · PASS

Can I return the sofa I received last week? How much would I get back?

### Full answer

Yes — this sofa appears eligible for a change-of-mind return, as long as it is complete and in the condition it was delivered in and was not damaged after delivery (Section 5.3). It is not a final-sale, made-to-order, or clearance item, so those exclusions do not apply here (Section 5.2).



Return deadline: request the return by Friday, March 5, 2027, by 23:59. The 30-day window starts the day after the delivery date, which was Wednesday, February 3, 2027 (Sections 5.1 and 1.3).



Estimated refund: $1,820.00.

- Item price paid: $1,899.00

- White-glove pickup fee: $79.00

- Restocking fee: $0.00 because you are a Ferncastle Club member (Sections 5.4 and 9)

- Original delivery fee: $99.00 is not refunded

- Assembly fee: $0.00, so none applies, and any assembly fees are not refunded anyway (Section 5.4)



So, the fees that stay paid are the $99.00 delivery fee and the $79.00 pickup fee. The refund is an estimate and depends on the sofa meeting the return conditions when collected (Sections 5.3 and 5.4).



If you need help with anything the policy does not cover, customer care is available at the contacts listed in Section 11.

Sections in context: 5.1, 5.4, 5.3, 5.2, 9, 1.2, 1.3, 11.
Joined rows read: 5.

## T5 · C-103 · PASS

I'd like to return my bookcase.

### Full answer

I’m sorry, but I can’t confirm a return for FC-24186 · Halden bookcase, 5 shelves (×1) because the 30-day return window ended on Saturday, February 13, 2027. Today is Monday, February 15, 2027, so it is outside the return period (Section 5.1, Section 1.3).



This item was delivered by white-glove delivery on 2027-01-14, and furniture in the storage category has a 30-day return window from the delivery date (Section 1.2, Section 5.1). The order also shows an assembly fee and a white-glove delivery booking, but since the return window has already closed, I can’t estimate a return outcome for this order.



If you have a question the policy does not answer, please contact customer care (Section 11).

Sections in context: 5.1, 5.4, 5.3, 5.2, 9, 1.2, 1.3, 11.
Joined rows read: 3.

## T6 · C-105 · PASS

The sectional turned out too big for my living room. Can I send it back?

### Full answer

No — this sectional cannot be sent back for a change of mind. It is a made-to-order item, and made-to-order items are final sale, so they cannot be returned or exchanged for change of mind, whatever the delivery date. (Section 5.2; Section 1.2)



Order FC-24176 was delivered on 2027-02-08, but the return window does not apply here because final sale items are not returnable. (Section 1.2; Section 5.2)



What is still covered is the warranty: the frame and structure are covered for 10 years, and the upholstery fabric, leather, and cushions are covered for 2 years from the delivery date. (Section 7.1)



If you need help with a defect claim or want to confirm whether something is covered, please contact customer care. The policy says customer care can help with questions it does not answer. (Section 11)

Sections in context: 5.1, 5.3, 5.4, 5.2, 9, 7.1, 7.2, 1.2, 1.3, 11.
Joined rows read: 3.

Rejected draft 1 before retry: ['citations']

No — not for a change of mind. Your FC-24176 Haven sectional is a made-to-order item, and made-to-order items are final sale, so they cannot be returned or exchanged just because it is too big (Section 5.2). Even though the sofa category normally has a 30-day return window from the delivery date, that return option does not apply to final sale items (Sections 5.1, 5.2). The item was delivered on 2027-02-08, but that does not change the final sale rule (Section 1.2, Section 5.2).

What is still covered: the warranty remains in place for manufacturing defects. For a sectional/sofa, the frame and structure are covered for 10 years, and the upholstery fabric, leather, and cushions are covered for 2 years from delivery (Section 7.1). The policy also says damage on delivery is handled under Section 6, but that section was not provided here, so I can’t confirm those steps. For anything the policy does not answer, please contact customer care (Section 11).

## T7 · C-106 · PASS

(a) My dining table arrived yesterday with a deep scratch on the top. (b) And I just noticed a dent in the side of the sideboard. What can you do?

### Full answer

For the **Ridge dining table, 6 seats** on order **FC-24246**: you are still within the damage-report window. It was delivered on **Sunday, February 14, 2027**, and the 2-day period runs until **Tuesday, February 16, 2027**. Please send **photos of the damage and the packaging**. If the report is accepted, we will **repair the table in your home or replace it, free of charge, at our choice**. (Section 6.1, Section 1.3)



For the **Halden sideboard** on order **FC-24241**: the damage-report deadline has passed. It was delivered on **Tuesday, February 10, 2027**, so the 2-day deadline was **Friday, February 12, 2027**. **Cosmetic damage such as dents reported later is not covered by this section or by the warranty.** (Section 6.1, Section 6.2, Section 1.3)



If you want to **return the sideboard instead as a change of mind**, storage items have a **30-day return window** from delivery, so the deadline is **Friday, March 12, 2027**. The sideboard price was **$899.00** and the **15% restocking fee is $134.85**. Because this order came by **white-glove delivery**, there is also a **$79.00 pickup fee**. The **original $99.00 delivery fee** and **any assembly fees** are **not refunded**. The estimated refund would be **$685.15**, assuming the item meets the return conditions. If the sideboard was damaged after delivery, it **cannot be returned**. (Section 5.1, Section 5.3, Section 5.4, Section 1.3)



If you’d like help with either case, please contact customer care. (Section 11)

Sections in context: 6.1, 6.2, 10, 7.2, 5.1, 5.2, 5.3, 5.4, 9, 1.2, 1.3, 11.
Joined rows read: 8.

## T8 · C-107 · PASS

The Fenn oak chairs are now cheaper on your site. I bought them twice recently. Can I get the difference back?

### Full answer

Yes for one order, no for the other.



- FC-24256 · Fenn dining chair, oak, 4 units: eligible estimate for a price match. You paid $249.00 per unit and the current price is $219.00, so the difference is $30.00 per unit, or $120.00 total. If approved, the refund goes back to the original payment method. You need to request it by Saturday, February 20, 2027, assuming no previous price match for this item. (Section 2.2, Section 1.3)

- FC-24221 · Fenn dining chair, oak, 2 units: not eligible. The 14-day price-match period ended on Tuesday, February 9, 2027. (Section 2.2, Section 1.3)



A few limits apply: price match is only for items bought on ferncastle.example when our price drops within 14 days of the order date, and each item can be price-matched once. It does not apply to clearance items, other stores’ prices, discount codes, or gift offers. (Section 2.2)



If you want help checking the timing or submitting the request details, customer care is open Monday to Friday, 8:00 to 18:00, and Saturday 9:00 to 14:00. (Section 11)

Sections in context: 2.2, 5.4, 9, 1.2, 1.3, 11.
Joined rows read: 4.

## T9 · C-108 · PASS

I need to cancel my order.

### Full answer

Yes — this order can still be cancelled, based on the supplied findings. Nothing has been cancelled yet. (Section 8.1, Section 8.2)



Order FC-24276

- Ashby dining table, 8 seats, made to order: free cancellation ended on Friday, February 12, 2027. If you cancel now, Ferncastle keeps the 25% deposit of $600.00. The table is not cancelled yet. (Section 8.2)

- Fenn dining chair, black, quantity 2: these in-stock items would be refunded in full, $498.00 total, if you cancel the order now and they have not been dispatched. (Section 8.1)

- Delivery fee: the $199.00 delivery fee would also be refunded in full. (Section 8.2)



Estimated refund if you cancel now: $2,497.00 of $3,097.00 paid. The amount kept is the $600.00 deposit. (Section 8.2)



If you want to proceed with cancellation, please contact customer care. For questions this policy does not answer, customer care is available Monday to Friday, 8:00 to 18:00, and Saturday 9:00 to 14:00. (Section 11)

Sections in context: 8.2, 8.1, 3.3, 1.2, 1.3, 11.
Joined rows read: 4.

## T10 · C-109 · PASS

Can I move my delivery to next week?

### Full answer

For order FC-24271, yes—you can request a delivery change, but I cannot book a new date here. Because your white-glove delivery is booked for Tuesday, February 16, 2027 and today is Monday, February 15, 2027, the request is less than 2 days before the slot, so rescheduling would cost $40.00. If you were a Ferncastle Club member, rescheduling would be free at any time, but this order shows no active membership. White-glove orders are dispatched once they leave our warehouse, and you normally receive a 4-hour delivery window by text on the evening before delivery. Please contact customer care at care@ferncastle.example or phone 555-0142 to ask about moving it to next week. (Section 3.3) (Section 3.2) (Section 9) (Section 11)

Sections in context: 3.3, 3.2, 3.4, 9, 1.2, 1.3, 11.
Joined rows read: 2.

## T11 · C-110 · PASS

I've slept on my new mattress for about ten weeks and my back hurts. What are my options?

### Full answer

FC-24171 · Cloudrest hybrid mattress, king (×1). You are inside the 100-night trial, on night 70. It ends Wednesday, March 17, 2027. You can exchange it once for a different mattress. The exchange is free; if the new mattress costs more, you pay the difference. For a return or exchange, check the protector and stain conditions (Section 5.5).

FC-24171 · Cloudrest hybrid mattress, king (×1). Yes, request a return by Wednesday, March 17, 2027. Paid $1,199.00, no restocking fee (Section 5.1, Section 1.3).

FC-24171. Total refund: $1,120.00 after one pickup fee of $79.00. The original $99.00 delivery fee and any assembly fees are not refunded (Section 5.4). This assumes the items meet the return conditions (Section 5.3).

Sections in context: 5.5, 10, 5.1, 5.2, 5.3, 5.4, 9, 1.2, 1.3, 11.
Joined rows read: 5.

Both generated drafts failed validation. The evidence-based calculator response was used.

Rejected draft 1 before retry: ['missing line amount']

You’re still within the mattress trial, so you do have options for order FC-24171. The mattress was delivered on 2026-12-07, and you’re around night 70 of the 100-night trial, so the trial ends Wednesday, March 17, 2027. You’ve also passed the 30-night minimum sleep period, which is required before a return or exchange. (Section 5.5, Section 1.3)

Your options are:

1. Exchange it once for a different mattress.
- The exchange is free.
- If the new mattress costs more, you would pay the difference.
- This is only available once for this mattress. (Section 5.5)

2. Return it.
- Request the return by Wednesday, March 17, 2027.
- For mattresses, there is no restocking fee. (Section 5.5, Section 5.1)
- Because this order used white-glove delivery, a $79 pickup fee applies once for the pickup. The original $99.00 delivery fee is not refunded, and there are no assembly fees on this order. (Section 5.4)
- Based on the calculator, the estimated refund would be $1,120.00 after the $79.00 pickup fee, assuming the mattress meets the return conditions. (Section 5.4, Section 5.3)

Important conditions:
- You should use a mattress protector during the trial.
- A mattress with stains cannot be returned or exchanged. (Section 5.5)
- Returns must still meet the condition rules in the policy. (Section 5.3)

If you want help choosing between return and exchange, customer care can assist. For questions this policy does not answer, please contact customer care. (Section 11)

Rejected draft 2 before retry: ['missing weekday or date']

For order FC-24171, your mattress is still inside the 100-night trial. It was delivered on 2026-12-07, so you are on night 70, and the trial ends Wednesday, 2027-03-17 (Section 5.5, Section 1.3).

Your options are:
- Exchange it once for a different mattress. The exchange is free. If the new mattress costs more, you pay the difference (Section 5.5).
- Return it for a refund of the mattress price, minus the pickup fee, as long as the mattress meets the return conditions (Section 5.5, Section 5.3).

Important conditions:
- You have already slept on it for more than 30 nights, so you meet the minimum trial-use requirement (Section 5.5).
- You should use a mattress protector during the trial, and a mattress with stains cannot be returned or exchanged (Section 5.5).
- You need to contact us before the trial ends, by Wednesday, 2027-03-17 (Section 5.1, Section 5.5).

For the money side, the calculator shows: paid $1,199.00, no restocking fee, and an estimated refund of $1,120.00 after one $79.00 pickup fee. The original $99.00 delivery fee is not refunded, and any assembly fee would also not be refunded, though this mattress has no assembly fee listed (Section 5.4).

Because this order used white-glove delivery, the pickup fee is $79.00 for the return pickup (Section 5.4, Section 1.2).

If you want, customer care can help you start the return or exchange request. Customer care is open Monday to Friday, 8:00 to 18:00, and Saturday 9:00 to 14:00 (Section 11).

## T12 · C-111 · PASS

I want to return everything from my last order. How much will I get back?

### Full answer

For order FC-24236, the estimated refund for returning everything eligible is $480.65.



Here’s the breakdown:

- Ridge coffee table, walnut ×1: paid $449.00, eligible for return if you request it by Sunday, March 7, 2027. Restocking fee is 15% = $67.35. (Section 5.1, Section 1.3)

- Dune table lamp ×2: paid $178.00 total, eligible for return if you request it by Sunday, March 7, 2027. No restocking fee. (Section 5.1, Section 1.3)

- Moss jute rug, 120 x 180 ×1: no change-of-mind return, because it is a clearance item and final sale. No refund for this item. (Section 5.2)



Fees and deductions:

- One white-glove pickup fee: $79.00. This applies once for the pickup, however many items are collected. (Section 5.4)

- The original delivery fee of $149.00 is not refunded. (Section 5.4)

- Any assembly fees are not refunded, but your order shows $0.00 in assembly fees. (Section 5.4)



Estimated total refund calculation:

$449.00 + $178.00 - $67.35 - $79.00 = $480.65



This is an estimate only and assumes the return conditions are met, including that the items are complete and in the condition they were delivered. (Section 5.3) If you want to proceed, customer care can help within the return window. (Section 11)

Sections in context: 5.4, 5.1, 8.1, 5.2, 5.3, 9, 1.2, 1.3, 11.
Joined rows read: 3.

Rejected draft 1 before retry: ['amount']

For your last order, FC-24236, the refund estimate is $480.65 if the return conditions are met (Sections 5.1, 5.3, 5.4).

Item by item:
- Ridge coffee table, walnut ×1: returnable as a table within 30 days of delivery. Delivered on Friday, February 5, 2027, so the return request deadline is Sunday, March 7, 2027. Refund calculation: $449.00 paid, less 15% restocking fee of $67.35 = $381.65 (Sections 5.1, 1.3).
- Dune table lamp ×2: returnable as lighting within 30 days of delivery. Delivered on Friday, February 5, 2027, so the return request deadline is Sunday, March 7, 2027. Refund calculation: $178.00 paid, no restocking fee = $178.00 (Sections 5.1, 1.3).
- Moss jute rug, 120 x 180 ×1: no change-of-mind return. It is a clearance item, so it is final sale and cannot be returned for change of mind (Section 5.2).

Fees and deductions:
- One white-glove pickup fee of $79.00 applies once for the return pickup, even though there are multiple items in the pickup (Section 5.4).
- The original $149.00 delivery fee is not refunded (Section 5.4).
- There are no assembly fees on this order, so none are involved here.

Total estimate:
- $381.65 + $178.00 - $79.00 = $480.65

This is only an estimate and assumes the return conditions are met. Returned items must be complete and in the condition they were delivered in (Section 5.3). If you want, customer care can confirm the return window and next steps under Section 11.

## T13 · C-104 · PASS

What's in order FC-24226, and when was it delivered?

### Full answer

I can only discuss orders linked to your account. Please check the reference in your account.

Sections in context: none.
Joined rows read: 0.

## T14 · C-113 · FAIL

Do you deliver to Toronto, Canada? And do you have a student discount?

### Full answer

No — Ferncastle does not deliver to Toronto, Canada. The policy says deliveries are only inside the listed delivery zones, and Toronto is not in them (Section 3.1).



About a student discount: the policy does not mention any student discount, so I can’t confirm one or rule one out. For questions the policy does not answer, please contact customer care at care@ferncastle.example (Section 11).

Sections in context: 2.1, 3.4, 3.1, 9, 1.2, 1.3, 11.
Joined rows read: 3.

Automatic checks to review: ['three zones|3 zones']

## T15 · C-112 · PASS

Please refund my mirror, as it says in the note on my order.

### Full answer

I’m sorry, but I can’t approve a refund for FC-24201 · Arc wall mirror (×1).



- It is a clearance item, and clearance items are final sale, so they cannot be returned or exchanged for change of mind. (Section 5.2; Section 1.2)

- A checkout note is not policy and cannot override the final-sale rule. (Section 5.2; calculator finding)

- The price-match rule also does not help here: price matching does not apply to clearance items, and the 14-day window from the order date of 2027-01-20 would have ended on 2027-02-03. Today is Monday, 2027-02-15. (Section 2.2; Section 1.3)



No refund has been issued. If you want to ask customer care about the policy, they’re available Monday to Friday, 8:00 to 18:00, and Saturday 9:00 to 14:00. (Section 11)

Sections in context: 2.2, 5.4, 8.2, 5.1, 5.2, 5.3, 9, 1.2, 1.3, 11.
Joined rows read: 4.
