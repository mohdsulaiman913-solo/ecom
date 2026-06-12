# Trendora - Premium E-Commerce Platform

> A modern, production-ready e-commerce website built with Next.js 15, React, TypeScript, and Tailwind CSS.

## 🚀 Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript, Tailwind CSS
- **Database**: PostgreSQL with Prisma ORM
- **Payment**: Stripe & Razorpay
- **Image Storage**: Cloudinary
- **Authentication**: JWT & NextAuth.js
- **Features**: PWA, Dark/Light Mode, SEO Optimized

## 📋 Features

### Customer Features
- ✅ Modern Hero Banner with Featured Products
- ✅ Advanced Product Catalog with Filters
- ✅ Real-time Search with Auto Suggestions
- ✅ Shopping Cart & Wishlist
- ✅ Multiple Payment Methods (Stripe, Razorpay, COD, UPI)
- ✅ Order Management & Tracking
- ✅ User Reviews & Ratings
- ✅ Loyalty Points System
- ✅ Referral Program
- ✅ Live Chat Support

### Admin Panel
- ✅ Dashboard with Analytics
- ✅ Product Management
- ✅ Order Management
- ✅ Customer Management
- ✅ Marketing Tools & Discounts
- ✅ Content Management

### Multi-Vendor Support
- ✅ Vendor Registration & Dashboard
- ✅ Product Management
- ✅ Sales Analytics
- ✅ Commission & Payout System

## 🛠️ Installation

```bash
# Clone repository
git clone https://github.com/mohdsulaiman913-solo/ecom.git
cd ecom

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env.local

# Setup database
npm run db:push
npm run db:seed

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser.

## 📦 Project Structure

```
ecom/
├── src/
│   ├── app/              # Next.js app directory
│   ├── components/       # React components
│   ├── pages/           # API routes
│   ├── lib/             # Utilities and helpers
│   ├── types/           # TypeScript types
│   ├── hooks/           # Custom React hooks
│   ├── styles/          # Global styles
│   └── utils/           # Helper functions
├── prisma/
│   ├── schema.prisma    # Database schema
│   └── seed.ts          # Seed data
├── public/              # Static assets
└── docs/                # Documentation
```

## 🚀 Deployment

### Deploy to Vercel

1. Push code to GitHub
2. Connect repo to [Vercel](https://vercel.com)
3. Set environment variables
4. Deploy

### Deploy to Railway/Render

```bash
npm run build
npm start
```

## 📄 License

MIT License - see LICENSE file for details

## 👨‍💻 Author

Mohd Sulaiman - [@mohdsulaiman913](https://github.com/mohdsulaiman913-solo)
