# 🚀 Complete AI Website Builder Prompts
## Crypto Price Tracker with AdSense - All 16 Prompts Combined

---

## MASTER PROMPT - Use This First (Combines Everything)

```
Build a complete production-ready Next.js 14 crypto price comparison website with the following specifications:

=== PROJECT OVERVIEW ===
A real-time cryptocurrency price comparison platform that tracks prices across multiple exchanges and displays arbitrage opportunities. Fully multilingual (Arabic RTL + English LTR) with Google AdSense integration for monetization.

=== CORE TECHNOLOGY STACK ===
Frontend:
- Next.js 14 with TypeScript
- React 18
- Tailwind CSS (with RTL support for Arabic)
- i18next & react-i18next for translations
- Zustand for state management
- Recharts for interactive charts
- Lucide React for icons
- Framer Motion for animations
- Axios for API requests
- date-fns for date formatting

Backend:
- Next.js API routes
- CoinGecko API (free, no auth needed)
- 5-minute cache on responses

Database:
- Optional: localStorage for user preferences and watchlist
- Optional: MongoDB for storing historical data

=== DIRECTORY STRUCTURE ===
crypto-price-tracker/
├── src/
│   ├── pages/
│   │   ├── _app.tsx
│   │   ├── _document.tsx
│   │   ├── index.tsx (Home page)
│   │   ├── coin/
│   │   │   └── [id].tsx (Coin detail page)
│   │   ├── search.tsx (Search & filter page)
│   │   └── api/
│   │       ├── prices.ts
│   │       ├── coin/[id].ts
│   │       ├── exchanges.ts
│   │       └── arbitrage.ts
│   ├── components/
│   │   ├── Layout.tsx
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   ├── PriceComparison.tsx
│   │   ├── PriceChart.tsx
│   │   ├── SearchFilter.tsx
│   │   ├── AdSense.tsx
│   │   ├── LoadingSkeleton.tsx
│   │   └── ErrorBoundary.tsx
│   ├── hooks/
│   │   ├── useCrypto.ts
│   │   ├── useLanguage.ts
│   │   └── useTheme.ts
│   ├── lib/
│   │   ├── api.ts
│   │   ├── store.ts
│   │   ├── adsenseConfig.ts
│   │   ├── constants.ts
│   │   └── utils.ts
│   └── styles/
│       └── globals.css
├── public/
│   ├── locales/
│   │   ├── ar/
│   │   │   └── common.json
│   │   └── en/
│   │       └── common.json
│   └── favicon.ico
├── tailwind.config.js
├── next.config.js
├── tsconfig.json
├── package.json
├── .env.local
└── i18next.config.js

=== TRANSLATIONS (ar/common.json and en/common.json) ===

Arabic Translations (public/locales/ar/common.json):
{
  "nav": {
    "home": "الرئيسية",
    "topGainers": "أكثر الرابحين",
    "topLosers": "أكثر الخاسرين",
    "watchlist": "قائمة المراقبة",
    "settings": "الإعدادات"
  },
  "headers": {
    "cryptoName": "اسم العملة",
    "price": "السعر",
    "priceUSD": "السعر (USD)",
    "exchange": "البورصة",
    "difference": "الفرق",
    "percentDiff": "النسبة المئوية للفرق",
    "change24h": "التغير 24 ساعة",
    "volume": "حجم التداول",
    "lastUpdated": "آخر تحديث",
    "marketCap": "سقف السوق",
    "lowestPrice": "أقل سعر",
    "highestPrice": "أعلى سعر",
    "arbitrage": "فرصة تحكم"
  },
  "exchanges": {
    "binance": "بينانس",
    "coinbase": "كوين بيز",
    "kraken": "كراكن",
    "bybit": "بايبت",
    "kucoin": "كو كوين",
    "gate": "جيت",
    "huobi": "هوبي",
    "okx": "أوكس"
  },
  "buttons": {
    "refresh": "تحديث",
    "search": "بحث",
    "filter": "تصفية",
    "sort": "ترتيب",
    "addToWatchlist": "أضف إلى قائمة المراقبة",
    "removeFromWatchlist": "إزالة من قائمة المراقبة",
    "viewDetails": "عرض التفاصيل",
    "share": "مشاركة"
  },
  "filters": {
    "searchPlaceholder": "ابحث عن عملة رقمية...",
    "sortBy": "ترتيب حسب",
    "filterBy": "تصفية حسب",
    "byMarketCap": "حسب سقف السوق",
    "byPriceChange": "حسب تغير السعر",
    "byExchange": "حسب البورصة",
    "top10": "أفضل 10",
    "top50": "أفضل 50",
    "top100": "أفضل 100",
    "gainers": "الرابحين",
    "losers": "الخاسرين"
  },
  "messages": {
    "loading": "جاري التحميل...",
    "error": "حدث خطأ في التحميل",
    "noData": "لا توجد بيانات",
    "tryAgain": "حاول مرة أخرى",
    "noResults": "لم يتم العثور على نتائج",
    "errorRetry": "خطأ في جلب البيانات. حاول مرة أخرى",
    "dataUpdatedAt": "تم تحديث البيانات في"
  },
  "theme": {
    "darkMode": "الوضع الليلي",
    "lightMode": "الوضع النهاري",
    "language": "اللغة"
  },
  "hero": {
    "title": "متتبع أسعار العملات الرقمية",
    "subtitle": "قارن أسعار العملات الرقمية عبر أكثر من 8 بورصات وابحث عن فرص التحكم",
    "cryptosTracked": "عملة يتم تتبعها",
    "exchangesSupported": "بورصة مدعومة"
  },
  "sections": {
    "topGainers": "أكثر الرابحين اليوم",
    "topLosers": "أكثر الخاسرين اليوم",
    "priceComparison": "مقارنة الأسعار",
    "arbitrageOpportunities": "فرص التحكم"
  },
  "coin": {
    "rank": "الترتيب",
    "price": "السعر",
    "highest": "الأعلى",
    "lowest": "الأقل",
    "average": "المتوسط",
    "tradingVolume": "حجم التداول",
    "history": "السجل",
    "priceHistory": "سجل الأسعار"
  }
}

English Translations (public/locales/en/common.json):
{
  "nav": {
    "home": "Home",
    "topGainers": "Top Gainers",
    "topLosers": "Top Losers",
    "watchlist": "Watchlist",
    "settings": "Settings"
  },
  "headers": {
    "cryptoName": "Cryptocurrency",
    "price": "Price",
    "priceUSD": "Price (USD)",
    "exchange": "Exchange",
    "difference": "Difference",
    "percentDiff": "Percentage Difference",
    "change24h": "24h Change",
    "volume": "Volume",
    "lastUpdated": "Last Updated",
    "marketCap": "Market Cap",
    "lowestPrice": "Lowest Price",
    "highestPrice": "Highest Price",
    "arbitrage": "Arbitrage Opportunity"
  },
  "exchanges": {
    "binance": "Binance",
    "coinbase": "Coinbase",
    "kraken": "Kraken",
    "bybit": "Bybit",
    "kucoin": "KuCoin",
    "gate": "Gate.io",
    "huobi": "Huobi",
    "okx": "OKX"
  },
  "buttons": {
    "refresh": "Refresh",
    "search": "Search",
    "filter": "Filter",
    "sort": "Sort",
    "addToWatchlist": "Add to Watchlist",
    "removeFromWatchlist": "Remove from Watchlist",
    "viewDetails": "View Details",
    "share": "Share"
  },
  "filters": {
    "searchPlaceholder": "Search for a cryptocurrency...",
    "sortBy": "Sort by",
    "filterBy": "Filter by",
    "byMarketCap": "By Market Cap",
    "byPriceChange": "By Price Change",
    "byExchange": "By Exchange",
    "top10": "Top 10",
    "top50": "Top 50",
    "top100": "Top 100",
    "gainers": "Gainers",
    "losers": "Losers"
  },
  "messages": {
    "loading": "Loading...",
    "error": "Error loading data",
    "noData": "No data available",
    "tryAgain": "Try Again",
    "noResults": "No results found",
    "errorRetry": "Error fetching data. Please try again.",
    "dataUpdatedAt": "Data updated at"
  },
  "theme": {
    "darkMode": "Dark Mode",
    "lightMode": "Light Mode",
    "language": "Language"
  },
  "hero": {
    "title": "Crypto Price Tracker",
    "subtitle": "Compare cryptocurrency prices across 8+ exchanges and find arbitrage opportunities",
    "cryptosTracked": "Cryptocurrencies Tracked",
    "exchangesSupported": "Exchanges Supported"
  },
  "sections": {
    "topGainers": "Top Gainers Today",
    "topLosers": "Top Losers Today",
    "priceComparison": "Price Comparison",
    "arbitrageOpportunities": "Arbitrage Opportunities"
  },
  "coin": {
    "rank": "Rank",
    "price": "Price",
    "highest": "Highest",
    "lowest": "Lowest",
    "average": "Average",
    "tradingVolume": "Trading Volume",
    "history": "History",
    "priceHistory": "Price History"
  }
}

=== API INTEGRATION ===
Create src/lib/api.ts with:

1. fetchCryptoData():
   - Call: https://api.coingecko.com/api/v3/coins/markets
   - Parameters: vs_currency=usd, order=market_cap_desc, per_page=100, sparkline=true
   - Cache: 5 minutes
   - Return: Array of crypto objects with price, market cap, 24h change

2. fetchExchangePrices(coinId):
   - For each exchange (binance, coinbase, kraken, bybit, kucoin, gate, huobi, okx)
   - Get price from CoinGecko API
   - Calculate differences
   - Return: { exchange, price, change24h, volume, lastUpdated }

3. calculateDifferences(prices[]):
   - Find min price
   - Find max price
   - Calculate: percentage difference = ((max - min) / min) * 100
   - Identify arbitrage opportunities (>2% difference)
   - Sort by difference (highest first)

4. fetchPriceHistory(coinId, days=30):
   - Call: https://api.coingecko.com/api/v3/coins/{id}/market_chart
   - Parameters: vs_currency=usd, days=30
   - Return: Array of [timestamp, price] pairs

5. Error handling:
   - Try/catch blocks
   - Fallback to cached data if API fails
   - User-friendly error messages

All functions must have TypeScript types and be async.

=== STATE MANAGEMENT (Zustand Store) ===
Create src/lib/store.ts:

State:
- cryptoList: Crypto[] - all cryptocurrencies
- selectedCoin: Crypto | null - currently selected
- loading: boolean - API loading state
- error: string | null - error messages
- language: 'en' | 'ar' - current language
- theme: 'light' | 'dark' - theme mode
- filters: { search: string, sortBy: string, filterType: string }
- watchlist: string[] - array of coin IDs
- lastUpdated: Date - when data was last fetched

Actions:
- setCryptoList(data: Crypto[])
- setSelectedCoin(coin: Crypto | null)
- setLoading(loading: boolean)
- setError(error: string | null)
- setLanguage(lang: 'en' | 'ar')
- toggleTheme()
- setFilters(filters)
- addToWatchlist(coinId: string)
- removeFromWatchlist(coinId: string)
- refreshPrices()
- clearError()

Persistence:
- Save language, theme, watchlist to localStorage
- Hydrate from localStorage on app load

=== GOOGLE ADSENSE INTEGRATION ===

File: src/components/AdSense.tsx
```typescript
import { useEffect } from 'react';

