# Google Flights Search Skill

Search for flights using real-time web data. Given origin, destination, dates, and constraints, research available flights and return structured results.

## When to use

Invoke when the user asks for flight options between two cities for specific dates, with any combination of:
- Baggage type (carry-on only, checked bag, etc.)
- Stops preference (direct only, max 1 stop, etc.)
- Cabin class (economy, business)
- Passenger count

## How to execute

1. **Identify IATA codes** for origin and destination airports
2. **Determine day of week** for the travel dates — critical for low-cost carriers that operate on specific days only
3. **Check schedule transition**: if dates fall near the last Sunday of October (IATA S→W) or last Sunday of March (W→S), note the schedule change
4. **Research carriers and schedules** using WebFetch/WebSearch:
   - `info.flightmapper.net/route/<Airline>_<IATA>_<Origin>_<Dest>` — structured schedule data
   - `flightconnections.com/flights-from-<origin>-to-<dest>` — operating days and times
   - `bologna-airport.it` / destination airport site — official timetables
5. **Fetch live prices** with Ryanair/easyJet APIs or booking aggregators (Kayak, Momondo, eDreams)
6. **Note baggage policy**: Ryanair basic fare = personal item only; cabin bag (55x40x20cm, ~10kg) requires Priority add-on (~€6–25 depending on route/date)

## Key data sources

| Source | Best for |
|--------|----------|
| `info.flightmapper.net` | Structured schedule: flight number, days, times, validity |
| `flightconnections.com` | Quick carrier/frequency overview |
| `ryanair.com/api/booking/v4/…` | Live availability (may return 409 if sessions needed) |
| Airport official site | Confirmed timetable PDFs |
| Kayak / Momondo | Multi-carrier price comparison |

## Output format

```
## Voli [ORIGIN] → [DEST] — [DATE_OUT] → [DATE_IN]
Filtri: [diretti | max N scali] · [solo bagaglio a mano | bagaglio incluso]

### Andata: [DATE_OUT] ([day of week])
| # | Compagnia | Volo | Partenza | Arrivo | Durata | Prezzo stimato |
|---|-----------|------|----------|--------|--------|----------------|
| 1 | Ryanair   | FR … | HH:MM    | HH:MM  | Xh Ym  | ~€XX           |

### Ritorno: [DATE_IN] ([day of week])
| # | Compagnia | Volo | Partenza | Arrivo | Durata | Prezzo stimato |
|---|-----------|------|----------|--------|--------|----------------|
| 1 | Ryanair   | FR … | HH:MM    | HH:MM  | Xh Ym  | (incluso sopra)|

### Note bagaglio
[Carrier-specific baggage policy for the requested bag type]

### Prenota
[Direct booking links]
```

## IATA schedule boundaries (2026)

- **Summer S26**: 29 March 2026 – 25 October 2026
- **Winter W26/27**: 26 October 2026 – 28 March 2027

Flights in the final week of a season (typically last Mon–Sat before the schedule boundary) may have reduced frequency. Always cross-check if travel dates fall in this transition window.
