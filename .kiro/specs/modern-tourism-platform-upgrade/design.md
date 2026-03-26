# Design Document: Modern Tourism Platform Upgrade

## Overview

This design document outlines the technical architecture for transforming betterviewtourism.com into a modern, enterprise-grade tourism platform. The system will be built using Next.js 16 App Router with TypeScript, implementing a modular architecture that supports multi-language, multi-currency operations while preserving existing SEO-friendly URL patterns.

### Design Goals

1. **Enterprise Architecture**: Modular, scalable folder structure with clear separation of concerns
2. **Performance**: Lighthouse score 90+, optimized SSR/CSR strategy, efficient caching
3. **SEO Preservation**: Maintain existing URL patterns with 301 redirects where necessary
4. **Internationalization**: Support for multiple languages (English, Arabic, Hindi) with RTL layout
5. **Multi-Currency**: Dynamic currency conversion with locale-aware formatting
6. **Conversion Optimization**: Homepage and booking flow designed for maximum conversion
7. **Backend Migration Ready**: Mock API layer with contracts compatible with future Go backend
8. **Premium UX**: Luxury design system with trust-building elements

### Technology Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS + shadcn/ui
- **State Management**: TanStack Query (React Query) for server state, React Context for client state
- **Internationalization**: next-intl
- **Forms**: React Hook Form + Zod validation
- **Testing**: Vitest (unit), Playwright (e2e), fast-check (property-based)
- **Mock API**: TypeScript-based service layer with MSW (Mock Service Worker)

## Architecture

### System Architecture

The platform follows a layered architecture pattern:

```
┌─────────────────────────────────────────────────────────┐
│                     Presentation Layer                   │
│  (Next.js Pages, React Components, UI Design System)    │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                   Application Layer                      │
│     (Hooks, State Management, Business Logic)           │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                     Service Layer                        │
│  (API Clients, Mock API, Currency, i18n, Analytics)    │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                      Data Layer                          │
│    (Local Storage, Session Storage, Future Backend)     │
└─────────────────────────────────────────────────────────┘
```

### Folder Structure

