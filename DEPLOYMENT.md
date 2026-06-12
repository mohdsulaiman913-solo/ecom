# Trendora E-Commerce - Deployment & Setup Guide

## 🚀 QUICK START - Make It Live in 5 Minutes

### Prerequisites
- GitHub account (✅ Already done - repo created)
- Vercel account (Free tier available)
- PostgreSQL database

---

## 📋 Step-by-Step Deployment

### **Step 1: Create Free PostgreSQL Database (2 minutes)**

Choose one of these options:

#### Option A: Vercel PostgreSQL (Recommended)
1. Go to https://vercel.com/dashboard
2. Click "Storage" → "Create Database" → "Postgres"
3. Follow the setup wizard
4. Copy the connection string

#### Option B: Railway.app
1. Go to https://railway.app
2. Click "New Project" → "Provision PostgreSQL"
3. Copy the connection string

#### Option C: Supabase.io
1. Go to https://supabase.com
2. Create new project
3. Go to Settings → Database → Connection String
4. Copy the connection string

**You'll get something like:**
```
postgresql://user:password@host:5432/database
```

---

### **Step 2: Deploy to Vercel (3 minutes)**

1. **Go to Vercel**
   - Visit https://vercel.com/dashboard
   - Click "Add New..." → "Project"

2. **Import Repository**
   - Click "Import Git Repository"
   - Select "GitHub"
   - Search for `ecom`
   - Click "Import"

3. **Add Environment Variables**
   - Click "Environment Variables"
   - Add these variables:

```
DATABASE_URL = your_postgresql_connection_string
JWT_SECRET = trendora-super-secret-jwt-key-2024
JWT_EXPIRE_IN = 7d
NEXTAUTH_URL = https://your-domain.vercel.app
NEXTAUTH_SECRET = trendora-nextauth-secret-key-2024
NEXT_PUBLIC_APP_URL = https://your-domain.vercel.app
NEXT_PUBLIC_API_URL = https://your-domain.vercel.app/api
NODE_ENV = production
```

4. **Deploy**
   - Click "Deploy"
   - Wait 2-3 minutes for build to complete

5. **Your Live Site**
   ```
   https://ecom-mohdsulaiman913-solo.vercel.app
   ```

---

### **Step 3: Setup Database (1 minute)**

After deployment succeeds:

1. Go to your Vercel project's "Deployments" tab
2. Click the latest deployment
3. Go to "Logs"
4. The database will auto-migrate

OR run manually via Vercel CLI:
```bash
vercel env pull
npm run db:push
npm run db:seed
```

---

## ✅ Verification Checklist

- [ ] Website loads at https://ecom-mohdsulaiman913-solo.vercel.app
- [ ] Header and footer visible
- [ ] Products display on home page
- [ ] "Shop Now" button works
- [ ] Theme toggle works (dark/light mode)
- [ ] Mobile responsive
- [ ] No console errors

---

## 🔗 Your Live Links

| Resource | URL |
|----------|-----|
| **Live Website** | https://ecom-mohdsulaiman913-solo.vercel.app |
| **GitHub Repo** | https://github.com/mohdsulaiman913-solo/ecom |
| **Vercel Dashboard** | https://vercel.com/dashboard |
| **API Health Check** | https://ecom-mohdsulaiman913-solo.vercel.app/api/health |

---

## 🎯 Next Steps (Optional Enhancements)

### 1. Add Custom Domain
```
Go to Vercel → Project Settings → Domains
Add your custom domain
```

### 2. Add Payment Gateways
- Stripe: https://stripe.com
- Razorpay: https://razorpay.com

### 3. Add Cloudinary Images
- Sign up: https://cloudinary.com
- Add credentials to environment variables

### 4. Add Monitoring
- Sentry: https://sentry.io (error tracking)
- Vercel Analytics: Built-in

---

## 🐛 Troubleshooting

**Issue: Build fails**
- Check all environment variables are set
- Verify DATABASE_URL is correct
- Check Node.js version (should be 18+)

**Issue: Products not showing**
- Verify database connection
- Run: `npm run db:seed`

**Issue: Slow loading**
- Enable Vercel caching
- Optimize images on Cloudinary
- Use database indexes

---

## 📊 Monitoring & Maintenance

### Check Deployment Status
```bash
vercel logs
```

### View Database
```bash
# Via Prisma Studio
npx prisma studio

# Or use database provider's dashboard
```

### Update Code
```bash
git push origin main
# Vercel auto-deploys on push
```

---

## 🔒 Security Tips

1. Never commit `.env.local` (use .env.example)
2. Keep dependencies updated: `npm update`
3. Use strong JWT_SECRET
4. Enable Vercel's DDoS protection
5. Monitor with Vercel Analytics

---

## 📞 Support

- **Vercel Docs**: https://vercel.com/docs
- **Next.js Docs**: https://nextjs.org/docs
- **Prisma Docs**: https://www.prisma.io/docs
- **Railway Support**: https://railway.app/support

---

## 🎉 You're Live!

Your Trendora e-commerce website is now accessible 24/7 to millions of users worldwide! 🚀

**Share your site:**
```
https://ecom-mohdsulaiman913-solo.vercel.app
```
