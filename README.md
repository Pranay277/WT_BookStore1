# Book Bags — Online Book Store

A static front-end web application for an online bookstore built with plain HTML, CSS, and vanilla JavaScript. No build step, framework, or backend is required.

The interface uses a warm, literary bookstore theme — parchment backgrounds, espresso-brown headers, antique-gold and terracotta accents, and serif typography — shared across every page through `theme.css`.

## Pages

| File | Description |
| --- | --- |
| `index.html` | Home page with top/secondary navigation, banner, book search bar, and a grid of featured books with ratings, prices (₹), and Cart / Buy Now buttons. |
| `bookscatlog.html` | Book catalog with a category filter sidebar (Novels, Movies, Comics, Mangas, Bio / Auto Biographs) and the full book grid. |
| `cart.html` | Shopping cart table showing items, quantities, prices, total, remove links, and a "Proceed to Payment" button. |
| `payment.html` | Payment form supporting Credit Card (16-digit number, MM/YY expiry, 3–4 digit CVV) and UPI ID, with client-side validation. |
| `ordercon.html` | Order confirmation screen with order ID, shipping address, and ordered items. |
| `userlogin.html` | Login form with inline validation and a link to sign up. |
| `SignUp.html` | Registration form (username, email, password, confirm password) with validation. |
| `profile.html` | User profile showing personal details, order history, and Edit Profile / Logout / Back to Home buttons. |

## Features

- Bookstore-themed UI with a shared `theme.css` (warm parchment palette, serif type, styled nav/cards/buttons/tables).
- Responsive book grids with cover images, star ratings, and INR (₹) pricing.
- Category-based catalog layout with a sidebar filter (checkbox UI).
- Client-side form validation for login, sign up, and payment using regular expressions.
- Multi-page navigation flow: Home → Catalog → Cart → Payment → Order Confirmation.

## Project Structure

```text
.
├── index.html
├── bookscatlog.html
├── cart.html
├── payment.html
├── ordercon.html
├── userlogin.html
├── SignUp.html
├── profile.html
├── theme.css
└── images/
    ├── autobiographs and bio graphs/
    ├── mangas/
    ├── movies/
    └── random shit/
```

Book cover and banner images live under `images/` (31 files across four folders).

## Theme

The visual style is centralized in `theme.css` and applied to all pages:

- Palette: parchment `#f6efe4`, surface `#fffdf8`, espresso `#3b2416`, terracotta `#8b3a2b`, antique gold `#c08a3e`.
- Typography: Georgia/serif for a classic bookshop feel.
- Shared components: dark header with gold branding, terracotta nav buttons, warm book cards, and consistent form/table styling.

## Getting Started

Open `index.html` directly in a browser, or serve the folder locally, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Notes

- This is a static UI prototype: cart, login, sign-up, and order data are hardcoded and not persisted to a server or database.
- Some navigation links (New Release, Favorites, My Purchase, Edit Profile, Cart / Buy Now buttons) are placeholders (`#`).
- Form validation runs in the browser only; no real payment processing is performed.
- `bookscatlog.html` keeps its original filename (typo) to avoid breaking existing links.
