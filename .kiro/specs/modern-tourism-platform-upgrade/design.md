# Design Document: Modern Tourism Platform Upgrade

## Overview

### Purpose

This design document specifies the technical architecture for transforming betterviewtourism.com into a modern, enterprise-grade tourism platform. The system will provide intelligent search, personalized recommendations, seamless booking flows, and multi-language/multi-currency support while maintaining existing SEO-optimized URL patterns.

### System Goals

- **Performance**: Achieve Lighthouse scores of 90+ through strategic SSR/CSR/ISR rendering
- **Scalability**: Modular architecture supporting feature growth and team expansion
- **Maintainability**: Type-safe codebase with clear separation of concerns
- **SEO Preservation**: Maintain existing URL patterns and search rankings
- **Global Reach**: Support multiple languages (en, ar, hi) and currencies (AED, USD, EUR, GBP, INR)
- **Backend Readiness**: Mock API layer designed for seamless Go + Chi migration
- **Conversion Optimization**: Premium UI design system driving user engagement and bookings

### Technology Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript (strict mode)
- **UI Library**: shadcn/ui + Radix UI primitives
- **Styling**: Tailwind CSS
- **State Management**: TanStack Query (server state) + React Context (client state)
- **Internationalization**: next-intl
- **Form Handling**: React Hook Form + Zod validation
- **Testing**: Vitest (unit) + Playwright (e2e)
- **Future Backend**: Go + Chi (API contracts designed for compatibility)

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[Browser]
        Mobile[Mobile Browser]
    end
    
    subgraph "Next.js Application"
        AppRouter[App Router]
        SSR[SSR Pages]
        CSR[CSR Components]
        ISR[ISR Pages]
    end
    
    subgraph "Service Layer"
        MockAPI[Mock API Service]
        I18nService[i18n Service]
        CurrencyService[Currency Service]
        AuthService[Auth Service]
        SearchService[Search Service]
    end
    
    subgraph "Data Layer"
        LocalStorage[Local Storage]
        SessionStorage[Session Storage]
        MockData[Mock Data Store]
    end
    
    subgraph "Future Backend"
        GoAPI[Go + Chi API]
        Database[(PostgreSQL)]
    end
    
    Browser --> AppRouter
    Mobile --> AppRouter
    AppRouter --> SSR
    AppRouter --> CSR
    AppRouter --> ISR
    
    SSR --> MockAPI
    CSR --> MockAPI
    ISR --> MockAPI
    
    MockAPI --> I18nService
    MockAPI --> CurrencyService
    MockAPI --> AuthService
    MockAPI --> SearchService
    
    MockAPI --> MockData
    I18nService --> LocalStorage
    CurrencyService --> LocalStorage
    AuthService --> SessionStorage
    
    MockAPI -.Future Migration.-> GoAPI
    GoAPI -.-> Database