interface AdSenseProps {
  adSlot: string;
  adFormat?: 'auto' | 'horizontal' | 'vertical' | 'rectangle';
  className?: string;
  lazy?: boolean;
}

export default function AdSense({
  adSlot,
  adFormat = 'auto',
  className = '',
  lazy = true
}: AdSenseProps) {
  useEffect(() => {
    if (typeof window !== 'undefined') {
      try {
        (window.adsbygoogle = window.adsbygoogle || []).push({});
      } catch (err) {
        console.log('AdSense error:', err);
      }
    }
  }, []);

  return (
    <div className={`my-4 ${className}`}>
      <ins
        className="adsbygoogle"
        style={{ display: 'block' }}
        data-ad-client={process.env.NEXT_PUBLIC_ADSENSE_ID}
        data-ad-slot={adSlot}
        data-ad-format={adFormat}
        data-full-width-responsive="true"
      />
    </div>
  );
}
```

File: src/lib/adsenseConfig.ts
```typescript
export const ADSENSE_PUBLISHER_ID = process.env.NEXT_PUBLIC_ADSENSE_ID || '';

export const AD_SLOTS = {
  HOME_TOP: process.env.NEXT_PUBLIC_ADSENSE_SLOT_HOME_TOP || '1234567890',
  HOME_MIDDLE: process.env.NEXT_PUBLIC_ADSENSE_SLOT_HOME_MIDDLE || '1234567891',
  HOME_BOTTOM: process.env.NEXT_PUBLIC_ADSENSE_SLOT_HOME_BOTTOM || '1234567892',
  DETAIL_TOP: process.env.NEXT_PUBLIC_ADSENSE_SLOT_DETAIL_TOP || '1234567893',
  DETAIL_SIDEBAR: process.env.NEXT_PUBLIC_ADSENSE_SLOT_DETAIL_SIDEBAR || '1234567894',
  SEARCH_TOP: process.env.NEXT_PUBLIC_ADSENSE_SLOT_SEARCH_TOP || '1234567895',
  SEARCH_MIDDLE: process.env.NEXT_PUBLIC_ADSENSE_SLOT_SEARCH_MIDDLE || '1234567896',
};

