# Build-a-Bundle — Handpick Screen Requirements

---

## Capabilities

The user should be able to:

- Browse a feed of products organised in a 2-column grid
- See a curated "Similar pieces" horizontal row above the main grid
- Add any product to their cart
- Remove a product from their cart
- See which products are in their cart
- See a running cart total and item count at all times while browsing
- Preview the contents of their cart without leaving the screen
- Filter products by sale status
- Open a filter/sort drawer and refine by sort order, price range, category, brand, colour, and fabric
- See which products are on sale
- See a sold-out state when a product is unavailable
- Navigate to the cart

---

## User Flows

### Adding a product to cart

1. User taps the `+` button on a product card (grid or similar row).
2. The product is added to the cart.
3. The button goes to a checked state.
4. The cart badge in the header increments.
5. The vendor cart bar updates to reflect the new total and item count.
6. A toast confirms the addition.

**Edge cases:**
- If the user is in the sold-out state and taps `+` on a sold-out product, the item is not added. An error toast appears. The card reveals a sold-out overlay.

---

### Removing a product from cart

1. User taps the checked button on a product card.
2. The product is removed from the cart.
3. The button returns to its default `+` state.
4. The cart badge and vendor cart bar update.
5. If the cart is now empty, the vendor cart bar shows its empty placeholder.

---

### Previewing the cart

1. User taps the vendor cart bar at the bottom of the screen.
2. The mini-cart tray expands upward, showing an info tile and a horizontal row of product tiles.
3. The info tile shows either the amount remaining to reach the £50 minimum, or a confirmation that the minimum is met.
4. User can tap a mini-tile to remove that product from the cart.
5. The tile disappears and the tray updates.
6. User taps the vendor cart bar again (or taps outside the tray) to dismiss.

**Edge cases:**
- If all items are removed via the tray, the tray collapses and the vendor bar shows its empty placeholder.

---

### Filtering by sale

1. User taps the "On sale" chip in the filter bar, or toggles the switch inside the filter drawer.
2. The grid re-renders showing only products on sale.
3. The similar pieces row is unaffected.
4. Toggling off restores the full grid.

**Edge cases:**
- Toggling the filter does not affect cart contents.

---

### Opening the filter/sort drawer

1. User taps "Filter" or "Sort by" in the filter bar.
2. The drawer slides up from the bottom.
3. User adjusts sort order, price range, categories, brands, colours, or fabric.
4. User taps "Show N results" to apply and close the drawer.
5. Tapping the backdrop or the × button dismisses without applying.

---

### Sold-out product

1. User taps `+` on a sold-out product.
2. The item is not added to cart.
3. An error toast appears: "This piece is sold out."
4. The card reveals a sold-out overlay. The `+` button becomes non-interactive.
5. Subsequent taps re-fire the error toast but do not change the card state further.
