You are a senior full-stack SaaS architect, senior Next.js engineer, senior backend engineer, and senior product designer.

Build a production-grade enterprise Media Buying Dashboard SaaS platform for professional media buyers, agencies, and e-commerce brands.

Important: This is a large SaaS build. Implement it in phases, but create the full architecture from the beginning. Prioritize a working production-grade MVP first, then scaffold the advanced systems cleanly.

STACK:
- Next.js 15 App Router
- React
- TypeScript
- TailwindCSS
- Node.js
- PostgreSQL
- Prisma ORM
- Supabase Realtime
- Redis caching
- Recharts
- Framer Motion
- JWT Authentication
- WebSockets
- Docker
- Zod validation
- React Hook Form

DESIGN:
- Premium modern UI inspired by Triple Whale, Hyros, Shopify Analytics, Northbeam
- Dark/Light mode
- Fully mobile responsive
- Sidebar navigation
- Animated charts and widgets
- Glassmorphism cards
- Advanced filters
- Multi-language-ready structure

AUTH:
- Register/Login
- Google Login architecture
- JWT session handling
- RBAC
- Workspace permissions
- Team member invites
- Agency owner/admin/editor/viewer/client viewer roles

PLATFORM INTEGRATIONS:
- Meta Ads API
- TikTok Ads API
- Google Ads API
- Snapchat Ads API
- LinkedIn Ads API
- Shopify API
- WooCommerce API
- GA4
- Stripe

Create clean adapter/service classes for each platform. Use mock mode for local development. Never hardcode real secrets.

REAL-TIME:
- Live spend tracking
- Real-time ROAS
- Live purchases/leads
- Auto refresh every 5-15 minutes
- Realtime alerts
- WebSocket/Supabase Realtime update architecture

MAIN DASHBOARD METRICS:
- Total Spend
- Total Revenue
- ROAS
- MER
- CPA
- CPC
- CTR
- CPM
- CAC
- AOV
- Conversion Rate
- Net Profit
- Profit Margin
- Break-even ROAS
- Refund Rate
- Customer Lifetime Value

CAMPAIGN ANALYTICS:
- Campaign comparison
- Adset comparison
- Ad comparison
- Dynamic filters
- Trend charts
- Top/worst performers
- Budget pacing
- Scaling opportunities
- Campaign objectives analysis

CREATIVE ANALYTICS:
- Winning creatives detector
- Creative fatigue detection
- Hook rate
- Thumbstop ratio
- CTR analysis
- Creative score system
- AI recommendations
- Best creatives leaderboard
- UGC tracking
- Video performance tracking

AI FEATURES:
- AI performance analysis
- AI scaling recommendations
- AI budget allocation
- AI anomaly detection
- AI daily reports
- AI optimization suggestions
- Predictive analytics
- Forecasting system
- Smart recommendation engine

Build deterministic rule-based logic first, then make it ready for LLM integration.

ALERTS:
- Spend spikes
- ROAS drops
- Pixel issues
- Ad rejection
- Learning limited
- Budget exhaustion
- Creative fatigue
- Slack, Email, Telegram notification architecture

CLIENT MANAGEMENT:
- Multi-client dashboards
- Client permissions
- White label support
- Custom branding
- Client notes
- Client billing architecture

REPORTING:
- Daily/weekly/monthly reports
- Export PDF/CSV architecture
- Shareable links
- Scheduled reports
- Presentation mode

ECOMMERCE:
- Shopify/WooCommerce order tracking architecture
- Profit tracking
- COGS
- Shipping costs
- Payment fees
- Product analytics
- Inventory alerts

TRACKING:
- Custom pixel tracking
- Server-side tracking
- CAPI architecture
- UTM tracking
- Attribution system
- Cross-platform attribution
- Event manager

DATABASE:
Create a complete scalable PostgreSQL Prisma schema including:
Users, Workspaces, WorkspaceMembers, Invitations, Clients, ClientAccess, AdAccounts, IntegrationConnections, Campaigns, Adsets, Ads, Creatives, Metrics, DailyMetrics, HourlyMetrics, EcommerceOrders, Products, Customers, TrackingPixels, TrackingEvents, AttributionModels, Notifications, AlertRules, AlertEvents, Reports, ReportTemplates, ScheduledReports, SharedReportLinks, AIInsights, Recommendations, Dashboards, DashboardWidgets, SavedFilters, Notes, Tasks, Comments, AuditLogs, ActivityLogs, BillingCustomers, Subscriptions, Invoices, ApiKeys, WebhookEndpoints.

SECURITY:
- Rate limiting
- Secure API handling
- Encrypted tokens
- RBAC
- Session management
- Audit logs
- Input validation with Zod
- Tenant isolation
- Protected server actions

DEPLOYMENT:
- Dockerfile
- docker-compose.yml
- .env.example
- Vercel frontend guide
- Railway/backend guide
- PostgreSQL setup
- Redis setup
- Supabase Realtime setup
- GitHub Actions CI/CD

SEED DATA:
Agency: Apex Growth Partners
Clients:
1. NovaFit Apparel
2. Lumina Skincare
3. UrbanNest Home
4. VoltEdge Electronics
Platforms: Meta, TikTok, Google, Snapchat
Create realistic demo campaigns, adsets, ads, creatives, metrics, orders, products, AI insights, alerts, reports.

PAGES:
Public:
- Landing page
- Pricing
- Login
- Register
- Forgot password placeholder

App:
- /dashboard
- /dashboard/overview
- /dashboard/campaigns
- /dashboard/adsets
- /dashboard/ads
- /dashboard/creatives
- /dashboard/ai-insights
- /dashboard/reports
- /dashboard/alerts
- /dashboard/clients
- /dashboard/integrations
- /dashboard/custom
- /dashboard/ecommerce
- /dashboard/tracking
- /dashboard/team
- /dashboard/billing
- /dashboard/settings
- /dashboard/audit-logs

API ROUTES:
Auth, Workspaces, Clients, Metrics, AI, Alerts, Reports, Integrations, Webhooks.

BUSINESS LOGIC:
Implement calculation utilities:
ROAS, MER, CPA, CPL, CPC, CTR, CPM, CAC, AOV, Conversion Rate, Net Profit, Profit Margin, Break-even ROAS, Refund Rate, LTV.

IMPLEMENTATION RULES:
- Use TypeScript everywhere.
- Use clean architecture.
- Split logic into services, repositories, hooks, components, utilities.
- Use Prisma for DB access.
- Use Zod for validation.
- Make UI polished and responsive.
- Add loading, empty, and error states.
- Add mock integration services.
- Do not expose secrets.
- Make the project production-oriented and scalable.

After coding, run:
- npm install
- npm run lint
- npm run typecheck
- npm run build
- npx prisma generate
- npx prisma migrate dev
- npx prisma db seed

Fix all errors until the project builds successfully.