export const AD_FORMATS = {
  LEADERBOARD: 'horizontal', // 728x90
  HALF_PAGE: 'vertical', // 300x600
  MEDIUM_RECTANGLE: 'rectangle', // 300x250
  WIDE_SKYSCRAPER: 'vertical', // 160x600
  AUTO_RESPONSIVE: 'auto'
};

export const AD_PLACEMENTS = {
  HERO: 'my-4 md:my-6',
  BETWEEN_SECTIONS: 'my-8 md:my-12',
  SIDEBAR: 'sticky top-32 my-4',
  FOOTER: 'my-8 border-t pt-8'
};
```

File: next.config.js
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'assets.coingecko.com',
      },
    ],
    unoptimized: true,
  },
  swcMinify: true,
  compress: true,
};

module.exports = nextConfig;
```

Update src/pages/_document.tsx to include AdSense script:
```typescript
import { Html, Head, Main, NextScript } from 'next/document';

export default function Document() {
  const locale = 'en'; // Get from context

  return (
    <Html lang={locale} dir={locale === 'ar' ? 'rtl' : 'ltr'}>
      <Head>
        <script
          async
          src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-xxxxxxxxxxxxxxxx"
          crossOrigin="anonymous"
        ></script>
        <meta name="google-site-verification" content="xxxxxxxxxxxx" />
      </Head>
      <body>
        <Main />
        <NextScript />
      </body>
    </Html>
  );
}
```

