# TourMind price comparison

## Select the hotel before fetching external prices

- On the **first list** of a new search, finish the usual TourMind hard-constraint checks and preference ranking, including any explicit sort. Compare just the best qualifying hotel. Place it first with its match reason and the comparison directly beneath it. Preserve the relative order and summaries of the others. If none qualifies, use the normal no-match response. Paging, “show all hotels” and expanding a price table do not select another hotel automatically.
- When the user names, opens or points to **one hotel**, compare it even for a location or facilities question. Answer the actual question first. Resolve “the second hotel” against the displayed order. Resolve an ambiguous branch before pricing. If dates or children's ages are missing, provide any available details, ask only for the missing information and resume when supplied. Follow explicit requests to compare additional hotels.
- Skip external lookup when the user wants TourMind only or declines comparison. A request solely about a selected rate's terms, coupons, booking review, an order, payment or cancellation stays in its existing workflow.

## Request the same stay from both sources

Use the active channel's TourMind room-rate result for the direct price and `query_ota_hotel_rates` for external offers. Preserve known or previously stated occupancy. For a **new comparison** with no occupancy information, use one room, two adults and no children on both requests and state that assumption. Once the hotel and dates are known, independent price reads can run together.

Use the existing HTTP base URL. POST to `/skill/toc/query_ota_hotel_rates` on personal/public searches (omit credentials when signed out, use the active `user_key` when signed in) or `/skill/tob/query_ota_hotel_rates` with the current business `token` on business searches.

Pass `hotel_id` as a string, `check_in_date`, `check_out_date` and the same occupancy. External comparison supports `room_count=1`, `adults=1..14`, `children=0..10`, and one integer age from 0 through 17 per child in `child_ages`. TourMind room tools spell the age field `children_ages`. With zero children omit the external age field or use an empty array if supported. Never drop a child, change the adult count or split rooms to obtain a comparison.

If the endpoint does not support the requested occupancy or is unavailable, preserve the real occupancy for direct rates and briefly state the external limitation. Use only this TourMind gateway for the external lookup.

Reuse fresh results for the same hotel, stay, occupancy (including each age) and active channel. Keep account-specific direct quotes and coupons with their account. A changed stay, expired quote or explicit refresh needs a new comparison. Reading the rest of the current offers needs no new call.

Use external offers only when the response matches the requested hotel, dates and guests. Preserve each external link exactly; the TourMind room-page locale rule applies only to the direct link.

## Display in Markdown

1. Keep the hotel heading, actual hero image when available, address, dates, nights and occupancy from the usual hotel presentation. Show them once. Place the comparison at the featured hotel or in its detail reply. Localize the heading **TourMind compares prices for you**; the Simplified Chinese product label is **TourMind 为你比价**.
2. Use a table of **Platform | Total for the stay | Original currency quote**. Include TourMind's total from the existing direct pricing and coupon flow, with its own returned room-page link if available. Label the coupon basis and say “verified” only for a matching availability check. Describe the direct room, meal and cancellation terms from that quote. Never use cached hotel minimums or an OTA offer as the direct price.
3. Find the lowest external OTA via `best_ota_offer_id` in `offers`. Add up to three other available channels (prefer Agoda, Booking.com and Trip.com, skipping duplicates); label the hotel official site separately if returned. Link each displayed channel using its own complete `booking_url`. Offer the remaining results from this response; count only actual channels. On the first list, a short invitation can tell users to name another hotel for TourMind to compare.
4. External `total_price` already covers all nights. Show original USD; for a converted price use the usual display currency, mark it approximate and give the rate source/date and quote time. Without a current rate, keep original currencies. Describe any difference as a difference in displayed stay totals. External room, meal, cancellation, tax and inventory terms are confirmed on the channel page. Keep external prices out of TourMind coupon, eligibility, booking and payment calculations.
5. For `official_only`, show the official offer. For `no_quotes`, `no_comparable_offers`, `hotel_match_unverified` or an unavailable comparison service, briefly state the external result and keep the direct reply and hotel order. Suppress unverified external links. If only external quotes exist for a named hotel, show them and state direct availability separately. Opening an external link does not create a TourMind order.
