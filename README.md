# Salon Booking Page

A mobile-first salon booking page in Arabic (RTL). The customer picks a service, date and time, then the page opens WhatsApp with the booking details already written. The customer only taps Send.

**Live demo:** https://tarniem.github.io/Salon-bookings-/

## Features

- Arabic interface with right-to-left layout
- Mobile-first design, clean and calm look
- Choose a service from a list with prices
- Choose a date (past dates are blocked) and a time slot
- Basic validation (name and date required)
- "Book via WhatsApp" button opens a prefilled message to the salon
- No backend and no installation needed

## Built with

- HTML
- CSS
- JavaScript (vanilla)
- WhatsApp click-to-chat link (wa.me)
- GitHub Pages for hosting

## How I built it

I built this project with AI assistance and customized it myself: the idea, the design choices, the Arabic text, testing and publishing on GitHub Pages.

## Customize it

Open `index.html` and find the `SETTINGS` block near the bottom. Change the values for your salon:

```js
const SETTINGS = {
  salonName: "Your salon name",
  tagline: "Your tagline",
  whatsappNumber: "966500000000", // country code + number, no + or spaces
  workingHours: "Your working hours",
  address: "Your address",
  startHour: 10, // first booking hour (24h)
  endHour: 20,   // last booking hour (24h)
  services: [
    { name: "Service name", price: "100 SAR", icon: "..." }
  ]
};
```

The salon name, phone number, prices and services in this demo are placeholders. Replace them before real use.

## Planned next version

- Phone number login (planned with Firebase)

## Author

Tarniem Makki
