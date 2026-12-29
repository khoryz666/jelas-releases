# User guide

For everyone at the counter. It assumes you know the old system. If you do not, start at [Every day](#every-day).

## What stayed the same

You work in the same order as before, with the same names and keys.

| In the old system | In Jelas |
|---|---|
| Customer Records, Keyword Search | **Customers**. The list filters while you type, so there is no Search button. |
| Fetch All, Clear | **Show all** |
| Right-click for more options | The same |
| Double-click or Enter opens a customer | The same |
| Five tabs on a customer | The same five, in the same order |
| **Update Past SPEC RX**, **Update Past CLS RX** | The same buttons. They open an empty purchase entry. |
| **Edit RX Values** | The same, on the Rx tabs and in Transaction history |
| **Follow Up** | The same. It keeps a later eye check with the order, without a sale. |
| Show Additional Remarks, Show Points Redemption | The same tick boxes |
| Yellow is empty, white is filled, pink cannot be changed | The same |

| Key | Does |
|---|---|
| F2 | Save, or OK in a dialog |
| F3, F4 | Edit or delete a points redemption |
| F9 | Calculate the reading powers from the distance and the Add |
| Esc | Close or cancel |
| Tab | Next field: SPH, CYL, AXIS, VA, then the reading row |

## Every day

### Find a customer

![Customers](img/customers.png)

Type any part of the name, I/C, card number, address or phone. Two words narrow it down, so `razak cheras` finds every
Razak in Cheras. Dashes in numbers do not matter. A date in orange means the last visit was over two years ago.

### Add a customer

1. Choose **Add new customer**.
2. Fill in what you have. Only the name is required.
3. Press F2.

A Malaysian I/C number fills in the date of birth and the gender. The panel on the right warns when the I/C, the mobile
number or the name already exists.

### Record a prescription and a purchase

![Purchase entry](img/entry.png)

1. Open the customer and choose the **Spectacle Rx** or **Contact lens Rx** tab.
2. Choose **Update past spec Rx** or **Update past CLS Rx**. Right-clicking a customer in the list gets there faster.
3. Type the powers. `1` becomes `+1.00`. **Copy last Rx** brings in the last measurements.
4. Enter the frame, lenses and prices.
5. Press F2.

The entry starts as paid in full, in cash and collected, as the old system recorded it. That means you can ignore the
bottom row for an ordinary sale. Change it when you need to.

| Situation | What to do |
|---|---|
| A card written on another day | Change **Date** at the top. It can be any past day. |
| An eye test without a sale | Leave the items empty and save. |
| A deposit | Type the amount in **Paid now**. The order waits on the Home screen. |
| Not collected yet | Untick **Collected**. |
| Paid by card | Choose it under **Method**. |

Jelas asks once when a value looks like a slip, such as a plus instead of a minus. **Save as typed** keeps it,
F2 does not.

### Balance and collection

Orders not yet collected are listed on **Home** under **Ready to collect**, with what is still due.

1. Double-click the order. The customer opens at **Transaction history**.
2. Choose **Take payment** when there is a balance.
3. Choose **Mark as collected**. An order can only be collected once it is fully paid.

### Print

| Paper | Where |
|---|---|
| Receipt | Transaction history, **Print receipt** |
| Prescription | An Rx tab, **Print Rx** |
| Health record | Health tab, **Print** |

Everything prints on A4. If another size comes out, set the printer's default paper size to A4 in Windows.

The prescription also shows the lab name and lab remarks, but not the general remarks.

### Follow up

Select the prescription, then choose **Follow up**. Only the date is required. Double-click an earlier follow-up to
change it. Follow-ups never count as sales.

## Now and then

### Correct something

| To correct | Do this |
|---|---|
| Customer details | Change them and press F2. |
| Powers, PD, remarks, lab, manual receipt number | Select the line and choose **Edit Rx values**. |
| Items, prices, the date or a payment | Ask an administrator to delete the order, then enter it again. |

### Call customers back

**Recall** lists customers by their last visit. Choose the period, tick customers, then print the list or copy the mobile
numbers. **Mark as contacted** records the outcome, so nobody is called twice.

### Leave the desk

Choose **Lock**. Jelas also locks itself after 10 minutes without use, and keeps what you were typing. **Password** in the
side bar changes your own password.

## When something is refused

| Message | Why, and what to do |
|---|---|
| Already has this I/C number | The customer exists. Search for the number. |
| Has a cylinder but no axis | A new cylinder needs an axis. Old records without one can still be saved. |
| Take the full payment before marking the order as collected | Use **Take payment** first. |
| Enter the date as year-month-day | Write `2026-12-27`. A visit cannot be in the future. |
| Today's backup failed, or Copy a backup to a USB drive, in the title bar | Tell an administrator. |
