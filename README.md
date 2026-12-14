# Crypto Wallet Demo

A responsive, mobile-friendly cryptocurrency wallet interface built with HTML, CSS, and JavaScript.

## Overview

This project provides a wallet-style dashboard for displaying cryptocurrency balances, token information, transaction history, and wallet activity.

## Supported Tokens

| Token | Symbol | Displayed Balance |
|---|---|---:|
| Tether | USDT | $150,000.00 |
| TRON | TRX | $0.00 |
| Polygon | POL | $6.88 |

## Features

- Dark-themed wallet dashboard.
- Responsive mobile-first interface.
- Cryptocurrency logos.
- Token balance display.
- Interactive token details.
- Recent transaction history.
- Transaction details modal.
- Bottom navigation.
- Toast notifications.
- Send, Deposit, Swap, and Buy interface shortcuts.
- Polygon PoS network information.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- External cryptocurrency logo resources.

## Project Structure

```text
crypto-wallet/
│
├── index.html
└── README.md
```

## Installation

1. Create a project folder named `crypto-wallet`.
2. Create an `index.html` file.
3. Paste the wallet HTML code into `index.html`.
4. Create another file named `README.md`.
5. Paste this documentation into `README.md`.
6. Open `index.html` in your browser.

## Polygon Configuration

The Polygon token is configured with:

- Name: Polygon
- Symbol: POL
- Displayed USD balance: $6.88
- Displayed token quantity: 6.88 POL
- Network: Polygon PoS

Polygon logo resource:

https://cryptologos.cc/logos/polygon-matic-logo.svg?v=040

## Customization

You can modify the token information in the JavaScript `coins` object.

Example:

```javascript
POL: {
  name: "Polygon",
  symbol: "POL",
  balance: "$6.88",
  token: "6.88 POL",
  network: "Polygon PoS"
}
```

You can also customize the interface colors using the CSS variables inside `:root`.

## Important Notice

This project is a frontend demonstration.

- Displayed balances are sample values.
- Transaction records are demonstration data.
- No actual cryptocurrency is stored or transferred.
- No live blockchain verification is implemented.
- The interface does not independently connect to a wallet provider.

The Send, Deposit, and Swap shortcuts link to separately configured external pages.

## Deployment

You can deploy this project using:

- GitHub Pages
- Vercel
- Netlify
- Traditional web hosting
- Hostinger public_html directory

For traditional hosting, upload `index.html` and `README.md` into your project directory.

## License

For personal demonstration and development purposes.
