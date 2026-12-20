# Guest guide

How to order and pay from your table. No registration and no app: everything happens in the phone browser.
This guide describes version 4.4.

> **Test mode.** Payments run through Stripe in test mode. No real money is charged.
> Use the test card `4242 4242 4242 4242` with any future expiry date and any CVC.

## 1. Find your table

**Scan the QR code** on your table. This is the fastest way. If the code does not work, the page
"This QR code does not work" lets you choose the table on the site instead, or you can ask the staff.

**Or choose a table on the site** (`/tables`, "Choose a table" on the home page). The table number is
on a stand on the table. When you choose a table on the site, it checks that you are in the restaurant.
Allow location access when the browser asks. Your location is not stored.

Your phone stays linked to the table for four hours.

## 2. "How many of you?"

Before the menu you tell us how many seats you need (1 to 12):

- Count everyone who needs a seat. Babies on a lap don't count.
- **We need a high chair:** it takes no seat, the waiter brings it.
- **We need room for a wheelchair** (when choosing on the site): only step-free tables where a
  wheelchair fits are offered.
- More than 12 of you? Ask the staff, they can put tables together.

## 3. The table plan

The table plan shows every table with its seats as **taken/all seats**, for example `1/2`.

| Colour | Meaning |
|---|---|
| Light green | **Free** |
| Dark green | **Can join**: the guests there opened the table to others |
| Red | **Taken** |
| Grey | Does not fit your group: not enough seats, or not for a wheelchair |

If a table is reserved soon, you are warned and shown free tables. You can still order now or move.

## 4. Menu and cart

- The menu has categories with a pinned navigation bar, dish photos, allergens, ratings and
  "Not available today" marks.
- Add dishes to the cart. In the cart ("Your order") you can change portions, remove dishes and add a
  **Note for the kitchen** to each dish (for example "no onions").
- Add an optional **Comment for the staff** for the whole order.
- **Order again** puts your previous order back into the cart. Dishes that are not available now are
  skipped.
- There is a **minimum order**. The cart shows the amount if your order is below it.
- Outside opening hours you can look at the menu, but ordering opens only during opening hours.

## 5. Pay by card

Press **Go to payment**. The secure Stripe card form opens inside the page.

- **Time limit.** You have a few minutes to pay; a timer shows the time left, and you are warned when
  one minute is left. If time runs out, nothing is charged and your cart is still there.
- **Prices** are fixed when payment starts.
- **Location check.** The site may check again that you are in the restaurant. Orders can only be
  placed from inside.
- **Your name and email** are used only to contact you about this order. No phone number is asked for.
- **The kitchen gets the order only after the payment is confirmed.** If you send the form twice, you
  are not charged twice and no second order is created.
- If someone takes your table while you are choosing dishes, payment does not start. Your cart is
  saved and other tables are suggested.

Remember the test mode note at the top: use the test card, no real charges.

## 6. After payment

**Order page.** It shows "Thank you, payment received" and updates by itself. A progress bar shows
the stage and when each stage started:

Received → Being prepared → Ready, on its way → Served

If an order is cancelled, the money is returned to your card.

**Order code.** A short code on the order page. Tell it to the staff if something is wrong.

**Share with the table.** Gives a read-only link to the order status. Friends see the dishes and the
stage, but not your contacts, notes or refund details. The link works for 24 hours.

**My orders.** The "My orders" button at the top lists orders paid from this phone in the last 24 hours
(up to 10), with coloured statuses. Without internet you can still see the last saved status.

**Order more** takes you back to the menu.

**Remember this device?** On the order page you can choose to remember the device for a year, so you
can order again quickly. Only an anonymous identifier is stored. You can say "No, thanks".

## 7. Joining a table that is taken

After the first payment the table closes to new diners automatically. If you scan the QR code of a
taken table, you see "Table N is taken".

If you are with the people already sitting there, choose **I'm with this group** and answer
**How many additional people?**:

- `0 · I'm already counted` if your friends already counted you.
- Otherwise the number of people who came with you.

The number of seats is only a recommendation: a group can grow past it. Then the seat counter turns red,
for example `3/2`.

If you are not with that group, the page suggests tables that fit you, or you can choose another table.

## 8. "Your table"

After you have paid, the **Your table** card appears in the menu and on your order page. It shows the
table, seats as `seated/all seats`, and the phones linked to the table ("Phone 1", "Phone 2", … and
"(you)" for yours). These actions are not available through a shared link.

**Others can join.** Tick it and press Save to open the table: visitors see the free seats and can sit
with you. Untick it to close the table again. When new people arrive while the table is open, the card
asks "New arrivals: N. Close the table to others?" with a **Close** button.

**Not with us.** Removes a phone that does not belong to your group:

- The phone that joined most recently cannot remove anyone until another phone joins after it.
- A removed phone can come back once by scanning the QR code.
- After a second removal from the same table, that phone cannot rejoin on its own. It sees "Please ask
  someone at the table or a waiter for help."

**We're leaving.** Frees your seats. Anyone staying can reopen the table to others. This works only
when everything you ordered is paid and served (today every order is paid before it reaches the
kitchen); until then you see "Please wait until all your orders have been served." After that, it is
up to you when to leave.

**Automatic release.** If you leave without pressing the button, the system frees the seats by itself,
based on how long cooking, serving and eating usually take. The table stays open for orders that have
not been served yet, including orders of removed phones.

## 9. Limits

- **Orders per phone:** by default a phone (browser) can make **5 paid orders in 60 minutes**. After
  that you see "This phone has reached the hourly order limit. Please try again later."
- **Too many requests:** if you reload or submit too fast, wait a minute and try again.
- **Session expired:** if a page was open for too long, go back, reload it and try again.

## 10. Languages

The site is available in **Croatian (hr), English (en), Ukrainian (uk) and German (de)**. It follows
your browser language at first; switch it with the language button at the top. Your choice is
remembered.

## 11. Privacy

- No registration and no phone number.
- Your location is used only to check that you are in the restaurant and is not stored.
- Your name and email from the payment form are used only to contact you about the order.
- "Remember this device" stores only an anonymous identifier, and only if you agree.
- A shared status link hides your contacts, notes and refund details, and expires after 24 hours.

## Not available yet

These are not part of version 4.4:

- One shared cart for the whole table and "pay for everything"
- Paying later, at the end of the meal
- Google Pay and Apple Pay
- Calling a waiter from the phone
- Staff panel
- Table booking with prepayment
