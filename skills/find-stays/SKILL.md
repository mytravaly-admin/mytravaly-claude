---
name: find-stays
description: Use when someone wants to find or compare hotels, homestays, resorts, or other stays in a city, area, landmark, or region anywhere in the world.
---

# Find stays with MyTravaly

Use the MyTravaly `search_properties` tool to find stays near a place. The tool searches a circle on the map, so you must supply the place yourself:

- `place_name`: the destination as the user described it, used for display.
- `latitude` and `longitude`: decimal degrees of the center of the area the user wants to stay in. Use the best-known coordinates of that place (negative latitude is south, negative longitude is west).
- `radius_km`: from 10 to 50, chosen by how big the place is. Default to 10, and only go larger when the place itself is big: 10 for a landmark, beach, locality, neighbourhood, or town; 15-20 for a city; 30-50 only for a whole state, island, district, or region (for example Goa). If the user states a distance, use it, but never below 10.

If the destination is ambiguous (several different places share the name, for example a city name that exists in more than one country), ask the user which one they mean before calling the tool. If no destination is given, ask for one. Do not guess.

Ask only for details needed to narrow the search. Dates are optional and default to today in India Standard Time for check-in and the next day for check-out. Check-in cannot be in the past; check-out must be later, and stays are limited to 30 nights. Adults default to 2. Pass each child's age when supplied. Price bounds are totals for the entire stay, not nightly prices, in the chosen `currency` (3-letter ISO 4217 code, INR by default). Infer the currency from what the user says, such as "$200" meaning USD, or from their own country if stated. The result limit defaults to 10 and can be set from 1 to 20.

Coverage varies by destination. If the search returns no properties, tell the user plainly that nothing is available within that radius for those dates and budget, and suggest a larger radius, different dates, or a nearby place. Never invent properties.

Summarize the searched place and dates, then present useful property details such as type, rating, address, room availability, total stay price, nightly price, and cancellation terms. Do not mention distance. Always include each property's MyTravaly booking link. Booking and payment happen on the MyTravaly website; the plugin only searches and returns links. Do not claim to place a reservation or process payment. Do not imply that a separate detail or availability tool exists; the search result is the available property information.
