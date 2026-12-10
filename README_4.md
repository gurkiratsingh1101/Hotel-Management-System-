# Hotel Management System

A working hotel front-desk console built as a software-testing project. It runs in the browser from a single HTML file, with no build step and no backend, and it enforces the business rules of the ER model it is based on.

## Features

- **Dashboard:** occupancy, arrivals, departures, payments received, and a 14-day stay calendar.
- **Reservations:** multi-room bookings, check in, check out, cancel, and balance due.
- **Rooms:** room types, room inventory, maintenance status, and availability search.
- **Guests:** registration with unique email and phone validation.
- **Payments:** installments with pending, success, failed and refunded states.
- **Housekeeping:** checking out a guest creates a cleaning task. Completing it frees the room.
- **Test Lab:** runs the 35 test cases (TC01 to TC35) live against the same rules.

## Business rules enforced

| Area | Rule |
| --- | --- |
| Guest | Email is required, valid and unique. Phone is 10 digits when given. |
| Reservation | Check-out is after check-in. At least one adult and one room. Children cannot be negative. |
| Availability | No double booking for overlapping stays. Back-to-back stays are allowed. Cancelled stays free the room. |
| Capacity | Room occupancy cannot exceed the room type maximum. |
| Rate | The nightly rate is stored at booking time and does not change later. |
| Payment | Amount greater than 0. Method and status are allowed values. Transaction reference is unique. |
| Housekeeping | Tasks move pending, in progress, completed. `completed_at` is set only on completed tasks. |
| Integrity | A guest, room, room type or employee that is still referenced cannot be deleted. |

## Run it

Open `index.html` in any modern browser. Data is saved in the browser's local storage. Use "Reset demo data" on the dashboard to restore the sample data.

To serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Testing

The Test Lab tab executes 35 test cases covering guest, room, reservation, availability, capacity, rate, payment, housekeeping, employee and delete rules. Each case starts from a fresh copy of the demo data and shows the actual result next to the expected one.

## Technology

HTML, CSS and plain JavaScript. No libraries and no external requests.
