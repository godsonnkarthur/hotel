# DANEST HOTEL

A hotel and guest house system that runs on **GitHub Pages** with a **Firebase** backend. One copy serves many hotels, each with its own rooms, bookings, menu, staff and branding.

## Features
- **Guest website:** rooms, online booking requests, WhatsApp confirmation, and an optional restaurant menu with ordering.
- **Front desk:** a live room board (vacant, reserved, occupied), availability search, walk-in bookings, check-in and check-out, and double-booking protection.
- **Monthly calendar** of every room.
- **Housekeeping:** rooms go dirty on check-out and are marked clean by staff.
- **Payments:** record cash, Mobile Money, card or bank payments, with printable invoices and receipts.
- **Restaurant:** orders from guests, with menu management.
- **Staff roles:** manager, reception, housekeeping, kitchen, with self sign-up for invited staff.
- **Photos** for rooms and menu items: upload or take with the camera.
- **Platform owner area** with hotels and billing.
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

## Platform owner (you)
Sign in at `.../#admin` with the email in `SUPER`, then tap **Platform** in the top bar (or open `.../#platform`).
- **Hotels:** create a hotel (ID, name, manager email, plan, monthly fee, paid-until date). This also makes the manager's staff record. Open, edit, suspend or activate any hotel.
- **Billing:** record each hotel's payment (Mobile Money, bank, cash or cheque), choose how many months it covers, and the hotel's paid-until date moves forward. Print a receipt for any payment. The top shows hotels, overdue hotels, monthly recurring income and money collected this month.
- A hotel that is suspended or past its paid-until date shows "temporarily unavailable" to guests and staff. You can still open it.
- Online payment collection (Paystack and similar) is not included. Payments are recorded by you.

## How a hotel gets started
1. Create the hotel in **Platform → Hotels** with the manager's email.
2. Give the manager the link `https://YOURNAME.github.io/REPO/?h=hotel-id#admin`.
3. The manager taps **Create account**, uses that email, verifies it from their inbox, then signs in.
4. The manager sets the hotel name, colour, phone and WhatsApp number in **Settings**, then adds rooms and menu items with photos (upload from the gallery or take a photo with the camera).
5. In **Staff**, the manager adds receptionists, housekeeping and kitchen staff by email. Each person uses the same link, taps **Create account** with their email, verifies it, and signs in. They only see their own hotel and the screens for their role.

## Notes
- Photos are shrunk on the phone and stored with the room or menu item, so no paid Firebase Storage plan is needed.
- Firebase rules keep hotels separate, make only managers able to change staff, and only the platform owner able to change billing. Individual screens per role are hidden in the app but not enforced by Firebase.
- Guests cannot see which rooms are taken, so staff confirm online requests.
