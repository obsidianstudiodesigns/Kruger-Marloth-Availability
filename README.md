# Kruger Marloth availability

Booked dates for the calendars on https://krugermarlothservicesbookings.co.za/. The owner's dashboard writes these files, so don't edit them by hand.

- `availability.json`: booked date ranges per property. It holds no names, contact details or other guest information.
- `access.json`: the dashboard sign-in. It is encrypted (AES-256-GCM) and only the owner's password opens it.

All bookings and guest records are stored somewhere else, in a private repository.
