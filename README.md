# DANEST HOTEL

A hotel and guest house system that runs on **GitHub Pages** with a **Firebase** backend. One copy serves many hotels, each with its own rooms, bookings, menu, staff and branding.

## Features
- **Guest website:** rooms, online booking requests, WhatsApp confirmation, and an optional restaurant menu with ordering.
- **Front desk:** a live room board (vacant, reserved, occupied), availability search, walk-in bookings, check-in and check-out, and double-booking protection.
- **Monthly calendar** of every room.
- **Housekeeping:** rooms go dirty on check-out and are marked clean by staff.
- **Payments:** record cash, Mobile Money, card or bank payments, with printable invoices and receipts.
- **Restaurant:** orders from guests, with menu management.
- **Staff roles:** manager, reception, housekeeping, kitchen.
- **Multi-hotel:** `?h=hotel-id` selects the hotel. Name, colour, hero image and highlights are set per hotel.
- **iPhone friendly:** no input zoom, safe-area support, bottom-sheet popups.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `firestore.rules` | Security rules (paste into Firebase) |
| `firebase.json` | Optional, for deploying rules with the Firebase CLI |
| `manifest.webmanifest`, `icon.svg`, `apple-touch-icon.png` | Home Screen install and icons |

## Try it first (demo mode)
Open `index.html` before adding Firebase. It runs on browser storage with sample rooms. Go to `index.html#admin` and sign in with email `demo` and password `admin`.

## Setup
1. **Firebase project:** create one at console.firebase.google.com.
2. **Authentication:** turn on the Email/Password sign-in method.
3. **Firestore Database:** create it (production mode).
4. **Web app:** Project settings → Your apps → Web. Copy the config values into `CFG` at the top of the script in `index.html`.
5. **Your login:** in Authentication → Users, add yourself. Put the same email in `SUPER` in `index.html` and in `firestore.rules` (replace `YOU@EMAIL.COM`).
6. **Rules:** Firestore → Rules, paste the contents of `firestore.rules` and publish.
7. **GitHub:** create a repository, upload all files, then Settings → Pages → deploy from the `main` branch, root folder.
8. **Authorized domain:** Firebase → Authentication → Settings → Authorized domains, add `YOURNAME.github.io`.

## Adding a hotel
1. Open `https://YOURNAME.github.io/REPO/?h=royal-palm#admin` and sign in with your `SUPER` email.
2. In **Settings**, set the hotel name, tagline, city, phone, WhatsApp number (digits only, with country code, for example `233200000000`), accent colour, hero image and highlights.
3. In **Rooms**, add each room (for example "Room 101 - Deluxe"). If the hotel has a restaurant, add the menu in **Menu**.
4. In **Staff**, add the manager, receptionists, housekeeping and kitchen staff by email. Create each person's login in Firebase Authentication → Users.
5. Give guests `https://YOURNAME.github.io/REPO/?h=royal-palm` and staff the same link ending in `#admin`.

## Notes
- Roles (reception, kitchen and so on) hide screens in the app. Firebase rules keep each hotel's data separate from other hotels but do not enforce individual roles.
- Guests cannot see which rooms are taken, so staff confirm online requests.
- Online payments and notifications (SMS or email) are not included.
