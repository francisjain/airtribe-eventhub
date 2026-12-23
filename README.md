# EventHub

A backend API for a simple event ticketing platform, built with Django and Django REST Framework.
Users can browse events, reserve seats and cancel reservations.

## How to Run

```bash
git clone <your-repo-url>
cd eventhub
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The API runs at http://127.0.0.1:8000/api/

## Endpoints

### Events
| Method | URL | Description |
|---|---|---|
| GET | /api/events/ | List all events |
| GET | /api/events/?status=upcoming | Filter events by status |
| GET | /api/events/?venue=bangalore | Filter events by venue (case-insensitive, partial match) |
| POST | /api/events/ | Create an event |
| GET | /api/events/{id}/ | Get one event |
| PUT / PATCH | /api/events/{id}/ | Update an event |
| DELETE | /api/events/{id}/ | Delete an event |

### Reservations
| Method | URL | Description |
|---|---|---|
| GET | /api/reservations/ | List all reservations |
| GET | /api/reservations/?event_id=1 | Filter reservations by event |
| POST | /api/reservations/ | Reserve seats (deducts seats from the event) |
| GET | /api/reservations/{id}/ | Get one reservation |
| POST | /api/reservations/{id}/cancel/ | Cancel a reservation (restores seats to the event) |

### Validation rules
- You must reserve at least 1 seat.
- You can only reserve seats for `upcoming` or `ongoing` events.
- You can't reserve more seats than are available. This returns 400.
- `available_seats` can't be greater than `total_seats`.

## Middleware
`RequestLoggingMiddleware` (`events/middleware.py`) logs the method, path, status code and duration of every request to the terminal.

## Design Decision
Seat deduction happens inside `ReservationSerializer.create()`, in the same method that creates the
reservation. Keeping both writes in one place means seats are never deducted without a reservation
being created. Cancelling does the reverse in a custom `@action`: it adds the seats back and marks the
reservation as cancelled, instead of deleting it, so there's still a history of bookings.

**Limitation:** if two users book the last seat at the same moment, both could pass validation before
either one saves. In production I would wrap this in `transaction.atomic()` and lock the event row with
`select_for_update()` so that only one booking succeeds.

## Screenshots
![Reservation created](screenshots/reservation_201.png)
![Overbooking](screenshots/overbooking_400.png)
![Cancellation](screenshots/cancel_200.png)