```
tourism-platform/
├── app/                          # Next.js 16 App Router
│   ├── [locale]/                 # Internationalized routes
│   │   ├── layout.tsx            # Root layout with providers
│   │   ├── page.tsx              # Homepage (conversion engine)
│   │   ├── tours/
│   │   │   ├── page.tsx          # Tours listing
│   │   │   └── [slug]/
│   │   │       └── page.tsx      # Tour detail
│   │   ├── city-tour/
│   │   │   └── tour-details/
│   │   │       └── [slug]/
│   │   │           └── page.tsx  # City tour detail (SEO preserved)
│   │   ├── visa/
│   │   │   ├── [category]/
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx  # Visa detail (SEO preserved)
│   │   │   ├── uae-visa/
│   │   │   │   └── page.tsx      # UAE visa category
│   │   │   └── international-visa/
│   │   │       └── page.tsx      # International visa category
│   │   ├── holidays-package/
│   │   │   └── page.tsx          # Holiday packages listing
│   │   ├── rent-cars/
│   │   │   └── page.tsx          # Car rental
│   │   ├── [category]/
│   │   │   └── activities/
│   │   │       └── page.tsx      # Category activities
│   │   ├── booking/
│   │   │   └── [packageId]/
│   │   │       └── page.tsx      # Multi-step booking flow
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── register/
│   │   │       └── page.tsx
│   │   └── profile/
│   │       └── page.tsx          # User profile (protected)
│   ├── api/                      # API routes (mock endpoints)
│   │   └── v1/
│   │       ├── destinations/
│   │       ├── packages/
│   │       ├── bookings/
│   │       ├── auth/
│   │       └── currency/
│   ├── not-found.tsx             # Custom 404
│   └── error.tsx                 # Custom error boundary
├── components/                   # Reusable UI components
│   ├── ui/                       # shadcn/ui base components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── select.tsx
│   │   ├── modal.tsx
│   │   ├── tabs.tsx
│   │   └── badge.tsx
│   ├── layout/                   # Layout components
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── Navigation.tsx
│   │   └── MobileNav.tsx
│   ├── search/                   # Search components
│   │   ├── SmartSearch.tsx
│   │   ├── SearchSuggestions.tsx
│   │   └── SearchFilters.tsx
│   ├── destination/              # Destination components
│   │   ├── DestinationCard.tsx
│   │   ├── DestinationGrid.tsx
│   │   ├── DestinationGallery.tsx
│   │   └── DestinationItinerary.tsx
│   ├── booking/                  # Booking components
│   │   ├── BookingProgress.tsx
│   │   ├── PackageSelection.tsx
│   │   ├── TravelerDetails.tsx
│   │   └── PaymentSummary.tsx
│   └── common/                   # Common components
│       ├── LoadingSkeleton.tsx
│       ├── ErrorBoundary.tsx
│       ├── LanguageSwitcher.tsx
│       ├── CurrencySwitcher.tsx
│       └── AIAssistant.tsx
├── modules/                      # Feature modules
│   ├── homepage/
│   │   ├── components/
│   │   │   ├── Hero.tsx
│   │   │   ├── TrendingDestinations.tsx
│   │   │   ├── FeaturedPackages.tsx
│   │   │   └── Testimonials.tsx
│   │   └── hooks/
│   │       └── useHomepageData.ts
│   ├── destinations/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── utils/
│   ├── booking/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── validation/
│   └── personalization/
│       ├── PersonalizationEngine.ts
│       └── hooks/
├── services/                     # Service layer
│   ├── api/
│   │   ├── client.ts             # Base API client
│   │   ├── destinations.ts       # Destination API
│   │   ├── packages.ts           # Package API
│   │   ├── bookings.ts           # Booking API
│   │   └── auth.ts               # Auth API
│   ├── mock/
│   │   ├── handlers.ts           # MSW handlers
│   │   ├── data/                 # Mock data
│   │   └── utils.ts              # Mock utilities
│   ├── currency/
│   │   ├── CurrencyService.ts    # Currency conversion
│   │   └── rates.ts              # Exchange rates
│   ├── i18n/
│   │   ├── config.ts             # i18n configuration
│   │   └── utils.ts              # Translation utilities
│   ├── analytics/
│   │   └── AnalyticsService.ts   # Analytics abstraction
│   └── storage/
│       └── StorageService.ts     # Local/session storage
├── hooks/                        # Shared custom hooks
│   ├── useAuth.ts
│   ├── useLocale.ts
│   ├── useCurrency.ts
│   ├── usePersonalization.ts
│   └── useMediaQuery.ts
├── lib/                          # Utility libraries
│   ├── utils.ts                  # General utilities
│   ├── cn.ts                     # Class name utility
│   ├── validation.ts             # Zod schemas
│   └── constants.ts              # App constants
├── types/                        # TypeScript types
│   ├── api.ts                    # API types
│   ├── destination.ts
│   ├── package.ts
│   ├── booking.ts
│   ├── user.ts
│   └── common.ts
├── messages/                     # i18n translation files
│   ├── en.json
│   ├── ar.json
│   └── hi.json
├── public/                       # Static assets
│   ├── images/
│   ├── fonts/
│   └── icons/
├── middleware.ts                 # Next.js middleware (i18n, auth)
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

### Routing Strategy

The platform uses Next.js 16 App Router with internationalized routing to preserve existing SEO-friendly URL patterns:

**URL Pattern Preservation:**

1. **Tours**: `/[locale]/tours` → `/en/tours`, `/ar/tours`
2. **City Tour Details**: `/[locale]/city-tour/tour-details/[slug]` → `/en/city-tour/tour-details/goa-beach-tour`
3. **Visa Categories**: `/[locale]/visa/[category]/[slug]` → `/en/visa/uae-visa/tourist-visa-30-days`
4. **Visa Category Pages**: `/[locale]/visa/uae-visa`, `/[locale]/visa/international-visa`
5. **Holiday Packages**: `/[locale]/holidays-package`
6. **Car Rental**: `/[locale]/rent-cars`
7. **Activities**: `/[locale]/[category]/activities` → `/en/dubai/activities`

**Dynamic Route Generation:**

- All slugs use kebab-case format matching existing patterns
- Locale prefix is automatically added by next-intl middleware
- 301 redirects configured for any legacy URLs without locale prefix
- Query parameters preserved for filtering and sorting

**Middleware Configuration:**

```typescript
// middleware.ts
import createMiddleware from 'next-intl/middleware';

