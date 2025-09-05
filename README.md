# EcoShop - Sustainable E-commerce Platform

A modern, sustainable e-commerce platform built with Next.js, featuring eco-friendly products, environmental impact tracking, and secure payment processing.

## 🌱 Features

### Core E-commerce Features
- **Product Catalog** - Browse eco-friendly products with detailed descriptions
- **Shopping Cart** - Add, remove, and modify cart items
- **Secure Checkout** - Stripe payment integration for secure transactions
- **Order Management** - Track orders and order history
- **User Authentication** - Account creation and management
- **Product Search & Filtering** - Find products by category, price, and sustainability metrics

### Sustainability Features
- **Environmental Impact Tracking** - See your carbon footprint reduction
- **Sustainability Metrics** - Product eco-ratings and certifications
- **Carbon Offset Calculator** - Automatic carbon offset for purchases
- **Eco-friendly Packaging** - Sustainable shipping options
- **Impact Dashboard** - Personal sustainability statistics

### Admin Features
- **Admin Dashboard** - Comprehensive management interface
- **Product Management** - Add, edit, and manage product inventory
- **Order Processing** - Handle orders and shipping
- **Analytics** - Sales and sustainability metrics
- **User Management** - Customer account management

## 🚀 Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Smooth animations
- **React Hook Form** - Form management
- **Zustand** - State management

### Backend & Database
- **Next.js API Routes** - Server-side API endpoints
- **PostgreSQL** - Relational database with Prisma ORM
- **NextAuth.js** - Authentication solution
- **Stripe** - Payment processing
- **Uploadthing** - Image upload handling

### Deployment & Tools
- **Vercel** - Frontend deployment
- **Supabase** - Database hosting
- **ESLint & Prettier** - Code formatting
- **Husky** - Git hooks

## 🛠️ Installation

### Prerequisites
- Node.js 18+ 
- PostgreSQL database
- Stripe account
- Git

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/rishav1708/ecoshop-ecommerce.git
   cd ecoshop-ecommerce
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env.local` file:
   ```bash
   # Database
   DATABASE_URL="postgresql://username:password@localhost:5432/ecoshop"
   
   # NextAuth
   NEXTAUTH_SECRET="your-nextauth-secret"
   NEXTAUTH_URL="http://localhost:3000"
   
   # Stripe
   STRIPE_SECRET_KEY="sk_test_..."
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_..."
   STRIPE_WEBHOOK_SECRET="whsec_..."
   
   # Upload
   UPLOADTHING_SECRET="sk_live_..."
   UPLOADTHING_APP_ID="your-app-id"
   
   # Email
   EMAIL_SERVER_HOST="smtp.gmail.com"
   EMAIL_SERVER_PORT="587"
   EMAIL_SERVER_USER="your-email@gmail.com"
   EMAIL_SERVER_PASSWORD="your-app-password"
   EMAIL_FROM="noreply@ecoshop.com"
   ```

4. **Database Setup**
   ```bash
   npx prisma migrate dev
   npx prisma db seed
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Access the application**
   - Frontend: http://localhost:3000
   - Admin Dashboard: http://localhost:3000/admin

## 🌍 Sustainability Impact

### Environmental Features
- **Carbon Footprint Calculation** - Automatic calculation for each product
- **Sustainable Packaging** - Eco-friendly shipping options
- **Local Sourcing** - Priority for locally-sourced products
- **Recycling Programs** - Product return and recycling initiatives

### Impact Metrics
- Trees saved through purchases
- Plastic waste reduction
- Carbon emissions prevented
- Water conservation achieved

## 📁 Project Structure

```
ecoshop-ecommerce/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── (auth)/            # Authentication pages
│   │   ├── (shop)/            # Main shopping pages
│   │   ├── admin/             # Admin dashboard
│   │   ├── api/               # API routes
│   │   └── globals.css        # Global styles
│   ├── components/            # Reusable React components
│   │   ├── ui/               # Base UI components
│   │   ├── forms/            # Form components
│   │   ├── layout/           # Layout components
│   │   └── product/          # Product-specific components
│   ├── lib/                  # Utility functions and configurations
│   ├── hooks/                # Custom React hooks
│   ├── store/                # Zustand store definitions
│   ├── types/                # TypeScript type definitions
│   └── utils/                # Helper functions
├── prisma/                   # Database schema and migrations
├── public/                   # Static assets
└── tests/                   # Test files
```

## 🛒 Key Pages

- **Homepage** (`/`) - Featured products and sustainability mission
- **Products** (`/products`) - Product catalog with filtering
- **Product Detail** (`/products/[id]`) - Individual product pages
- **Cart** (`/cart`) - Shopping cart management
- **Checkout** (`/checkout`) - Secure payment processing
- **Account** (`/account`) - User profile and order history
- **Impact** (`/impact`) - Personal sustainability dashboard
- **Admin** (`/admin`) - Administrative interface

## 💳 Payment Integration

### Stripe Features
- Secure payment processing
- Multiple payment methods (card, Apple Pay, Google Pay)
- Subscription support for recurring purchases
- Automatic tax calculation
- Invoice generation

### Security
- PCI DSS compliance
- Encrypted payment data
- Secure checkout flow
- Fraud detection

## 🎨 Design System

### Brand Colors
- Primary: Green (#10b981)
- Secondary: Earth tones
- Accent: Natural colors

### Components
- Sustainable product cards
- Environmental impact indicators
- Carbon footprint displays
- Eco-certification badges

## 📊 Analytics

### Business Metrics
- Sales performance
- Product popularity
- Customer lifetime value
- Conversion rates

### Sustainability Metrics
- Environmental impact per order
- Carbon offset totals
- Sustainable product adoption
- Packaging waste reduction

## 🚀 Deployment

### Production Deployment

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Deploy to Vercel**
   ```bash
   vercel deploy --prod
   ```

3. **Environment Variables**
   Set all environment variables in Vercel dashboard

4. **Database Migration**
   ```bash
   npx prisma migrate deploy
   ```

## 🧪 Testing

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run E2E tests
npm run test:e2e
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Sustainable product suppliers
- Environmental impact calculation APIs
- Open-source community contributions

---

**Live Demo:** [https://ecoshop-ecommerce-live.vercel.app](https://ecoshop-ecommerce-live.vercel.app)  
**GitHub:** [https://github.com/rishav1708/ecoshop-ecommerce](https://github.com/rishav1708/ecoshop-ecommerce)

Made with 🌱 for a sustainable future
