# Hotel Ranwada – Table QR Menu Card

A printable A5 table card with a QR code that opens the Hotel Ranwada digital menu.

## Files

| File | Purpose |
|------|---------|
| `Hotel_Ranwada_Table_QR_Menu.pdf` | Print-ready card (A5, portrait) |
| `make_card.py` | Script that regenerates the card |
| `README.md` | This file |

See also: [Restaurant POS App](#restaurant-pos-app).

## Menu link

The QR code points to:

    https://jaychorat0.github.io/-Hotel-Ranwada-/

The card was scanned after creation to confirm it opens this link.

## Printing

1. Open the PDF and print at **100% / Actual size** (do not "fit to page").
2. Use A5 paper, or A4 and cut in half.
3. Use thick card stock (250–300 gsm). A matte or laminated finish avoids glare when scanning.
4. Write the table number in the "TABLE No." box, or fold into a tent and place on each table.
5. Test-scan one printed copy before printing the full batch.

## Changing the menu link

If the menu moves to a new address, edit the `URL` line near the top of `make_card.py` and regenerate (below). The old printed cards will keep pointing to the old link, so a permanent link is best.

## Regenerating the card

Requires Python 3.

    pip install "qrcode[pil]" reportlab
    python make_card.py

This creates a new `Hotel_Ranwada_Table_QR_Menu.pdf` in the same folder.

## Customizing

Edit the top of `make_card.py`:

- `NAVY`, `GOLD`, `CREAM`: card colors
- Tagline text ("Taste · Comfort · Hospitality")
- Page size (`A5`), for example `A6` for smaller cards

## Tips

- Keep the QR at least 3 cm wide on the printed card; the current size is about 6.7 cm.
- Keep strong contrast (dark code on white). Don't recolor the white panel behind the QR.
- If scanning ever fails, check for glare or smudges before reprinting.

## Restaurant POS App

The Hotel Ranwada restaurant POS (point-of-sale) app handles taking orders and billing, and works alongside the QR menu.

| Item | Details |
|------|---------|
| App name | _(add name)_ |
| App link / download | _(add link)_ |
| Used by | Waiters, cashier, kitchen |
| Login / support contact | _(add contact)_ |

### How it fits with the QR menu

1. Guests scan the table QR code and browse the digital menu.
2. They tell the waiter their order, or the waiter takes it using the table number printed on the card.
3. The waiter enters the order in the POS app under that table number.
4. The kitchen receives the order, and the cashier prints the bill from the same app.

### Keeping them in sync

- When a dish, price, or availability changes in the POS app, update the QR menu page as well so guests see the same prices.
- Table numbers on the cards should match the table numbers set up in the POS app.