export default createMiddleware({
  locales: ['en', 'ar', 'hi'],
  defaultLocale: 'en',
  localePrefix: 'always'
});

export const config = {
  matcher: ['/((?!api|_next|_vercel|.*\\..*).*)']
};
```

### Rendering Strategy

**Server-Side Rendering (SSR):**
- Homepage (conversion optimization)
- Destination detail pages (SEO)
- Tour detail pages (SEO)
- Visa pages (SEO)
- Static content pages

**Client-Side Rendering (CSR):**
- Search results (interactive filtering)
- Booking flow (multi-step form)
- User profile (protected route)
- AI assistant (real-time interaction)

**Incremental Static Regeneration (ISR):**
- Destination listings (revalidate every 1 hour)
- Package listings (revalidate every 30 minutes)

## Components and Interfaces

### Component Hierarchy

```
App
├── RootLayout
│   ├── Providers (i18n, TanStack Query, Theme)
│   ├── Header
│   │   ├── Navigation
│   │   ├── LanguageSwitcher
│   │   ├── CurrencySwitcher
│   │   └── UserMenu
│   ├── Main Content (page-specific)
│   ├── Footer
│   └── AIAssistant (floating)
```

### Key Component Interfaces

**SmartSearch Component:**

```typescript
interface SmartSearchProps {
  placeholder?: string;
  onSearch: (query: string, filters: SearchFilters) => void;
  showRecentSearches?: boolean;
  className?: string;
}

interface SearchFilters {
  location?: string;
  priceRange?: [number, number];
  duration?: number;
  packageType?: string[];
}
```

**DestinationCard Component:**

```typescript
interface DestinationCardProps {
  destination: Destination;
  variant?: 'default' | 'featured' | 'compact';
  showPrice?: boolean;
  onBookClick?: (destinationId: string) => void;
  className?: string;
}
```

**BookingProgress Component:**

```typescript
interface BookingProgressProps {
  currentStep: 1 | 2 | 3;
  steps: BookingStep[];
  onStepClick?: (step: number) => void;
}

interface BookingStep {
  number: number;
  title: string;
  completed: boolean;
}
```

**LanguageSwitcher Component:**

```typescript
interface LanguageSwitcherProps {
  variant?: 'dropdown' | 'inline';
  showFlag?: boolean;
  className?: string;
}
```

**CurrencySwitcher Component:**

```typescript
interface CurrencySwitcherProps {
  variant?: 'dropdown' | 'inline';
  showSymbol?: boolean;
  className?: string;
}
```

### Design System Components

**Button Variants:**
- `primary`: Solid background, high contrast (main CTAs)
- `secondary`: Outlined style (secondary actions)
- `outline`: Border only (tertiary actions)
- `ghost`: No border, hover effect (navigation)

**Color Palette:**
- Primary: `#1E40AF` (Trust blue)
- Secondary: `#D97706` (Warm amber)
- Accent: `#059669` (Success green)
- Neutral: Gray scale from `#F9FAFB` to `#111827`
- Error: `#DC2626`
- Warning: `#F59E0B`

**Typography Scale:**
- Display: 48px / 56px (Hero headings)
- H1: 36px / 44px
- H2: 30px / 38px
- H3: 24px / 32px
- H4: 20px / 28px
- Body: 16px / 24px
- Small: 14px / 20px
- Tiny: 12px / 16px

**Spacing System:**
- Base unit: 4px
- Scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96

**Responsive Breakpoints:**
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## Data Models

### Core Entities

**Destination:**