```

### Folder Structure

```
modern-tourism-platform/
├── app/                          # Next.js App Router
│   ├── [locale]/                 # Internationalized routes
│   │   ├── layout.tsx            # Root layout with providers
│   │   ├── page.tsx              # Homepage (SSR)
│   │   ├── tours/
│   │   │   ├── page.tsx          # Tours listing (ISR)
│   │   │   └── [slug]/
│   │   │       └── page.tsx      # Tour detail (SSR)
│   │   ├── city-tour/
│   │   │   └── tour-details/
│   │   │       └── [slug]/
│   │   │           └── page.tsx  # City tour detail (SSR)
│   │   ├── visa/
│   │   │   └── [category]/
│   │   │       └── [slug]/
│   │   │           └── page.tsx  # Visa detail (SSR)
│   │   ├── holidays-package/
│   │   │   └── page.tsx          # Holiday packages (ISR)
│   │   ├── rent-cars/
│   │   │   └── page.tsx          # Car rentals (ISR)
│   │   ├── [category]/
│   │   │   └── activities/
│   │   │       └── page.tsx      # Category activities (ISR)
│   │   ├── booking/
│   │   │   └── [id]/
│   │   │       └── page.tsx      # Booking flow (CSR)
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   │   └── page.tsx      # Login (CSR)
│   │   │   └── register/
│   │   │       └── page.tsx      # Register (CSR)
│   │   └── profile/
│   │       └── page.tsx          # User profile (CSR, protected)
│   ├── api/                      # API routes (mock endpoints)
│   │   └── v1/
│   │       ├── destinations/
│   │       ├── packages/
│   │       ├── bookings/
│   │       ├── auth/
│   │       └── search/
│   └── globals.css               # Global styles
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
│   │   ├── header.tsx
│   │   ├── footer.tsx
│   │   ├── navigation.tsx
│   │   ├── language-switcher.tsx
│   │   └── currency-switcher.tsx
│   ├── search/                   # Search components
│   │   ├── search-bar.tsx
│   │   ├── search-suggestions.tsx
│   │   ├── search-filters.tsx
│   │   └── filter-chips.tsx
│   ├── destination/              # Destination components
│   │   ├── destination-card.tsx
│   │   ├── destination-grid.tsx
│   │   ├── destination-hero.tsx
│   │   ├── image-gallery.tsx
│   │   ├── itinerary-section.tsx
│   │   └── pricing-section.tsx
│   ├── booking/                  # Booking components
│   │   ├── booking-wizard.tsx
│   │   ├── package-selection.tsx
│   │   ├── traveler-details.tsx
│   │   ├── payment-summary.tsx
│   │   └── progress-indicator.tsx
│   ├── home/                     # Homepage components
│   │   ├── hero-section.tsx
│   │   ├── trending-destinations.tsx
│   │   ├── featured-packages.tsx
│   │   ├── testimonials.tsx
│   │   └── cta-banner.tsx
│   └── shared/                   # Shared components
│       ├── loading-skeleton.tsx
│       ├── error-boundary.tsx
│       ├── pagination.tsx
│       └── review-card.tsx
├── modules/                      # Feature modules
│   ├── auth/
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   └── useProtectedRoute.ts
│   │   └── components/
│   │       ├── login-form.tsx
│   │       └── register-form.tsx
│   ├── personalization/
│   │   ├── hooks/
│   │   │   ├── useRecentlyViewed.ts
│   │   │   └── useRecommendations.ts
│   │   └── services/
│   │       └── personalization.service.ts
│   └── ai-assistant/
│       ├── components/
│       │   ├── chat-interface.tsx
│       │   └── suggested-queries.tsx
│       └── hooks/
│           └── useAIChat.ts
├── services/                     # Service layer
│   ├── api/
│   │   ├── client.ts             # API client configuration
│   │   ├── destinations.service.ts
│   │   ├── packages.service.ts
│   │   ├── bookings.service.ts
│   │   ├── auth.service.ts
│   │   └── search.service.ts
│   ├── i18n/
│   │   ├── i18n.service.ts
│   │   └── locale.utils.ts
│   ├── currency/
│   │   ├── currency.service.ts
│   │   └── conversion.utils.ts
│   └── mock/
│       ├── mock-data.ts          # Mock data store
│       ├── mock-destinations.ts
│       ├── mock-packages.ts
│       └── mock-users.ts
├── hooks/                        # Shared custom hooks
│   ├── useDebounce.ts
│   ├── useInfiniteScroll.ts
│   ├── useLocalStorage.ts
│   └── useMediaQuery.ts
├── lib/                          # Utility libraries
│   ├── utils.ts                  # General utilities
│   ├── cn.ts                     # Class name utility
│   ├── validators.ts             # Validation schemas
│   └── constants.ts              # App constants
├── types/                        # TypeScript type definitions
│   ├── destination.types.ts
│   ├── package.types.ts
│   ├── booking.types.ts
│   ├── user.types.ts
│   ├── review.types.ts
│   ├── api.types.ts
│   └── i18n.types.ts
├── messages/                     # i18n translation files
│   ├── en/
│   │   ├── common.json
│   │   ├── tours.json
│   │   ├── visa.json
│   │   ├── booking.json
│   │   └── errors.json
│   ├── ar/
│   │   └── ...
│   └── hi/
│       └── ...
├── public/                       # Static assets
│   ├── images/
│   ├── icons/
│   └── fonts/
├── middleware.ts                 # Next.js middleware (i18n, auth)
├── next.config.js                # Next.js configuration
├── tailwind.config.ts            # Tailwind configuration
├── tsconfig.json                 # TypeScript configuration
└── package.json
```

### Rendering Strategy

| Route Pattern | Strategy | Rationale |
|--------------|----------|-----------|
| `/` (Homepage) | SSR | SEO critical, personalized content, fast initial load |
| `/tours` | ISR (revalidate: 3600s) | SEO important, content changes infrequently |
| `/city-tour/tour-details/[slug]` | SSR | SEO critical, dynamic content, social sharing |
| `/visa/[category]/[slug]` | SSR | SEO critical, regulatory content |
| `/holidays-package` | ISR (revalidate: 3600s) | SEO important, seasonal updates |
| `/rent-cars` | ISR (revalidate: 3600s) | SEO important, inventory changes |
| `/[category]/activities` | ISR (revalidate: 3600s) | SEO important, activity listings |
| `/booking/[id]` | CSR | Interactive, user-specific, no SEO need |
| `/auth/*` | CSR | Interactive, no SEO need |
| `/profile` | CSR | User-specific, protected, no SEO need |


## Components and Interfaces

### Component Hierarchy

```mermaid
graph TD
    RootLayout[Root Layout]
    RootLayout --> Header
    RootLayout --> MainContent[Main Content]
    RootLayout --> Footer
    RootLayout --> AIAssistant[AI Assistant]
    
    Header --> Navigation
    Header --> LanguageSwitcher[Language Switcher]
    Header --> CurrencySwitcher[Currency Switcher]
    Header --> AuthButtons[Auth Buttons]
    
    MainContent --> HomePage[Home Page]
    MainContent --> ToursPage[Tours Page]
    MainContent --> DetailPage[Detail Page]
    MainContent --> BookingPage[Booking Page]
    
    HomePage --> HeroSection[Hero Section]
    HomePage --> TrendingDestinations[Trending Destinations]
    HomePage --> FeaturedPackages[Featured Packages]
    HomePage --> Testimonials
    HomePage --> CTABanner[CTA Banner]
    
    HeroSection --> SearchBar[Search Bar]
    SearchBar --> SearchSuggestions[Search Suggestions]
    
    ToursPage --> SearchFilters[Search Filters]
    ToursPage --> DestinationGrid[Destination Grid]
    DestinationGrid --> DestinationCard[Destination Card]
    
    DetailPage --> ImageGallery[Image Gallery]
    DetailPage --> ItinerarySection[Itinerary Section]
    DetailPage --> PricingSection[Pricing Section]
    DetailPage --> ReviewsSection[Reviews Section]
    
    BookingPage --> BookingWizard[Booking Wizard]
    BookingWizard --> ProgressIndicator[Progress Indicator]
    BookingWizard --> PackageSelection[Package Selection]
    BookingWizard --> TravelerDetails[Traveler Details]
    BookingWizard --> PaymentSummary[Payment Summary]
```

### Core Component Interfaces

#### Layout Components

```typescript
// components/layout/header.tsx
interface HeaderProps {
  locale: Locale;
  currency: Currency;
  isAuthenticated: boolean;
}

// components/layout/language-switcher.tsx
interface LanguageSwitcherProps {
  currentLocale: Locale;
  availableLocales: Locale[];
  onLocaleChange: (locale: Locale) => void;
}

// components/layout/currency-switcher.tsx
interface CurrencySwitcherProps {
  currentCurrency: Currency;
  availableCurrencies: Currency[];
  onCurrencyChange: (currency: Currency) => void;
}
```

#### Search Components

```typescript
// components/search/search-bar.tsx
interface SearchBarProps {
  placeholder?: string;
  onSearch: (query: string) => void;
  onSuggestionSelect: (suggestion: SearchSuggestion) => void;
  showSuggestions?: boolean;
  recentSearches?: string[];
}

interface SearchSuggestion {
  id: string;
  type: 'destination' | 'package' | 'activity';
  title: string;
  subtitle?: string;
  imageUrl?: string;
}

// components/search/search-filters.tsx
interface SearchFiltersProps {
  filters: FilterState;
  onFilterChange: (filters: FilterState) => void;
  availableFilters: AvailableFilters;
}

interface FilterState {
  location?: string[];
  priceRange?: [number, number];
  duration?: [number, number];
  packageType?: string[];
  rating?: number;
}

interface AvailableFilters {
  locations: FilterOption[];
  packageTypes: FilterOption[];
  priceRange: [number, number];
  durationRange: [number, number];
}

interface FilterOption {
  value: string;
  label: string;
  count?: number;
}
```

#### Destination Components

```typescript
// components/destination/destination-card.tsx
interface DestinationCardProps {
  destination: Destination;
  currency: Currency;
  locale: Locale;
  onBookClick: (destinationId: string) => void;
  variant?: 'default' | 'featured' | 'compact';
}

// components/destination/image-gallery.tsx
interface ImageGalleryProps {
  images: GalleryImage[];
  alt: string;
  onImageClick?: (index: number) => void;
}

interface GalleryImage {
  url: string;
  thumbnail: string;
  alt: string;
  caption?: string;
}

// components/destination/pricing-section.tsx
interface PricingSectionProps {
  packages: PricingPackage[];
  currency: Currency;
  locale: Locale;
  onSelectPackage: (packageId: string) => void;
}

interface PricingPackage {
  id: string;
  name: string;
  price: number;
  originalPrice?: number;
  duration: number;
  inclusions: string[];
  exclusions: string[];
  availability: 'available' | 'limited' | 'soldout';
}
```

#### Booking Components

```typescript
// components/booking/booking-wizard.tsx
interface BookingWizardProps {
  packageId: string;
  initialData?: Partial<BookingData>;
  onComplete: (booking: BookingData) => void;
  onCancel: () => void;
}

interface BookingData {
  packageId: string;
  travelers: TravelerInfo[];
  contactInfo: ContactInfo;
  specialRequests?: string;
  totalPrice: number;
}

interface TravelerInfo {
  firstName: string;
  lastName: string;
  email: string;
  phone: string;
  dateOfBirth: string;
  passportNumber?: string;
}

interface ContactInfo {
  email: string;
  phone: string;
  alternatePhone?: string;
}

// components/booking/progress-indicator.tsx
interface ProgressIndicatorProps {
  steps: BookingStep[];
  currentStep: number;
  completedSteps: number[];
}

interface BookingStep {
  id: string;
  label: string;
  description?: string;
}
```

### Design System Components

#### Button Component

```typescript
// components/ui/button.tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost' | 'destructive';
  size?: 'sm' | 'md' | 'lg';
  isLoading?: boolean;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
}
```

#### Card Component

```typescript
// components/ui/card.tsx
interface CardProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: 'default' | 'elevated' | 'outlined';
  padding?: 'none' | 'sm' | 'md' | 'lg';
  hoverable?: boolean;
}
```


## Data Models

### Core Entity Types

```typescript
// types/destination.types.ts
interface Destination {
  id: string;
  slug: string;
  name: LocalizedString;
  description: LocalizedString;
  shortDescription: LocalizedString;
  category: DestinationCategory;
  location: Location;
  images: DestinationImage[];
  highlights: LocalizedString[];
  bestTimeToVisit: string;
  duration: number; // days
  basePrice: number; // in base currency (AED)
  rating: number;
  reviewCount: number;
  tags: string[];
  seoMetadata: SEOMetadata;
  createdAt: string;
  updatedAt: string;
}

type DestinationCategory = 
  | 'city-tour' 
  | 'beach' 
  | 'adventure' 
  | 'cultural' 
  | 'wildlife' 
  | 'pilgrimage'
  | 'honeymoon';

interface Location {
  country: string;
  state?: string;
  city?: string;
  coordinates?: {
    latitude: number;
    longitude: number;
  };
}

interface DestinationImage {
  id: string;
  url: string;
  thumbnail: string;
  alt: LocalizedString;
  caption?: LocalizedString;
  isPrimary: boolean;
  order: number;
}

// types/package.types.ts
interface Package {
  id: string;
  destinationId: string;
  name: LocalizedString;
  description: LocalizedString;
  duration: number; // days
  itinerary: ItineraryDay[];
  pricing: PackagePricing;
  inclusions: LocalizedString[];
  exclusions: LocalizedString[];
  availability: PackageAvailability;
  maxGroupSize: number;
  minGroupSize: number;
  difficulty?: 'easy' | 'moderate' | 'challenging';
  ageRestriction?: {
    min?: number;
    max?: number;
  };
  cancellationPolicy: LocalizedString;
  createdAt: string;
  updatedAt: string;
}

interface ItineraryDay {
  day: number;
  title: LocalizedString;
  description: LocalizedString;
  activities: LocalizedString[];
  meals: ('breakfast' | 'lunch' | 'dinner')[];
  accommodation?: LocalizedString;
}

interface PackagePricing {
  basePrice: number; // in AED
  currency: string; // base currency
  discountPercentage?: number;
  seasonalPricing?: SeasonalPrice[];
  groupPricing?: GroupPrice[];
}

interface SeasonalPrice {
  startDate: string;
  endDate: string;
  price: number;
  label: LocalizedString;
}

interface GroupPrice {
  minPeople: number;
  maxPeople: number;
  pricePerPerson: number;
}

interface PackageAvailability {
  status: 'available' | 'limited' | 'soldout';
  availableDates?: string[];
  blackoutDates?: string[];
}

// types/booking.types.ts
interface Booking {
  id: string;
  bookingReference: string;
  userId?: string;
  packageId: string;
  destinationId: string;
  status: BookingStatus;
  travelers: TravelerInfo[];
  contactInfo: ContactInfo;
  travelDate: string;
  numberOfTravelers: number;
  pricing: BookingPricing;
  specialRequests?: string;
  paymentStatus: PaymentStatus;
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

interface BookingPricing {
  subtotal: number;
  tax: number;
  discount: number;
  total: number;
  currency: string;
  exchangeRate?: number;
}

// types/user.types.ts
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
  locale: Locale;
  currency: Currency;
  newsletter: boolean;
  notifications: {
    email: boolean;
    sms: boolean;
  };
}

// types/review.types.ts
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
  images?: string[];
  travelDate: string;
  isVerified: boolean;
  helpful: number;
  createdAt: string;
  updatedAt: string;
}

// types/i18n.types.ts
type Locale = 'en' | 'ar' | 'hi';

type Currency = 'AED' | 'USD' | 'EUR' | 'GBP' | 'INR';

interface LocalizedString {
  en: string;
  ar?: string;
  hi?: string;
}

interface CurrencyConfig {
  code: Currency;
  symbol: string;
  name: string;
  decimalPlaces: number;
  symbolPosition: 'before' | 'after';
}

interface LocaleConfig {
  code: Locale;
  name: string;
  nativeName: string;
  direction: 'ltr' | 'rtl';
  dateFormat: string;
  numberFormat: {
    decimal: string;
    thousand: string;
  };
}

// types/api.types.ts
interface APIResponse<T> {
  success: boolean;
  data?: T;
  error?: APIError;
  meta?: ResponseMeta;
}

interface APIError {
  code: string;
  message: string;
  details?: Record<string, string[]>;
}

interface ResponseMeta {
  page?: number;
  pageSize?: number;
  totalCount?: number;
  totalPages?: number;
}

interface PaginatedResponse<T> {
  items: T[];
  meta: ResponseMeta;
}

interface SEOMetadata {
  title: LocalizedString;
  description: LocalizedString;
  keywords: string[];
  ogImage?: string;
  canonicalUrl?: string;
}
```


### Service Layer Design

#### API Client Configuration

```typescript
// services/api/client.ts
interface APIClientConfig {
  baseURL: string;
  timeout: number;
  headers: Record<string, string>;
  locale: Locale;
  currency: Currency;
}

class APIClient {
  private config: APIClientConfig;
  
  constructor(config: APIClientConfig) {
    this.config = config;
  }
  
  async get<T>(endpoint: string, params?: Record<string, any>): Promise<APIResponse<T>>;
  async post<T>(endpoint: string, data: any): Promise<APIResponse<T>>;
  async put<T>(endpoint: string, data: any): Promise<APIResponse<T>>;
  async delete<T>(endpoint: string): Promise<APIResponse<T>>;
  
  // Simulates network latency for mock API
  private simulateLatency(): Promise<void>;
  
  // Adds locale and currency to all requests
  private enrichRequest(params: Record<string, any>): Record<string, any>;
}
```

#### Destination Service

```typescript
// services/api/destinations.service.ts
interface DestinationFilters {
  category?: DestinationCategory[];
  priceRange?: [number, number];
  duration?: [number, number];
  rating?: number;
  tags?: string[];
  search?: string;
}

interface DestinationSortOptions {
  field: 'price' | 'rating' | 'popularity' | 'name';
  order: 'asc' | 'desc';
}

class DestinationService {
  // GET /api/v1/destinations
  async getDestinations(
    filters?: DestinationFilters,
    sort?: DestinationSortOptions,
    page?: number,
    pageSize?: number
  ): Promise<PaginatedResponse<Destination>>;
  
  // GET /api/v1/destinations/:slug
  async getDestinationBySlug(slug: string): Promise<Destination>;
  
  // GET /api/v1/destinations/:id
  async getDestinationById(id: string): Promise<Destination>;
  
  // GET /api/v1/destinations/trending
  async getTrendingDestinations(limit?: number): Promise<Destination[]>;
  
  // GET /api/v1/destinations/featured
  async getFeaturedDestinations(limit?: number): Promise<Destination[]>;
  
  // GET /api/v1/destinations/:id/similar
  async getSimilarDestinations(id: string, limit?: number): Promise<Destination[]>;
}
```

#### Search Service

```typescript
// services/api/search.service.ts
interface SearchQuery {
  query: string;
  filters?: DestinationFilters;
  locale: Locale;
}

interface SearchSuggestion {
  id: string;
  type: 'destination' | 'package' | 'activity' | 'location';
  title: string;
  subtitle?: string;
  imageUrl?: string;
  url: string;
}

interface NLPExtractedParams {
  location?: string;
  priceRange?: [number, number];
  duration?: number;
  category?: DestinationCategory;
  keywords?: string[];
}

class SearchService {
  // GET /api/v1/search
  async search(query: SearchQuery): Promise<PaginatedResponse<Destination>>;
  
  // GET /api/v1/search/suggestions
  async getSuggestions(query: string, limit?: number): Promise<SearchSuggestion[]>;
  
  // POST /api/v1/search/nlp
  async parseNaturalLanguage(query: string): Promise<NLPExtractedParams>;
  
  // GET /api/v1/search/recent
  async getRecentSearches(userId?: string): Promise<string[]>;
  
  // POST /api/v1/search/recent
  async saveRecentSearch(query: string, userId?: string): Promise<void>;
}
```

#### Booking Service

```typescript
// services/api/bookings.service.ts
interface CreateBookingRequest {
  packageId: string;
  travelDate: string;
  travelers: TravelerInfo[];
  contactInfo: ContactInfo;
  specialRequests?: string;
  currency: Currency;
}

class BookingService {
  // POST /api/v1/bookings
  async createBooking(request: CreateBookingRequest): Promise<Booking>;
  
  // GET /api/v1/bookings/:id
  async getBookingById(id: string): Promise<Booking>;
  
  // GET /api/v1/bookings/reference/:reference
  async getBookingByReference(reference: string): Promise<Booking>;
  
  // GET /api/v1/bookings/user/:userId
  async getUserBookings(userId: string): Promise<Booking[]>;
  
  // PUT /api/v1/bookings/:id/cancel
  async cancelBooking(id: string, reason?: string): Promise<Booking>;
  
  // GET /api/v1/bookings/:id/availability
  async checkAvailability(packageId: string, date: string): Promise<boolean>;
}
```

#### Authentication Service

```typescript
// services/api/auth.service.ts
interface LoginRequest {
  email: string;
  password: string;
}

interface RegisterRequest {
  email: string;
  password: string;
  firstName: string;
  lastName: string;
  phone?: string;
}

interface AuthResponse {
  user: User;
  token: string;
  refreshToken: string;
  expiresIn: number;
}

class AuthService {
  // POST /api/v1/auth/login
  async login(request: LoginRequest): Promise<AuthResponse>;
  
  // POST /api/v1/auth/register
  async register(request: RegisterRequest): Promise<AuthResponse>;
  
  // POST /api/v1/auth/logout
  async logout(): Promise<void>;
  
  // POST /api/v1/auth/refresh
  async refreshToken(refreshToken: string): Promise<AuthResponse>;
  
  // GET /api/v1/auth/me
  async getCurrentUser(): Promise<User>;
  
  // PUT /api/v1/auth/profile
  async updateProfile(updates: Partial<User>): Promise<User>;
}
```

#### Internationalization Service

```typescript
// services/i18n/i18n.service.ts
class I18nService {
  private currentLocale: Locale;
  private translations: Record<Locale, Record<string, any>>;
  
  // Get translated string by key
  t(key: string, params?: Record<string, any>): string;
  
  // Get current locale
  getLocale(): Locale;
  
  // Set locale and persist to storage
  setLocale(locale: Locale): void;
  
  // Get localized string from LocalizedString object
  getLocalizedString(obj: LocalizedString): string;
  
  // Format date according to locale
  formatDate(date: Date | string, format?: string): string;
  
  // Format number according to locale
  formatNumber(value: number, options?: Intl.NumberFormatOptions): string;
  
  // Get locale configuration
  getLocaleConfig(): LocaleConfig;
  
  // Check if locale is RTL
  isRTL(): boolean;
}
```

#### Currency Service

```typescript
// services/currency/currency.service.ts
interface ExchangeRates {
  base: Currency;
  rates: Record<Currency, number>;
  lastUpdated: string;
}

class CurrencyService {
  private currentCurrency: Currency;
  private exchangeRates: ExchangeRates;
  
  // Get current currency
  getCurrency(): Currency;
  
  // Set currency and persist to storage
  setCurrency(currency: Currency): void;
  
  // Convert amount from base currency to target currency
  convert(amount: number, from: Currency, to: Currency): number;
  
  // Format currency with symbol and locale-aware formatting
  format(amount: number, currency?: Currency, locale?: Locale): string;
  
  // Get currency configuration
  getCurrencyConfig(currency: Currency): CurrencyConfig;
  
  // Fetch latest exchange rates (mock implementation)
  async fetchExchangeRates(): Promise<ExchangeRates>;
  
  // Display dual currency (original + converted)
  formatDual(amount: number, originalCurrency: Currency): string;
}
```


### Routing and URL Preservation Strategy

#### URL Pattern Mapping

```typescript
// URL patterns preserved from existing site
const URL_PATTERNS = {
  // Tours
  tours: '/tours',
  tourDetail: '/city-tour/tour-details/[slug]',
  
  // Visa
  visaCategory: '/visa/[category]/[slug]',
  uaeVisa: '/uae-visa',
  internationalVisa: '/international-visa',
  
  // Packages
  holidaysPackage: '/holidays-package',
  
  // Car Rentals
  rentCars: '/rent-cars',
  
  // Activities
  categoryActivities: '/[category]/activities',
} as const;

// Next.js App Router implementation with i18n
const LOCALIZED_ROUTES = {
  // Homepage
  home: '/[locale]',
  
  // Tours
  tours: '/[locale]/tours',
  tourDetail: '/[locale]/city-tour/tour-details/[slug]',
  
  // Visa
  visaDetail: '/[locale]/visa/[category]/[slug]',
  
  // Packages
  holidaysPackage: '/[locale]/holidays-package',
  
  // Car Rentals
  rentCars: '/[locale]/rent-cars',
  
  // Activities
  categoryActivities: '/[locale]/[category]/activities',
  
  // Booking
  booking: '/[locale]/booking/[id]',
  
  // Auth
  login: '/[locale]/auth/login',
  register: '/[locale]/auth/register',
  
  // Profile
  profile: '/[locale]/profile',
} as const;
```

#### Middleware Configuration

```typescript
// middleware.ts
import createMiddleware from 'next-intl/middleware';

export default createMiddleware({
  // Supported locales
  locales: ['en', 'ar', 'hi'],
  
  // Default locale
  defaultLocale: 'en',
  
  // Locale detection
  localeDetection: true,
  
  // Locale prefix strategy
  localePrefix: 'always', // Always show locale in URL
  
  // Alternate links for SEO
  alternateLinks: true,
});

export const config = {
  // Match all pathnames except static files and API routes
  matcher: ['/((?!api|_next|_vercel|.*\\..*).*)'],
};
```

#### Dynamic Route Generation

```typescript
// lib/routes.ts
interface RouteParams {
  locale: Locale;
  [key: string]: string;
}

class RouteGenerator {
  // Generate localized route
  static generate(pattern: string, params: RouteParams): string {
    let path = pattern;
    
    Object.entries(params).forEach(([key, value]) => {
      path = path.replace(`[${key}]`, value);
    });
    
    return path;
  }
  
  // Generate tour detail URL
  static tourDetail(slug: string, locale: Locale): string {
    return this.generate(LOCALIZED_ROUTES.tourDetail, { locale, slug });
  }
  
  // Generate visa detail URL
  static visaDetail(category: string, slug: string, locale: Locale): string {
    return this.generate(LOCALIZED_ROUTES.visaDetail, { locale, category, slug });
  }
  
  // Generate category activities URL
  static categoryActivities(category: string, locale: Locale): string {
    return this.generate(LOCALIZED_ROUTES.categoryActivities, { locale, category });
  }
  
  // Generate booking URL
  static booking(id: string, locale: Locale): string {
    return this.generate(LOCALIZED_ROUTES.booking, { locale, id });
  }
}
```

#### SEO and Alternate Links

```typescript
// app/[locale]/city-tour/tour-details/[slug]/page.tsx
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { locale, slug } = params;
  const destination = await getDestinationBySlug(slug);
  
  return {
    title: destination.seoMetadata.title[locale],
    description: destination.seoMetadata.description[locale],
    keywords: destination.seoMetadata.keywords,
    openGraph: {
      title: destination.seoMetadata.title[locale],
      description: destination.seoMetadata.description[locale],
      images: [destination.seoMetadata.ogImage],
      url: `/${locale}/city-tour/tour-details/${slug}`,
    },
    alternates: {
      canonical: `/${locale}/city-tour/tour-details/${slug}`,
      languages: {
        'en': `/en/city-tour/tour-details/${slug}`,
        'ar': `/ar/city-tour/tour-details/${slug}`,
        'hi': `/hi/city-tour/tour-details/${slug}`,
      },
    },
  };
}
```

### State Management Architecture

#### Server State (TanStack Query)

```typescript
// hooks/useDestinations.ts
import { useQuery, useInfiniteQuery } from '@tanstack/react-query';

export function useDestinations(filters?: DestinationFilters) {
  return useQuery({
    queryKey: ['destinations', filters],
    queryFn: () => destinationService.getDestinations(filters),
    staleTime: 5 * 60 * 1000, // 5 minutes
    gcTime: 10 * 60 * 1000, // 10 minutes
  });
}

export function useInfiniteDestinations(filters?: DestinationFilters) {
  return useInfiniteQuery({
    queryKey: ['destinations', 'infinite', filters],
    queryFn: ({ pageParam = 1 }) => 
      destinationService.getDestinations(filters, undefined, pageParam),
    getNextPageParam: (lastPage) => {
      const { page, totalPages } = lastPage.meta;
      return page < totalPages ? page + 1 : undefined;
    },
    initialPageParam: 1,
    staleTime: 5 * 60 * 1000,
  });
}

export function useDestinationDetail(slug: string) {
  return useQuery({
    queryKey: ['destination', slug],
    queryFn: () => destinationService.getDestinationBySlug(slug),
    staleTime: 10 * 60 * 1000, // 10 minutes
  });
}
```

#### Client State (React Context)

```typescript
// contexts/LocaleContext.tsx
interface LocaleContextValue {
  locale: Locale;
  setLocale: (locale: Locale) => void;
  t: (key: string, params?: Record<string, any>) => string;
  formatDate: (date: Date | string) => string;
  formatNumber: (value: number) => string;
  isRTL: boolean;
}

export const LocaleContext = createContext<LocaleContextValue | undefined>(undefined);

export function LocaleProvider({ children, initialLocale }: Props) {
  const [locale, setLocaleState] = useState<Locale>(initialLocale);
  const i18nService = useMemo(() => new I18nService(locale), [locale]);
  
  const setLocale = useCallback((newLocale: Locale) => {
    setLocaleState(newLocale);
    i18nService.setLocale(newLocale);
    // Update URL with new locale
    router.push(router.pathname, router.asPath, { locale: newLocale });
  }, [i18nService]);
  
  const value = {
    locale,
    setLocale,
    t: i18nService.t.bind(i18nService),
    formatDate: i18nService.formatDate.bind(i18nService),
    formatNumber: i18nService.formatNumber.bind(i18nService),
    isRTL: i18nService.isRTL(),
  };
  
  return <LocaleContext.Provider value={value}>{children}</LocaleContext.Provider>;
}

export function useLocale() {
  const context = useContext(LocaleContext);
  if (!context) throw new Error('useLocale must be used within LocaleProvider');
  return context;
}
```

```typescript
// contexts/CurrencyContext.tsx
interface CurrencyContextValue {
  currency: Currency;
  setCurrency: (currency: Currency) => void;
  convert: (amount: number, from: Currency) => number;
  format: (amount: number, currency?: Currency) => string;
  formatDual: (amount: number, originalCurrency: Currency) => string;
}

export const CurrencyContext = createContext<CurrencyContextValue | undefined>(undefined);

export function CurrencyProvider({ children, initialCurrency }: Props) {
  const [currency, setCurrencyState] = useState<Currency>(initialCurrency);
  const currencyService = useMemo(() => new CurrencyService(currency), [currency]);
  
  const setCurrency = useCallback((newCurrency: Currency) => {
    setCurrencyState(newCurrency);
    currencyService.setCurrency(newCurrency);
  }, [currencyService]);
  
  const value = {
    currency,
    setCurrency,
    convert: currencyService.convert.bind(currencyService),
    format: currencyService.format.bind(currencyService),
    formatDual: currencyService.formatDual.bind(currencyService),
  };
  
  return <CurrencyContext.Provider value={value}>{children}</CurrencyContext.Provider>;
}

export function useCurrency() {
  const context = useContext(CurrencyContext);
  if (!context) throw new Error('useCurrency must be used within CurrencyProvider');
  return context;
}
```

```typescript
// contexts/AuthContext.tsx
interface AuthContextValue {
  user: User | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  login: (email: string, password: string) => Promise<void>;
  register: (data: RegisterRequest) => Promise<void>;
  logout: () => Promise<void>;
  updateProfile: (updates: Partial<User>) => Promise<void>;
}

export const AuthContext = createContext<AuthContextValue | undefined>(undefined);

export function AuthProvider({ children }: Props) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  
  // Initialize auth state from storage
  useEffect(() => {
    const initAuth = async () => {
      const token = localStorage.getItem('auth_token');
      if (token) {
        try {
          const currentUser = await authService.getCurrentUser();
          setUser(currentUser);
        } catch (error) {
          localStorage.removeItem('auth_token');
        }
      }
      setIsLoading(false);
    };
    
    initAuth();
  }, []);
  
  const login = async (email: string, password: string) => {
    const response = await authService.login({ email, password });
    localStorage.setItem('auth_token', response.token);
    setUser(response.user);
  };
  
  const register = async (data: RegisterRequest) => {
    const response = await authService.register(data);
    localStorage.setItem('auth_token', response.token);
    setUser(response.user);
  };
  
  const logout = async () => {
    await authService.logout();
    localStorage.removeItem('auth_token');
    setUser(null);
  };
  
  const updateProfile = async (updates: Partial<User>) => {
    const updatedUser = await authService.updateProfile(updates);
    setUser(updatedUser);
  };
  
  const value = {
    user,
    isAuthenticated: !!user,
    isLoading,
    login,
    register,
    logout,
    updateProfile,
  };
  
  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
}
```


### Design System Specifications

#### Color Palette

```typescript
// tailwind.config.ts - Color system
const colors = {
  // Primary - Luxury Blue
  primary: {
    50: '#eff6ff',
    100: '#dbeafe',
    200: '#bfdbfe',
    300: '#93c5fd',
    400: '#60a5fa',
    500: '#3b82f6',  // Main primary
    600: '#2563eb',
    700: '#1d4ed8',
    800: '#1e40af',
    900: '#1e3a8a',
    950: '#172554',
  },
  
  // Secondary - Warm Gold
  secondary: {
    50: '#fefce8',
    100: '#fef9c3',
    200: '#fef08a',
    300: '#fde047',
    400: '#facc15',
    500: '#eab308',  // Main secondary
    600: '#ca8a04',
    700: '#a16207',
    800: '#854d0e',
    900: '#713f12',
    950: '#422006',
  },
  
  // Accent - Teal
  accent: {
    50: '#f0fdfa',
    100: '#ccfbf1',
    200: '#99f6e4',
    300: '#5eead4',
    400: '#2dd4bf',
    500: '#14b8a6',  // Main accent
    600: '#0d9488',
    700: '#0f766e',
    800: '#115e59',
    900: '#134e4a',
    950: '#042f2e',
  },
  
  // Neutral - Sophisticated Grays
  neutral: {
    50: '#fafafa',
    100: '#f5f5f5',
    200: '#e5e5e5',
    300: '#d4d4d4',
    400: '#a3a3a3',
    500: '#737373',
    600: '#525252',
    700: '#404040',
    800: '#262626',
    900: '#171717',
    950: '#0a0a0a',
  },
  
  // Semantic Colors
  success: {
    light: '#d1fae5',
    DEFAULT: '#10b981',
    dark: '#065f46',
  },
  warning: {
    light: '#fef3c7',
    DEFAULT: '#f59e0b',
    dark: '#92400e',
  },
  error: {
    light: '#fee2e2',
    DEFAULT: '#ef4444',
    dark: '#991b1b',
  },
  info: {
    light: '#dbeafe',
    DEFAULT: '#3b82f6',
    dark: '#1e40af',
  },
};
```

#### Typography Scale

```typescript
// tailwind.config.ts - Typography
const typography = {
  fontFamily: {
    sans: ['Inter', 'system-ui', 'sans-serif'],
    serif: ['Playfair Display', 'Georgia', 'serif'],
    mono: ['JetBrains Mono', 'monospace'],
  },
  
  fontSize: {
    'xs': ['0.75rem', { lineHeight: '1rem' }],      // 12px
    'sm': ['0.875rem', { lineHeight: '1.25rem' }],  // 14px
    'base': ['1rem', { lineHeight: '1.5rem' }],     // 16px
    'lg': ['1.125rem', { lineHeight: '1.75rem' }],  // 18px
    'xl': ['1.25rem', { lineHeight: '1.75rem' }],   // 20px
    '2xl': ['1.5rem', { lineHeight: '2rem' }],      // 24px
    '3xl': ['1.875rem', { lineHeight: '2.25rem' }], // 30px
    '4xl': ['2.25rem', { lineHeight: '2.5rem' }],   // 36px
    '5xl': ['3rem', { lineHeight: '1' }],           // 48px
    '6xl': ['3.75rem', { lineHeight: '1' }],        // 60px
    '7xl': ['4.5rem', { lineHeight: '1' }],         // 72px
  },
  
  fontWeight: {
    light: '300',
    normal: '400',
    medium: '500',
    semibold: '600',
    bold: '700',
    extrabold: '800',
  },
};
```

#### Spacing and Layout

```typescript
// tailwind.config.ts - Spacing
const spacing = {
  // Base spacing scale (4px increments)
  0: '0',
  1: '0.25rem',   // 4px
  2: '0.5rem',    // 8px
  3: '0.75rem',   // 12px
  4: '1rem',      // 16px
  5: '1.25rem',   // 20px
  6: '1.5rem',    // 24px
  8: '2rem',      // 32px
  10: '2.5rem',   // 40px
  12: '3rem',     // 48px
  16: '4rem',     // 64px
  20: '5rem',     // 80px
  24: '6rem',     // 96px
  32: '8rem',     // 128px
  40: '10rem',    // 160px
  48: '12rem',    // 192px
  56: '14rem',    // 224px
  64: '16rem',    // 256px
};

const borderRadius = {
  none: '0',
  sm: '0.125rem',   // 2px
  DEFAULT: '0.25rem', // 4px
  md: '0.375rem',   // 6px
  lg: '0.5rem',     // 8px
  xl: '0.75rem',    // 12px
  '2xl': '1rem',    // 16px
  '3xl': '1.5rem',  // 24px
  full: '9999px',
};

const boxShadow = {
  sm: '0 1px 2px 0 rgb(0 0 0 / 0.05)',
  DEFAULT: '0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1)',
  md: '0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)',
  lg: '0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)',
  xl: '0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1)',
  '2xl': '0 25px 50px -12px rgb(0 0 0 / 0.25)',
  inner: 'inset 0 2px 4px 0 rgb(0 0 0 / 0.05)',
  none: 'none',
};
```

#### Responsive Breakpoints

```typescript
// tailwind.config.ts - Breakpoints
const screens = {
  'sm': '640px',   // Mobile landscape
  'md': '768px',   // Tablet portrait
  'lg': '1024px',  // Tablet landscape / Small desktop
  'xl': '1280px',  // Desktop
  '2xl': '1536px', // Large desktop
};
```

#### Component Variants

```typescript
// Button variants
const buttonVariants = {
  primary: 'bg-primary-600 text-white hover:bg-primary-700 active:bg-primary-800',
  secondary: 'bg-secondary-500 text-neutral-900 hover:bg-secondary-600 active:bg-secondary-700',
  outline: 'border-2 border-primary-600 text-primary-600 hover:bg-primary-50 active:bg-primary-100',
  ghost: 'text-primary-600 hover:bg-primary-50 active:bg-primary-100',
  destructive: 'bg-error text-white hover:bg-error-dark',
};

const buttonSizes = {
  sm: 'px-3 py-1.5 text-sm',
  md: 'px-4 py-2 text-base',
  lg: 'px-6 py-3 text-lg',
};

// Card variants
const cardVariants = {
  default: 'bg-white border border-neutral-200',
  elevated: 'bg-white shadow-lg',
  outlined: 'bg-white border-2 border-neutral-300',
};

const cardPadding = {
  none: 'p-0',
  sm: 'p-4',
  md: 'p-6',
  lg: 'p-8',
};
```

#### Animation and Transitions

```typescript
// tailwind.config.ts - Animations
const animation = {
  'fade-in': 'fadeIn 0.3s ease-in',
  'fade-out': 'fadeOut 0.3s ease-out',
  'slide-up': 'slideUp 0.3s ease-out',
  'slide-down': 'slideDown 0.3s ease-out',
  'scale-in': 'scaleIn 0.2s ease-out',
  'spin': 'spin 1s linear infinite',
};

const keyframes = {
  fadeIn: {
    '0%': { opacity: '0' },
    '100%': { opacity: '1' },
  },
  fadeOut: {
    '0%': { opacity: '1' },
    '100%': { opacity: '0' },
  },
  slideUp: {
    '0%': { transform: 'translateY(10px)', opacity: '0' },
    '100%': { transform: 'translateY(0)', opacity: '1' },
  },
  slideDown: {
    '0%': { transform: 'translateY(-10px)', opacity: '0' },
    '100%': { transform: 'translateY(0)', opacity: '1' },
  },
  scaleIn: {
    '0%': { transform: 'scale(0.95)', opacity: '0' },
    '100%': { transform: 'scale(1)', opacity: '1' },
  },
};

const transitionDuration = {
  fast: '150ms',
  normal: '300ms',
  slow: '500ms',
};
```


## Error Handling

### Error Classification

```typescript
// types/error.types.ts
enum ErrorType {
  NETWORK_ERROR = 'NETWORK_ERROR',
  VALIDATION_ERROR = 'VALIDATION_ERROR',
  AUTHENTICATION_ERROR = 'AUTHENTICATION_ERROR',
  AUTHORIZATION_ERROR = 'AUTHORIZATION_ERROR',
  NOT_FOUND_ERROR = 'NOT_FOUND_ERROR',
  SERVER_ERROR = 'SERVER_ERROR',
  TIMEOUT_ERROR = 'TIMEOUT_ERROR',
  UNKNOWN_ERROR = 'UNKNOWN_ERROR',
}

interface AppError {
  type: ErrorType;
  message: string;
  code?: string;
  details?: Record<string, any>;
  statusCode?: number;
}
```

### Error Handling Strategy

```typescript
// lib/error-handler.ts
class ErrorHandler {
  // Convert API errors to user-friendly messages
  static handleAPIError(error: any): AppError {
    if (error.response) {
      // Server responded with error status
      const statusCode = error.response.status;
      
      switch (statusCode) {
        case 400:
          return {
            type: ErrorType.VALIDATION_ERROR,
            message: 'Please check your input and try again',
            statusCode,
            details: error.response.data.details,
          };
        case 401:
          return {
            type: ErrorType.AUTHENTICATION_ERROR,
            message: 'Please log in to continue',
            statusCode,
          };
        case 403:
          return {
            type: ErrorType.AUTHORIZATION_ERROR,
            message: 'You do not have permission to perform this action',
            statusCode,
          };
        case 404:
          return {
            type: ErrorType.NOT_FOUND_ERROR,
            message: 'The requested resource was not found',
            statusCode,
          };
        case 500:
        case 502:
        case 503:
          return {
            type: ErrorType.SERVER_ERROR,
            message: 'Something went wrong on our end. Please try again later',
            statusCode,
          };
        default:
          return {
            type: ErrorType.UNKNOWN_ERROR,
            message: 'An unexpected error occurred',
            statusCode,
          };
      }
    } else if (error.request) {
      // Request made but no response
      return {
        type: ErrorType.NETWORK_ERROR,
        message: 'Unable to connect. Please check your internet connection',
      };
    } else {
      // Something else happened
      return {
        type: ErrorType.UNKNOWN_ERROR,
        message: error.message || 'An unexpected error occurred',
      };
    }
  }
  
  // Log errors for debugging
  static logError(error: AppError, context?: string): void {
    if (process.env.NODE_ENV === 'development') {
      console.error(`[${context || 'Error'}]`, error);
    }
    
    // In production, send to error tracking service
    // e.g., Sentry, LogRocket, etc.
  }
}
```

### Error Boundary Component

```typescript
// components/shared/error-boundary.tsx
interface ErrorBoundaryProps {
  children: React.ReactNode;
  fallback?: React.ReactNode;
  onError?: (error: Error, errorInfo: React.ErrorInfo) => void;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends React.Component<ErrorBoundaryProps, ErrorBoundaryState> {
  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }
  
  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    ErrorHandler.logError(
      {
        type: ErrorType.UNKNOWN_ERROR,
        message: error.message,
      },
      'ErrorBoundary'
    );
    
    this.props.onError?.(error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="flex flex-col items-center justify-center min-h-screen p-4">
          <h1 className="text-2xl font-bold text-neutral-900 mb-4">
            Something went wrong
          </h1>
          <p className="text-neutral-600 mb-6">
            We're sorry for the inconvenience. Please try refreshing the page.
          </p>
          <button
            onClick={() => window.location.reload()}
            className="px-6 py-3 bg-primary-600 text-white rounded-lg hover:bg-primary-700"
          >
            Refresh Page
          </button>
        </div>
      );
    }
    
    return this.props.children;
  }
}
```

### Loading States

```typescript
// components/shared/loading-skeleton.tsx
interface SkeletonProps {
  variant?: 'text' | 'circular' | 'rectangular';
  width?: string | number;
  height?: string | number;
  className?: string;
}

export function Skeleton({ variant = 'rectangular', width, height, className }: SkeletonProps) {
  const baseClasses = 'animate-pulse bg-neutral-200';
  const variantClasses = {
    text: 'rounded',
    circular: 'rounded-full',
    rectangular: 'rounded-lg',
  };
  
  return (
    <div
      className={cn(baseClasses, variantClasses[variant], className)}
      style={{ width, height }}
    />
  );
}

// Destination card skeleton
export function DestinationCardSkeleton() {
  return (
    <div className="bg-white rounded-lg shadow-md overflow-hidden">
      <Skeleton variant="rectangular" height={200} />
      <div className="p-4 space-y-3">
        <Skeleton variant="text" height={24} width="80%" />
        <Skeleton variant="text" height={16} width="60%" />
        <div className="flex justify-between items-center mt-4">
          <Skeleton variant="text" height={20} width={80} />
          <Skeleton variant="rectangular" height={36} width={100} />
        </div>
      </div>
    </div>
  );
}
```

### Custom Error Pages

```typescript
// app/[locale]/not-found.tsx
export default function NotFound() {
  const t = useTranslations('errors');
  
  return (
    <div className="flex flex-col items-center justify-center min-h-screen p-4">
      <h1 className="text-6xl font-bold text-primary-600 mb-4">404</h1>
      <h2 className="text-2xl font-semibold text-neutral-900 mb-2">
        {t('notFound.title')}
      </h2>
      <p className="text-neutral-600 mb-8 text-center max-w-md">
        {t('notFound.description')}
      </p>
      <div className="flex gap-4">
        <Link href="/">
          <Button variant="primary">{t('notFound.goHome')}</Button>
        </Link>
        <Link href="/tours">
          <Button variant="outline">{t('notFound.browseTours')}</Button>
        </Link>
      </div>
    </div>
  );
}

// app/[locale]/error.tsx
'use client';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  const t = useTranslations('errors');
  
  useEffect(() => {
    ErrorHandler.logError(
      {
        type: ErrorType.UNKNOWN_ERROR,
        message: error.message,
      },
      'GlobalError'
    );
  }, [error]);
  
  return (
    <div className="flex flex-col items-center justify-center min-h-screen p-4">
      <h1 className="text-6xl font-bold text-error mb-4">500</h1>
      <h2 className="text-2xl font-semibold text-neutral-900 mb-2">
        {t('serverError.title')}
      </h2>
      <p className="text-neutral-600 mb-8 text-center max-w-md">
        {t('serverError.description')}
      </p>
      <div className="flex gap-4">
        <Button variant="primary" onClick={reset}>
          {t('serverError.tryAgain')}
        </Button>
        <Link href="/">
          <Button variant="outline">{t('serverError.goHome')}</Button>
        </Link>
      </div>
    </div>
  );
}
```

### Form Validation

```typescript
// lib/validators.ts
import { z } from 'zod';

// Booking form validation
export const travelerInfoSchema = z.object({
  firstName: z.string().min(2, 'First name must be at least 2 characters'),
  lastName: z.string().min(2, 'Last name must be at least 2 characters'),
  email: z.string().email('Please enter a valid email address'),
  phone: z.string().regex(/^\+?[1-9]\d{1,14}$/, 'Please enter a valid phone number'),
  dateOfBirth: z.string().refine((date) => {
    const age = new Date().getFullYear() - new Date(date).getFullYear();
    return age >= 18;
  }, 'Traveler must be at least 18 years old'),
  passportNumber: z.string().optional(),
});

export const bookingSchema = z.object({
  packageId: z.string().uuid(),
  travelDate: z.string().refine((date) => {
    return new Date(date) > new Date();
  }, 'Travel date must be in the future'),
  travelers: z.array(travelerInfoSchema).min(1, 'At least one traveler is required'),
  contactInfo: z.object({
    email: z.string().email(),
    phone: z.string(),
    alternatePhone: z.string().optional(),
  }),
  specialRequests: z.string().max(500, 'Special requests must be less than 500 characters').optional(),
});

// Auth validation
export const loginSchema = z.object({
  email: z.string().email('Please enter a valid email address'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
});

export const registerSchema = z.object({
  email: z.string().email('Please enter a valid email address'),
  password: z.string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Password must contain at least one uppercase letter')
    .regex(/[0-9]/, 'Password must contain at least one number'),
  confirmPassword: z.string(),
  firstName: z.string().min(2, 'First name must be at least 2 characters'),
  lastName: z.string().min(2, 'Last name must be at least 2 characters'),
  phone: z.string().optional(),
}).refine((data) => data.password === data.confirmPassword, {
  message: 'Passwords do not match',
  path: ['confirmPassword'],
});
```


## Testing Strategy

### Testing Approach

The platform will employ a comprehensive dual testing strategy combining unit tests for specific examples and edge cases with property-based tests for universal behavioral properties.

### Unit Testing

Unit tests will focus on:
- Specific examples demonstrating correct behavior
- Edge cases and boundary conditions
- Error handling scenarios
- Integration points between components
- UI component rendering with specific props

**Technology**: Vitest for unit and component testing

**Coverage Areas**:
- Component rendering and props handling
- Service layer methods with specific inputs
- Utility functions with edge cases
- Form validation with invalid inputs
- Error boundary behavior
- Mock API responses

### Property-Based Testing

Property-based tests will verify universal properties across randomized inputs to ensure correctness at scale.

**Technology**: fast-check (JavaScript/TypeScript property-based testing library)

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with reference to design document property
- Tag format: `Feature: modern-tourism-platform-upgrade, Property {number}: {property_text}`

**Coverage Areas**:
- Search and filtering logic across random inputs
- Currency conversion accuracy across all currency pairs
- URL generation and preservation across all entity types
- Form validation across random valid/invalid inputs
- Data persistence and retrieval (round-trip properties)
- Internationalization across all supported locales
- Sorting and ordering across random datasets

### End-to-End Testing

**Technology**: Playwright for cross-browser e2e testing

**Coverage Areas**:
- Complete booking flow from search to confirmation
- Authentication flows (login, register, logout)
- Multi-language navigation and content display
- Currency switching and price updates
- Responsive behavior across viewports
- SEO metadata and structured data presence

### Testing Organization

```
tests/
├── unit/
│   ├── components/
│   ├── services/
│   ├── hooks/
│   └── lib/
├── property/
│   ├── search.property.test.ts
│   ├── currency.property.test.ts
│   ├── i18n.property.test.ts
│   ├── url.property.test.ts
│   ├── validation.property.test.ts
│   └── booking.property.test.ts
└── e2e/
    ├── booking-flow.spec.ts
    ├── authentication.spec.ts
    ├── search-and-filter.spec.ts
    └── internationalization.spec.ts
```

### Property-Based Testing Example

```typescript
// tests/property/currency.property.test.ts
import fc from 'fast-check';
import { describe, it, expect } from 'vitest';
import { CurrencyService } from '@/services/currency/currency.service';

describe('Currency Conversion Properties', () => {
  const currencyService = new CurrencyService('AED');
  
  it('Feature: modern-tourism-platform-upgrade, Property 1: Currency conversion round trip', () => {
    fc.assert(
      fc.property(
        fc.double({ min: 0.01, max: 1000000 }),
        fc.constantFrom('AED', 'USD', 'EUR', 'GBP', 'INR'),
        (amount, currency) => {
          // Convert from base to target and back
          const converted = currencyService.convert(amount, 'AED', currency);
          const roundTrip = currencyService.convert(converted, currency, 'AED');
          
          // Should be approximately equal (accounting for floating point)
          expect(Math.abs(roundTrip - amount)).toBeLessThan(0.01);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Natural Language Query Parsing

For any natural language search query containing location, price range, or duration information, the search service should correctly extract these parameters into structured filter objects.

**Validates: Requirements 4.2, 4.3**

### Property 2: Recent Search Persistence

For any user who performs a search, that search query should be stored and retrievable from the recent searches list, maintaining chronological order with most recent first.

**Validates: Requirements 4.6**

### Property 3: Destination Sorting Correctness

For any list of destinations and any sort criteria (price, rating, popularity, name), applying the sort should order the destinations correctly according to the specified field and direction (ascending or descending).

**Validates: Requirements 5.2**

### Property 4: Filter Result Count Accuracy

For any set of destination filters applied, the displayed count of matching destinations should equal the actual number of destinations in the filtered result set.

**Validates: Requirements 5.7**

### Property 5: Booking Form Validation

For any booking step with required fields, attempting to proceed with missing or invalid data should prevent navigation to the next step and display appropriate validation errors.

**Validates: Requirements 7.3**

### Property 6: Booking Data Persistence Across Steps

For any data entered in a booking flow step, navigating to another step and returning should preserve all previously entered data without loss.

**Validates: Requirements 7.5**

### Property 7: Email and Password Validation

For any email and password input, the validation should correctly accept valid inputs (properly formatted email, password with 8+ characters, one uppercase, one number) and reject invalid inputs with specific error messages.

**Validates: Requirements 8.2**

### Property 8: Authentication Token Storage

For any successful authentication (login or register), a JWT token structure should be stored in local storage and retrievable for subsequent authenticated requests.

**Validates: Requirements 8.3**

### Property 9: Protected Route Access Control

For any protected route (booking, profile), unauthenticated access attempts should redirect to the login page, while authenticated access should allow normal page rendering.

**Validates: Requirements 8.4**

### Property 10: Logout State Clearing

For any authenticated user who logs out, the authentication state should be completely cleared, including token removal from storage and user object reset to null.

**Validates: Requirements 8.5**

### Property 11: CRUD Operations Completeness

For any entity type (Destination, Package, Review, User, Booking), the mock API should support create, read, update, and delete operations that correctly modify the data store.

**Validates: Requirements 9.3**

### Property 12: Paginated Response Structure

For any list endpoint in the mock API, the response should include pagination metadata (page, pageSize, totalCount, totalPages) and the items array should respect the page size limit.

**Validates: Requirements 9.5**

### Property 13: Error Response Simulation

For any mock API endpoint configured to simulate an error condition, the response should return the appropriate HTTP status code (404, 500) and error message structure.

**Validates: Requirements 9.6**

### Property 14: AI Assistant Data References

For any AI assistant query about destinations or packages, the response should reference actual destinations or packages from the data store, not fabricated information.

**Validates: Requirements 12.4**

### Property 15: AI Conversation Context Preservation

For any conversation with the AI assistant, subsequent messages should have access to previous message context, enabling coherent multi-turn conversations.

**Validates: Requirements 12.5**

### Property 16: Destination View Tracking

For any destination detail page viewed by a user, the view should be stored in local storage with timestamp, and retrievable for display in recently viewed sections.

**Validates: Requirements 13.1**

### Property 17: Recently Viewed Display

For any user with destination viewing history, the homepage should display those destinations in reverse chronological order (most recent first).

**Validates: Requirements 13.2**

### Property 18: Recommendation Similarity

For any user viewing history, recommended destinations should share at least one attribute (category, location, price range) with previously viewed destinations.

**Validates: Requirements 13.3**

### Property 19: Search Query Tracking

For any search query performed, the query should be stored and contribute to improved auto-suggestions for future searches.

**Validates: Requirements 13.4**

### Property 20: Unique Meta Tags Generation

For any destination page, unique meta title and description tags should be generated based on the destination's SEO metadata, with no two destinations sharing identical meta tags.

**Validates: Requirements 16.1**

### Property 21: Structured Data Presence

For any destination, review, or package page, JSON-LD structured data should be present in the page HTML with all required schema.org properties populated.

**Validates: Requirements 16.2**

### Property 22: Canonical URL Presence

For any page in the application, a canonical URL should be present in the HTML head, pointing to the authoritative version of that page.

**Validates: Requirements 16.4**

### Property 23: API Error Handling with Retry

For any failed API request, the UI should display a user-friendly error message with a retry option, and clicking retry should re-attempt the request.

**Validates: Requirements 17.2**

### Property 24: Analytics Event Tracking

For any key user action (search, view destination, start booking, complete booking), an analytics tracking event should be fired with appropriate event data.

**Validates: Requirements 18.1**

### Property 25: Page View Tracking on Route Change

For any route change in the Next.js App Router, a page view tracking event should be fired with the new route path.

**Validates: Requirements 18.3**

### Property 26: URL Pattern Preservation

For any entity (tour, visa, activity), the generated URL should match the legacy URL pattern exactly, preserving the hierarchy and slug format (kebab-case).

**Validates: Requirements 21.1, 21.3, 21.4**

### Property 27: URL Redirect Configuration

For any URL in the legacy sitemap that has changed structure, a 301 redirect should be configured to redirect to the new URL, preserving SEO equity.

**Validates: Requirements 21.2**

### Property 28: Legacy URL Backward Compatibility

For any URL from the existing sitemap, accessing that URL should resolve to the correct page without 404 errors, either directly or through redirects.

**Validates: Requirements 21.5**

### Property 29: Query Parameter Preservation

For any URL with query parameters (filters, sorting), the parameters should be preserved in the URL and correctly applied to the page state when the URL is accessed.

**Validates: Requirements 21.7**

### Property 30: Browser Language Detection

For any browser with language preferences set, the platform should detect the preferred language and display content in that language if supported, otherwise falling back to English.

**Validates: Requirements 22.2**

### Property 31: UI Translation Completeness

For any UI element, navigation item, form label, or error message, translations should be available in all supported languages (en, ar, hi).

**Validates: Requirements 22.5**

### Property 32: RTL Layout for Arabic

For any page when Arabic language is selected, the layout direction should be right-to-left (RTL), with all UI elements properly mirrored.

**Validates: Requirements 22.6**

### Property 33: Language Preference Persistence

For any language selection made by a user, the preference should be stored in local storage and cookies, and automatically applied on subsequent visits.

**Validates: Requirements 22.7**

### Property 34: URL Structure Consistency Across Locales

For any route, the URL structure should be consistent across all language versions, differing only in the locale prefix (e.g., /en/tours, /ar/tours, /hi/tours).

**Validates: Requirements 22.9**

### Property 35: Hreflang Tag Presence

For any page, hreflang tags should be present in the HTML head for all supported language versions, enabling proper SEO across languages.

**Validates: Requirements 22.10**

### Property 36: Geolocation Currency Detection

For any user geolocation, the platform should detect and set the appropriate currency for that region (e.g., AED for UAE, USD for US, EUR for Europe).

**Validates: Requirements 23.2**

### Property 37: Currency Display Formatting

For any price displayed in any currency, the formatting should include the correct currency symbol, decimal places, and thousand separators according to the currency and locale conventions.

**Validates: Requirements 23.4, 23.7, 23.8**

### Property 38: Currency Conversion Accuracy

For any amount converted between any two supported currencies, the conversion should use the current exchange rate and produce an accurate result within 0.01 of the expected value.

**Validates: Requirements 23.5**

### Property 39: Currency Preference Persistence

For any currency selection made by a user, the preference should be stored in local storage and cookies, and automatically applied on subsequent visits.

**Validates: Requirements 23.6**

### Property 40: Dynamic Currency Update

For any currency change, all displayed prices throughout the application should update to the new currency without requiring a page reload.

**Validates: Requirements 23.9**

### Property 41: Translation Fallback to English

For any missing translation key in a non-English language, the system should fall back to the English translation rather than displaying the raw translation key.

**Validates: Requirements 24.3**

### Property 42: Locale-Aware Date Formatting

For any date and any locale, the date should be formatted according to that locale's conventions (e.g., MM/DD/YYYY for en-US, DD/MM/YYYY for en-GB).

**Validates: Requirements 24.6**

### Property 43: Pluralization Rules

For any count and any language, the correct plural form should be used according to that language's pluralization rules (e.g., "1 item" vs "2 items" in English, different rules for Arabic).

**Validates: Requirements 24.7**

### Property 44: Locale-Aware Sorting

For any list of items and any locale, sorting should follow that locale's collation rules (e.g., alphabetical order differs between English and Arabic).

**Validates: Requirements 24.8**

