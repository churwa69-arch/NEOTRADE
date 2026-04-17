# NEOTRADE Trading Platform - PRD

## Overview
Professional Binary Options Trading Platform with AI predictions, tournaments, and complete admin controls.

## Tech Stack
- **Backend**: Python FastAPI + Socket.IO + MongoDB
- **Frontend**: React 18 + TailwindCSS + Framer Motion + Lenis
- **Charts**: TradingView Lightweight Charts
- **AI**: OpenAI GPT-5.2 (via Emergent LLM)
- **Real-time**: WebSocket for price feeds

## Design System
- **Background**: #080808 (app) / #121212 (panel) / #1A1A1A (elevated)
- **Brand**: #00BCD4 (cyan) with #26C6DA hover
- **Buy/Win**: #00BFA5 (teal green)
- **Sell/Lose**: #E53935 (red)
- **Fonts**: Outfit (headings), IBM Plex Sans (body), IBM Plex Mono (numbers)

## All Features Implemented

### Core Trading Features
- [x] Binary Options (BUY/SELL High/Low)
- [x] Touch/No Touch trading
- [x] 5-60 second expiry with countdown timer
- [x] Real-time price feeds (Forex, Crypto, Metals) - **LIVE DATA**
- [x] AI trading predictions with GPT-5.2
- [x] Platform win rate control

### Price Feeds (LIVE - April 2026)
- [x] Crypto prices via jsdelivr currency API (BTC, ETH, SOL, etc.)
- [x] Forex prices via currency API (EUR/USD, GBP/USD, etc.)
- [x] Metals prices via currency API (XAU/USD, XAG/USD)
- [x] Hero section price ticker with real-time updates

### AI Features (WORKING - April 2026)
- [x] AI Chat with GPT-5.2 (trading assistant)
- [x] AI Predictions with buy/sell confidence scores
- [x] Emergent LLM integration

### Real-time Features (April 2026)
- [x] WebSocket with auto-reconnection
- [x] Push notification service worker
- [x] Real-time trade settlement notifications

### Admin Panel
- [x] Overview dashboard with stats
- [x] User management (search, edit, balance adjust, KYC)
- [x] Deposit/Withdrawal management
- [x] Win Rate Control (platform house edge)
- [x] Tournament management
- [x] Commission structure settings
- [x] Payment settings
- [x] Broadcast notifications

### Payment System
- [x] Manual Crypto Deposit
- [x] Deposit Bonus with wagering requirements
- [x] Withdrawal requests
- [x] Stripe integration

### Additional Features
- [x] Trading Tournaments with leaderboards
- [x] Affiliate System (3-tier commissions)
- [x] Legal Pages (ToS, Privacy, Risk)
- [x] 2FA Authentication (TOTP)
- [x] KYC Document Upload
- [x] PWA Support with install prompt

## Test Accounts
| Account | Email | Password |
|---------|-------|----------|
| Admin | admin@neotrade.live | password |
| User | masteruser@gmail.com | password |

## Recent Fixes (2026-04-06)
1. ✅ Fixed crypto prices - now using jsdelivr currency API
2. ✅ Fixed hero price ticker - shows real-time live prices
3. ✅ Fixed AI Chat - working with Emergent LLM GPT-5.2
4. ✅ Fixed AI Predictions - returns buy/sell confidence
5. ✅ Improved WebSocket - better reconnection handling
6. ✅ Added Push Notifications - service worker implemented

## Pending Tasks

### P1 (High Priority)
- [ ] Session persistence improvement
- [ ] Refactor server.py into modular routes

### P2 (Medium Priority)
- [ ] SendGrid email for password reset
- [ ] S3 storage for KYC documents
- [ ] Trade history CSV/PDF export
- [ ] Affiliate payout system

### P3 (Nice to Have)
- [ ] Mobile app (React Native)
- [ ] Advanced charting indicators

## Date: 2026-04-06 (Live Prices & AI Features Fixed)

## Date: 2026-04-17 — NEOTRADE Rebrand
- Full rebrand: ORBITRADE → NEOTRADE across frontend, backend, PWA, metadata
- New logo: hexagonal "N" made of trading candles with tri-color gradient (cyan→violet→pink) + animated accent dots
- New color scheme: Electric Cyan (#22D3EE) → Violet (#8B5CF6) → Hot Pink (#EC4899) gradient
- Brand color changed: cyan #00BCD4 → violet #8B5CF6 (semantic classes preserved, all pages auto-updated)
- Buy/Sell trading colors preserved (green #00BFA5 / red #E53935) for functional trading semantics
- Credentials updated:
  - Admin: admin@neotrade.live / password
  - User: masteruser@gmail.com / password
- Old legacy accounts (admin@orbitrade.live, masteruser@orbitrade.live) automatically deleted on server startup
- Token key: renamed localStorage 'orbitrade_token' → 'neotrade_token' (backward-compatible read)

## Date: 2026-04-17 — Referral System Simplification
- Simplified affiliate/referral to DIRECT-ONLY, single-tier
- Removed: indirect commissions (level 2+), revenue share on trading profits, max levels setting
- Kept: direct commission on deposits only, referral link with ?ref= query param
- Backend changes:
  - `process_affiliate_commissions` now only handles "deposit" source, level 1 only
  - Removed `process_affiliate_commissions` call from `settle_trade` (no more revenue share on trading)
  - `CommissionStructure` pydantic model simplified to {direct_percent, active}
  - `/api/affiliate/stats` response no longer includes indirect_earned / revenue_share_earned
  - `/api/admin/commission-structure` POST only accepts direct_percent
- Frontend changes:
  - Affiliate page: 3 stat cards (Direct Referrals, Total Earned, Commission Rate)
  - Removed Indirect Commission + Revenue Share cards
  - Removed "Earn Revenue Share" step from How It Works
  - Admin Commissions tab: single "Direct Commission %" input
- Verified end-to-end: User signs up via ?ref=CODE → deposits $200 → admin approves → referrer gets exactly $20 (10%) direct commission. NO commission triggered on trading profits.