```typescript
interface Destination {
  id: string;
  slug: string;
  name: string;
  description: string;
  shortDescription: string;
  category: DestinationCategory;
  location: Location;
  images: Image[];
  highlights: string[];
  bestTimeToVisit: string;
  averageRating: number;
  reviewCount: number;
  startingPrice: number;
  currency: CurrencyCode;
  packages: Package[];
  seo: SEOMetadata;
  translations: Record<LocaleCode, DestinationTranslation>;
  createdAt: string;
  updatedAt: string;
}

type DestinationCategory = 
  | 'beach' 
  | 'mountain' 
  | 'city' 
  | 'cultural' 
  | 'adventure' 
  | 'wildlife';

interface Location {
  country: string;
  state?: string;
  city: string;
  coordinates?: {
    latitude: number;
    longitude: number;
  };
}

interface Image {
  id: string;
  url: string;
  alt: string;
  width: number;
  height: number;
  thumbnail?: string;
}
```

**Package:**

```typescript
interface Package {
  id: string;
  slug: string;
  destinationId: string;
  name: string;
  description: string;
  duration: number; // in days
  price: number;
  currency: CurrencyCode;
  discountedPrice?: number;
  packageType: PackageType;
  inclusions: string[];
  exclusions: string[];
  itinerary: ItineraryDay[];
  availability: Availability;
  maxGroupSize: number;
  minGroupSize: number;
  images: Image[];
  seo: SEOMetadata;
  translations: Record<LocaleCode, PackageTranslation>;
  createdAt: string;
  updatedAt: string;
}

type PackageType = 
  | 'standard' 
  | 'deluxe' 
  | 'premium' 
  | 'family' 
  | 'honeymoon' 
  | 'adventure';

interface ItineraryDay {
  day: number;
  title: string;
  description: string;
  activities: string[];
  meals: ('breakfast' | 'lunch' | 'dinner')[];
  accommodation?: string;
}

interface Availability {
  startDate: string;
  endDate: string;
  availableDates: string[];
  blackoutDates: string[];
}
```

**Booking:**

```typescript
interface Booking {
  id: string;
  bookingReference: string;
  userId: string;
  packageId: string;
  status: BookingStatus;
  travelers: Traveler[];
  travelDate: string;
  totalPrice: number;
  currency: CurrencyCode;
  paymentStatus: PaymentStatus;
  specialRequests?: string;
  createdAt: string;
  updatedAt: string;
}

type BookingStatus = 
  | 'pending' 
  | 'confirmed' 
  | 'cancelled' 
  | 'completed';

type PaymentStatus = 
  | 'pending' 
  | 'paid' 
  | 'refunded' 
  | 'failed';

interface Traveler {
  firstName: string;
  lastName: string;
  email: string;
  phone: string;
  dateOfBirth: string;
  passportNumber?: string;
  nationality: string;
}
```

**User:**

```typescript
interface User {
  id: string;
  email: string;
  firstName: string;
  lastName: string;
  phone?: string;
  avatar?: string;
  preferences: UserPreferences;
  bookingHistory: string[]; // booking IDs
  createdAt: string;
  updatedAt: string;
}

interface UserPreferences {
  locale: LocaleCode;
  currency: CurrencyCode;
  newsletter: boolean;
  notifications: boolean;
  viewedDestinations: string[]; // destination IDs
  searchHistory: string[];
}
```

**Review:**

```typescript
interface Review {
  id: string;
  destinationId: string;
  packageId?: string;
  userId: string;
  userName: string;
  userAvatar?: string;
  rating: number; // 1-5
  title: string;
  content: string;
  verified: boolean;
  helpful: number;
  images?: Image[];
  createdAt: string;
  updatedAt: string;
}
```

### Supporting Types

**Internationalization:**

```typescript
type LocaleCode = 'en' | 'ar' | 'hi';

interface DestinationTranslation {
  name: string;
  description: string;
  shortDescription: string;
  highlights: string[];
}

interface PackageTranslation {
  name: string;
  description: string;
  inclusions: string[];
  exclusions: string[];
  itinerary: {
    title: string;
    description: string;
    activities: string[];
  }[];
}
```

**Currency:**

```typescript
type CurrencyCode = 'AED' | 'USD' | 'EUR' | 'GBP' | 'INR';

interface CurrencyInfo {
  code: CurrencyCode;
  symbol: string;
  name: string;
  decimalPlaces: number;
  thousandSeparator: string;
  decimalSeparator: string;
}

interface ExchangeRate {
  from: CurrencyCode;
  to: CurrencyCode;
  rate: number;
  lastUpdated: string;
}
```