.env.local file:
```
NEXT_PUBLIC_ADSENSE_ID=ca-pub-xxxxxxxxxxxxxxxx
NEXT_PUBLIC_ADSENSE_SLOT_HOME_TOP=1234567890
NEXT_PUBLIC_ADSENSE_SLOT_HOME_MIDDLE=1234567891
NEXT_PUBLIC_ADSENSE_SLOT_HOME_BOTTOM=1234567892
NEXT_PUBLIC_ADSENSE_SLOT_DETAIL_TOP=1234567893
NEXT_PUBLIC_ADSENSE_SLOT_DETAIL_SIDEBAR=1234567894
NEXT_PUBLIC_ADSENSE_SLOT_SEARCH_TOP=1234567895
NEXT_PUBLIC_ADSENSE_SLOT_SEARCH_MIDDLE=1234567896
```

AD PLACEMENTS:
Home Page (index.tsx):
- Top of page (728x90 or 970x90): <AdSense adSlot={AD_SLOTS.HOME_TOP} adFormat="horizontal" />
- Between hero and price table (300x250): <AdSense adSlot={AD_SLOTS.HOME_MIDDLE} adFormat="rectangle" />
- Bottom of page (728x90): <AdSense adSlot={AD_SLOTS.HOME_BOTTOM} adFormat="horizontal" />

