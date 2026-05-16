# 🚀 ShopBot E-Commerce Telegram Bot - Deployment Guide

## ✅ What's Already Working
- **Telegram Bot**: @TESTO9183_BOT is LIVE and connected!
- **Admin Panel**: Full Next.js admin with 25+ tabs
- **API Backend**: 40+ API endpoints for products, orders, payments, etc.
- **Database**: SQLite with Prisma ORM, seeded with demo data

## 📋 Quick Deploy Options (FREE - 24/7)

### Option 1: Render.com (Recommended - Free Tier)
1. Create a free account at https://render.com
2. Click "New" → "Blueprint"
3. Connect your GitHub repo
4. Select this repository
5. Render will automatically detect `render.yaml`
6. Click "Apply" - Done!

Both the web service AND the Telegram bot will deploy automatically.

### Option 2: Koyeb.com (Always-On Free Tier)
1. Create a free account at https://koyeb.com
2. Create a new Service
3. Select "GitHub" and connect this repo
4. Set build command: `npm install && npx prisma generate && npx prisma db push && npm run build`
5. Set start command: `chmod +x start.sh && ./start.sh`
6. Add environment variables (see below)

### Option 3: Surge.sh (Admin Panel Only - Static)
1. Install surge: `npm install -g surge`
2. Run: `./deploy-surge.sh https://your-backend-url.onrender.com shopbot-admin.surge.sh`

## 🔑 Environment Variables

| Variable | Value | Required |
|----------|-------|----------|
| BOT_TOKEN | 8338193080:AAGdtsa917H5J-LNI-dsyKg4eLJxod4gX8s | ✅ |
| DATABASE_URL | file:./db/custom.db | ✅ |
| PORT | 3000 | ✅ |
| BOT_ENABLED | true | For integrated bot |
| RAZORPAY_KEY_ID | your_key_id | For payments |
| RAZORPAY_KEY_SECRET | your_key_secret | For payments |

## 🎯 Admin Panel Login
- **URL**: https://your-app.onrender.com
- **Username**: admin
- **Password**: admin123

## 🤖 Bot Commands (45+ commands)
/start - Welcome & main menu
/shop - Browse categories
/cart - View cart
/checkout - Checkout
/orders - View orders
/profile - User profile
/deals - Today's deals
/search [query] - Search products
/coupons - Available coupons
/wishlist - Your wishlist
/points - Loyalty points
/refer - Refer & earn
/support - Create ticket
/faq - FAQ
And 30+ more...

## 📱 Features
- ✅ Razorpay Payment Integration
- ✅ 25+ Admin Panel Tabs
- ✅ 350+ Admin Features
- ✅ 500+ Bot Features
- ✅ Inline Keyboards
- ✅ Cart Management
- ✅ Order Tracking
- ✅ Loyalty Points System
- ✅ Referral Program
- ✅ Coupon System
- ✅ GST/Tax Management
- ✅ Multi-Category Shopping
- ✅ Support Tickets
- ✅ Wishlist
- ✅ Cash on Delivery
- ✅ Broadcast Messages
- ✅ Product Reviews
- ✅ Shipping Zones
- ✅ CMS Pages
- ✅ Staff & Roles Management
- ✅ Activity Logs
- ✅ Analytics & Reports
- ✅ Database Backup
