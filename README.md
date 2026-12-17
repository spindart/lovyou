# LovYou Couple Pages

- Integrated product with Stripe
- Unlock custom page after successful payment
- qrcode generated to website
- custom page generator
- unit tests

# LovYou

LovYou is a platform to create personalized couple pages, with a relationship time counter, photos, special message, music, and QR Code. After payment via Stripe, the page is unlocked and can be shared with your loved one.

## ✨ Features

- Stripe integration for secure payments
- Personalized page generator for each couple
- Automatic page unlock after payment
- QR Code generation for easy sharing
- Upload photos and add a custom message
- YouTube music support (premium plan)
- Multi-language support (pt/en)
- Unit tests with Jest and Testing Library

## 🚀 Technologies

- Next.js 14
- React 18
- TypeScript
- TailwindCSS
- Stripe API
- Firebase (Firestore)
- Jest & Testing Library

## 🛠️ Getting Started

1. Install dependencies:
	```bash
	npm install
	# or
	yarn install
	```
2. Configure environment variables (`.env.local`) for Stripe and Firebase.
3. Run the development server:
	```bash
	npm run dev
	# or
	yarn dev
	# or
	pnpm dev
	# or
	bun dev
	```
4. Open [http://localhost:3000](http://localhost:3000)

## 🧪 Running Tests

```bash
npm run test
# or
yarn test
```

## 📦 Production Build

```bash
npm run build
npm start
```

## 📄 License

MIT