Coin Detail Page (coin/[id].tsx):
- Top banner (728x90): <AdSense adSlot={AD_SLOTS.DETAIL_TOP} adFormat="horizontal" />
- Right sidebar (300x600, sticky): <AdSense adSlot={AD_SLOTS.DETAIL_SIDEBAR} adFormat="vertical" className={AD_PLACEMENTS.SIDEBAR} />

Search Page (search.tsx):
- Top banner (728x90): <AdSense adSlot={AD_SLOTS.SEARCH_TOP} adFormat="horizontal" />
- Middle section (300x250): <AdSense adSlot={AD_SLOTS.SEARCH_MIDDLE} adFormat="rectangle" />

=== COMPONENTS SPECIFICATIONS ===

1. Header (src/components/Header.tsx):
   - Logo: "CryptoPrices"
   - Search bar with icon
   - Language toggle (AR/EN)
   - Theme toggle (Dark/Light)
   - Last updated time
   - Manual refresh button

2. Sidebar (src/components/Sidebar.tsx):
   - Navigation items (Home, Top Gainers, Top Losers, Watchlist, Settings)
   - Hamburger menu for mobile
   - Close on mobile when route changes

3. PriceComparison (src/components/PriceComparison.tsx):
   - Table showing all cryptos
   - Columns: Name, Price, Binance, Coinbase, Kraken, Bybit, KuCoin, Gate, Huobi, OKX
   - Sortable columns
   - Color coding: green (lowest), red (highest)
   - "Best Price" badge
   - Mobile card view

4. PriceChart (src/components/PriceChart.tsx):
   - Line chart with Recharts
   - X-axis: dates (last 30 days)
   - Y-axis: price in USD
   - Multiple lines for each exchange
   - Legend and tooltip
   - Responsive sizing

5. SearchFilter (src/components/SearchFilter.tsx):
   - Search input with debounce (300ms)
   - Filter dropdowns
   - Sort options
   - Result count
   - RTL support

6. LoadingSkeleton (src/components/LoadingSkeleton.tsx):
   - Skeleton for table rows
   - Skeleton for chart
   - Animate with Framer Motion

7. ErrorBoundary (src/components/ErrorBoundary.tsx):
   - Catch errors
   - Display user-friendly messages
   - Retry button

=== PAGE SPECIFICATIONS ===

1. Home Page (src/pages/index.tsx):
   - Ad: Top (728x90)
   - Hero section with stats
   - Featured cryptos (top 5 gainers/losers)
   - Ad: Middle (300x250)
   - Main price comparison table (top 20 cryptos)
   - Arbitrage opportunities section
   - Ad: Bottom (728x90)
   - Real-time updates every 30 seconds
   - Loading skeleton while fetching

2. Coin Detail Page (src/pages/coin/[id].tsx):
   - Ad: Top banner (728x90)
   - Coin header (name, logo, price, market cap)
   - Ad: Right sidebar (300x600, sticky)
   - Exchange comparison table
   - Price history chart
   - Statistics (highest, lowest, average)
   - Trading volume trends
   - Links to exchanges
   - Add to watchlist button

3. Search Page (src/pages/search.tsx):
   - Ad: Top (728x90)
   - Search and filter section
   - Ad: Middle (300x250)
   - Results grid/table
   - Pagination
   - No results message

