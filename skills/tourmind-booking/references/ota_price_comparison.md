# TourMind price comparison

## Compare automatically while browsing

- **Hotel lists:** Apply the usual TourMind filters and ranking first. Compare **every qualifying hotel in the displayed list** even without a price question. For three recommendations, cover all three. For five, cover all five. On later pages or “show all”, include each newly displayed match. Keep the ranking and numbering. Skip undisplayed candidates and nonmatches. If none qualify, use the normal no-match response.
- When the user names, opens or points to **one hotel**, compare it even for a location or facilities question. Answer the actual question first. Resolve “the second hotel” against the displayed order. Resolve an ambiguous branch before pricing. If dates or children's ages are missing, provide any available details, ask only for the missing information and resume when supplied. Follow explicit requests to compare additional hotels.
- Skip external lookup when the user wants TourMind only or declines comparison. A request solely about a selected rate's terms, coupons, booking review, an order, payment or cancellation stays in its existing workflow.

## Request the same stay from both sources

For each distinct hotel selected for comparison by `hotel_id`, reuse a fresh matching comparison or call `query_ota_hotel_rates` once for that stay. Independent hotel requests can run in parallel. Match responses by hotel and stay, even when they arrive out of order. A failure for one hotel must never suppress another hotel's comparison.

Use the active channel's TourMind room-rate result for the direct price and `query_ota_hotel_rates` for external offers. Reuse the known or previously stated occupancy on both sides. For one adult, pass `adults=1` explicitly. For a **new comparison** with no occupancy information, use one room, two adults and no children on both requests and state that assumption. Once the hotel and dates are known, independent price reads can run together.

Use the existing HTTP base URL. POST to `/skill/toc/query_ota_hotel_rates` on personal/public searches (omit credentials when signed out, use the active `user_key` when signed in) or `/skill/tob/query_ota_hotel_rates` with the current business `token` on business searches.

Pass `hotel_id` as a string, `check_in_date`, `check_out_date` and the same occupancy. External comparison supports `room_count=1`, `adults=1..14`, `children=0..10`, and one integer age from 0 through 17 per child in `child_ages`. TourMind room tools spell the age field `children_ages`. With zero children omit the external age field or use an empty array if supported. Never drop a child, change the adult count or split rooms to obtain a comparison.

Use only this TourMind gateway for external prices. If it cannot handle the stay, keep the actual occupancy for TourMind.

Reuse fresh results for the same hotel, stay, occupancy (including each age) and active channel. Keep account-specific direct quotes and coupons with their account. A changed stay, expired quote or explicit refresh needs a new comparison. Expanding existing offers or switching display currency reuses the original totals.

Use external offers only when the response matches the requested hotel, dates and guests. Preserve each external link exactly; the TourMind room-page locale rule applies only to the direct link.

## Display in Markdown

1. Place **TourMind compares prices for you** below each matching hotel’s summary, or once above the room options for a single hotel. Localize the heading (Simplified Chinese: **TourMind 为你比价**). Keep the usual hotel name, real hero image when available and address. Show shared dates, nights and occupancy once per reply.
2. Use a table of **Platform | Stay total ({display_currency}) | Original quote**. Include TourMind's total from the existing direct pricing and coupon flow, with its own returned room-page link if available. Label the coupon basis and say “verified” only for a matching availability check. Describe the direct room, meal and cancellation terms from that quote. Never use cached hotel minimums or an OTA offer as the direct price.
3. Find the lowest external OTA via `best_ota_offer_id` in `offers`. Add up to three other available channels (prefer Agoda, Booking.com and Trip.com, skipping duplicates); label the hotel official site separately if returned. Link each displayed channel using its own complete `booking_url`. Offer the remaining results from this response; count only actual channels. Keep offers, counts and links scoped to this hotel.
4. **Convert each OTA and official-site price yourself.** Use the user's explicitly requested display currency, otherwise CNY for a Chinese request and USD for any other language. Apply the same currency to every hotel and to TourMind. Keep each original `total_price` and `currency` in the original-quote column. This is already the full stay across all nights.
   - If currencies match, use the original total directly. Otherwise obtain a current exchange rate and compute `display total = total_price × units of display currency per 1 unit of original currency`. Use one rate per currency pair across the reply, including direct prices. Never multiply by nights or convert `display_total_price` again.
   - Mark converted amounts approximate. Show the rate, source and retrieval time once per pair and include the quote time. If a live rate is unavailable, show the original currency clearly and omit cross-currency differences. Compare only displayed stay totals in the same currency. External room, meal, cancellation, tax and inventory terms are confirmed on the channel page. Keep external prices out of TourMind eligibility, coupons, booking and payment. Use original TourMind transaction amounts for verification and checkout.
5. Handle each hotel independently. For `official_only`, show the official offer. For `no_quotes`, `no_comparable_offers` or `hotel_match_unverified`, omit unverified links and briefly explain the result. On lookup failure or timeout, omit that hotel’s comparison block. Keep its direct result and position. If only external quotes exist for a named hotel, show them and state direct availability separately. Opening an external link does not create a TourMind order.