**SEO:**

```typescript
interface SEOMetadata {
  title: string;
  description: string;
  keywords: string[];
  ogImage?: string;
  canonicalUrl?: string;
  structuredData?: Record<string, any>;
}
```

**API Response:**

```typescript
interface APIResponse<T> {
  data: T;
  meta?: {
    page: number;
    pageSize: number;
    totalPages: number;
    totalCount: number;
  };
  error?: APIError;
}

interface APIError {
  code: string;
  message: string;
  details?: Record<string, any>;
}
```

### API Contracts

**Destinations API:**

```typescript
// GET /api/v1/destinations
interface GetDestinationsRequest {
  page?: number;
  pageSize?: number;
  category?: DestinationCategory;
  priceMin?: number;
  priceMax?: number;
  sortBy?: 'price' | 'rating' | 'popularity';
  sortOrder?: 'asc' | 'desc';
  locale?: LocaleCode;
}

interface GetDestinationsResponse {
  data: Destination[];
  meta: PaginationMeta;
}

// GET /api/v1/destinations/:slug
interface GetDestinationResponse {
  data: Destination;
}
```

**Packages API:**

```typescript
// GET /api/v1/packages
interface GetPackagesRequest {
  destinationId?: string;
  packageType?: PackageType;
  durationMin?: number;
  durationMax?: number;
  priceMin?: number;
  priceMax?: number;
  locale?: LocaleCode;
}

interface GetPackagesResponse {
  data: Package[];
  meta: PaginationMeta;
}

// GET /api/v1/packages/:slug
interface GetPackageResponse {
  data: Package;
}
```

**Bookings API:**

```typescript
// POST /api/v1/bookings
interface CreateBookingRequest {
  packageId: string;
  travelers: Traveler[];
  travelDate: string;
  specialRequests?: string;
}

interface CreateBookingResponse {
  data: Booking;
}

// GET /api/v1/bookings/:id
interface GetBookingResponse {
  data: Booking;
}
```

**Currency API:**

```typescript
// GET /api/v1/currency/rates
interface GetExchangeRatesRequest {
  base?: CurrencyCode;
}

interface GetExchangeRatesResponse {
  data: {
    base: CurrencyCode;
    rates: Record<CurrencyCode, number>;
    lastUpdated: string;
  };
}

// POST /api/v1/currency/convert
interface ConvertCurrencyRequest {
  amount: number;
  from: CurrencyCode;
  to: CurrencyCode;
}

interface ConvertCurrencyResponse {
  data: {
    originalAmount: number;
    convertedAmount: number;
    rate: number;
  };
}
```

**Search API:**

```typescript
// POST /api/v1/search
interface SearchRequest {
  query: string;
  filters?: SearchFilters;
  locale?: LocaleCode;
}

interface SearchResponse {
  data: {
    destinations: Destination[];
    packages: Package[];
    extractedFilters: SearchFilters;
  };
}
```

### Service Layer Interfaces

**CurrencyService:**

```typescript
interface ICurrencyService {
  getCurrentCurrency(): CurrencyCode;
  setCurrentCurrency(currency: CurrencyCode): void;
  convert(amount: number, from: CurrencyCode, to: CurrencyCode): Promise<number>;
  formatPrice(amount: number, currency: CurrencyCode, locale: LocaleCode): string;
  getExchangeRates(base: CurrencyCode): Promise<Record<CurrencyCode, number>>;
}
```

**PersonalizationEngine:**

```typescript
interface IPersonalizationEngine {
  trackView(destinationId: string): void;
  trackSearch(query: string, filters: SearchFilters): void;
  getRecentlyViewed(): Destination[];
  getRecommendations(userId?: string): Promise<Destination[]>;
  clearHistory(): void;
}
```

**AnalyticsService:**

```typescript
interface IAnalyticsService {
  trackPageView(path: string, title: string): void;
  trackEvent(event: AnalyticsEvent): void;
  trackConversion(booking: Booking): void;
}

interface AnalyticsEvent {
  category: string;
  action: string;
  label?: string;
  value?: number;
}
```