=== API ROUTES ===

1. src/pages/api/prices.ts:
   - GET /api/prices
   - Return top 100 cryptos with all exchange prices
   - Cache response for 5 minutes
   - CORS headers enabled

2. src/pages/api/coin/[id].ts:
   - GET /api/coin/[id]
   - Return detailed coin data
   - Include price history
   - Include all exchange prices

3. src/pages/api/exchanges.ts:
   - GET /api/exchanges
   - Return list of supported exchanges
   - Cache for 24 hours

4. src/pages/api/arbitrage.ts:
   - GET /api/arbitrage
   - Query parameters: minDifference (default 2), limit (default 20)
   - Return coins with arbitrage opportunities sorted by profit potential

All routes:
- Add error handling
- Add rate limiting
- Add CORS headers
- Return proper HTTP status codes
- Add request logging

=== STYLING & CONFIGURATION ===

Tailwind Configuration (tailwind.config.js):
- Enable dark mode with 'class' strategy
- Extend colors:
  - primary: #7C3AED (crypto purple)
  - success: #10B981 (green)
  - danger: #EF4444 (red)
  - accent: #F59E0B (orange)
- Extend spacing for crypto spacing patterns
- Configure RTL for Arabic

Global Styles (src/styles/globals.css):
- Reset default styles
- Configure RTL direction based on language
- Smooth transitions
- Custom scrollbar
- Print styles
- Dark mode overrides
- AdSense ad styling for dark mode

i18next Configuration (i18next.config.js):
- Backend: file-based (public/locales)
- Fallback language: English
- Debug mode for development
- Interpolation and pluralization

=== RESPONSIVE DESIGN ===
Mobile (< 640px):
- Single column layout
- Full-width cards
- Hamburger menu for navigation
- Stacked sidebar ads
- Touch-friendly buttons (44x44px minimum)

Tablet (640-1024px):
- Two column layout
- Sidebar visible
- Medium-sized ads

Desktop (> 1024px):
- Three column layout with sidebar
- Full sidebar visible
- Optimized ad placements
- Sticky header

=== PERFORMANCE OPTIMIZATION ===
- Image lazy loading
- Code splitting per route
- Next.js Image component for crypto logos
- Cache API responses for 5 minutes
- Debounce search (300ms)
- Intersection Observer for ads below fold
- Service Worker for offline support (optional)
- Gzip compression enabled

=== ADDITIONAL FEATURES ===
- Watchlist functionality (localStorage)
- Dark/Light theme toggle
- Bilingual support (Arabic/English)
- Real-time price updates
- Price alerts (optional)
- Social sharing buttons
- SEO optimization with meta tags
- Open Graph tags for social sharing
- Sitemap generation

=== DEPLOYMENT ===
- Optimized for Vercel deployment
- Environment variables for all secrets
- Zero downtime deployments
- CDN for static assets
- Database optional (for historical data)

Generate all necessary files including:
- Complete component code with TypeScript
- All utility functions
- API routes with error handling
- Configuration files
- Translation files
- Global styles
- Environment template
- README with setup instructions

Ensure the website is production-ready, fully functional, and mobile-responsive.
```

---

## ✅ HOW TO USE THESE PROMPTS

### **Step 1: Go to Bolt.new**
- Visit https://bolt.new
- Sign in with your Google account (free)

### **Step 2: Paste the Master Prompt**
Copy the entire "MASTER PROMPT" section above and paste it into Bolt.new

### **Step 3: Watch the AI Build**
- Wait 3-5 minutes
- Watch the live preview build in real-time
- See the website appear on the right side

### **Step 4: Download the Project**
- Click "Download" or "Export"
- Save as ZIP file

### **Step 5: Push to GitHub**
```bash
# Extract the downloaded files
cd crypto-price-tracker

# Initialize git (if not already done)
git init
git add .
git commit -m "Initial crypto price tracker project"
git branch -M main
git remote add origin https://github.com/Bofares89/crypto-price-tracker.git
git push -u origin main
```

### **Step 6: Setup Google AdSense**
1. Go to https://adsense.google.com
2. Sign in with your Google account
3. Click "Sign up now"
4. Enter your website URL
5. Wait for approval (2-7 days)
6. Once approved:
   - Get your Publisher ID (ca-pub-xxxxxxxx)
   - Create ad slots for each placement
   - Copy slot IDs

### **Step 7: Add Environment Variables**
Create `.env.local` in project root:
```
NEXT_PUBLIC_ADSENSE_ID=ca-pub-xxxxxxxxxxxxxxxx
NEXT_PUBLIC_ADSENSE_SLOT_HOME_TOP=1234567890
NEXT_PUBLIC_ADSENSE_SLOT_HOME_MIDDLE=1234567891
NEXT_PUBLIC_ADSENSE_SLOT_HOME_BOTTOM=1234567892
NEXT_PUBLIC_ADSENSE_SLOT_DETAIL_TOP=1234567893
NEXT_PUBLIC_ADSENSE_SLOT_DETAIL_SIDEBAR=1234567894
NEXT_PUBLIC_ADSENSE_SLOT_SEARCH_TOP=1234567895
NEXT_PUBLIC_ADSENSE_SLOT_SEARCH_MIDDLE=1234567896
```

### **Step 8: Deploy to Vercel**
1. Go to https://vercel.com
2. Sign in / Sign up
3. Click "Add New" → "Project"
4. Select your GitHub repo
5. Add environment variables from `.env.local`
6. Click "Deploy"
7. Wait for deployment to complete

### **Step 9: Configure AdSense**
1. Go back to AdSense console
2. Add your Vercel domain
3. Let Google crawl your site
4. Ads will appear within 24 hours

### **Step 10: Monitor & Earn**
- Check AdSense dashboard for earnings
- Monitor CTR and impressions
- Optimize ad placements based on performance

---

## 🎯 ALTERNATIVE AI BUILDERS

If Bolt.new doesn't work, try:

### **Replit** (https://replit.com)
1. Sign up free
2. Click "Create" → "Import from GitHub"
3. Paste: `https://github.com/Bofares89/crypto-price-tracker`
4. Open Replit AI (Ctrl+K)
5. Paste master prompt
6. Click "Run" to deploy

### **Vercel v0** (https://v0.dev)
1. Sign up free
2. Paste each prompt individually
3. Let it generate components
4. Copy code to your project

### **Claude AI** (https://claude.ai)
1. Go to claude.ai (free tier available)
2. Paste master prompt
3. Let it generate all files in artifacts
4. Download generated code
5. Push to GitHub

---

## 📊 EXPECTED FEATURES

✅ Real-time crypto prices from CoinGecko API  
✅ Compare prices across 8 exchanges  
✅ Calculate arbitrage opportunities  
✅ Arabic (RTL) and English (LTR) support  
✅ Dark/Light theme toggle  
✅ Search and filter functionality  
✅ Price history charts  
✅ Watchlist feature  
✅ Mobile responsive design  
✅ Google AdSense integration (5 ad placements)  
✅ Fast performance (Next.js optimized)  
✅ SEO ready  
✅ Production deployment ready  

---

## 💰 AdSense Earning Potential

- Estimated RPM: $5-15 per 1000 impressions (depends on traffic location)
- CPM: $10-30 depending on traffic
- With 10,000 monthly visitors: $50-150/month
- Scale to 100,000 visitors: $500-1,500/month

**Pro tip:** Focus on US/UK traffic for higher CPM!

---

## 🚀 QUICK START SUMMARY

1. Open https://bolt.new
2. Copy-paste the **Master Prompt** above
3. Download when done
4. Push to GitHub
5. Deploy to Vercel
6. Apply for AdSense
7. Add environment variables
8. Done! Website is live 🎉

---

**Need help? Use Bolt.new - it's the easiest!**
