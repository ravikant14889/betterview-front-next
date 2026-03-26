# Implementation Plan: Modern Tourism Platform Upgrade

## Overview

This implementation plan transforms betterviewtourism.com into a modern, enterprise-grade tourism platform using Next.js 16, TypeScript, and a comprehensive design system. The platform features intelligent search, multi-language/multi-currency support, AI-powered recommendations, and a conversion-optimized booking flow. All tasks build incrementally, with each step validating functionality through code before proceeding.

## Technology Stack

- Next.js 16 (App Router) with TypeScript strict mode
- shadcn/ui + Radix UI + Tailwind CSS
- TanStack Query for server state management
- next-intl for internationalization
- React Hook Form + Zod for form validation
- Vitest + fast-check for testing

## Tasks

- [~] 1. Project setup and core infrastructure
  - Initialize Next.js 16 project with TypeScript strict mode
  - Configure Tailwind CSS with custom design system tokens
  - Set up folder structure (app/, components/, modules/, services/, hooks/, lib/, types/)
  - Install and configure core dependencies (shadcn/ui, TanStack Query, next-intl, Zod)
  - Create environment configuration files (.env.local, .env.production)
  - Set up TypeScript path aliases (@/, @/components, @/services, etc.)
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 19.1, 19.2_

- [ ] 2. Type definitions and data models
  - [~] 2.1 Create core entity type definitions
    - Define Destination, Package, Booking, User, Review interfaces in types/ directory
    - Define Location, DestinationImage, ItineraryDay, PackagePricing interfaces
    - Define LocalizedString, Locale, Currency types
    - Define API response types (APIResponse, PaginatedResponse, APIError)
    - Define SEOMetadata interface
    - _Requirements: 9.1, 9.5_

  - [~] 2.2 Write property test for type safety
    - **Property 11: CRUD Operations Completeness**
    - **Validates: Requirements 9.3**

- [ ] 3. Design system foundation
  - [~] 3.1 Configure Tailwind with luxury color palette
    - Define primary (luxury blue), secondary (warm gold), accent (teal) color scales
    - Configure neutral grays, semantic colors (success, warning, error, info)
    - Set up typography scale with Inter and Playfair Display fonts
    - Configure spacing scale, border radius, box shadows
    - Define responsive breakpoints (sm: 640px, md: 768px, lg: 1024px, xl: 1280px, 2xl: 1536px)
    - _Requirements: 2.1, 2.2_


  - [~] 3.2 Install and configure shadcn/ui base components
    - Initialize shadcn/ui with CLI
    - Install Button, Card, Input, Select, Modal, Tabs, Badge components
    - Customize component variants to match design system
    - Create component documentation with usage examples
    - _Requirements: 2.5, 14.1, 14.2_

  - [~] 3.3 Write unit tests for design system components
    - Test button variants and sizes render correctly
    - Test card variants and padding options
    - Test component accessibility (keyboard navigation, ARIA labels)
    - _Requirements: 14.3, 14.4, 20.1, 20.2_

- [ ] 4. Internationalization infrastructure
  - [~] 4.1 Set up next-intl with locale routing
    - Install and configure next-intl
    - Create middleware for locale detection and routing
    - Set up locale routing with [locale] dynamic segment
    - Configure supported locales (en, ar, hi) and default locale (en)
    - _Requirements: 22.1, 22.4, 24.1_

  - [ ] 4.2 Create translation file structure
    - Create messages/ directory with en/, ar/, hi/ subdirectories
    - Organize translations by namespace (common.json, tours.json, visa.json, booking.json, errors.json)
    - Populate English translations for all UI elements
    - Add placeholder translations for Arabic and Hindi
    - _Requirements: 22.5, 24.2_

  - [ ] 4.3 Implement i18n service layer
    - Create I18nService class with translation methods
    - Implement locale-aware date formatting
    - Implement locale-aware number formatting
    - Implement RTL detection for Arabic
    - Create useLocale hook for accessing i18n context
    - _Requirements: 22.6, 24.6_

  - [ ] 4.4 Write property tests for i18n
    - **Property 31: UI Translation Completeness**
    - **Property 41: Translation Fallback to English**
    - **Property 42: Locale-Aware Date Formatting**
    - **Validates: Requirements 22.5, 24.3, 24.6**


- [ ] 5. Multi-currency system
  - [ ] 5.1 Create currency service layer
    - Define CurrencyConfig and ExchangeRates interfaces
    - Implement CurrencyService class with conversion logic
    - Create mock exchange rate data for AED, USD, EUR, GBP, INR
    - Implement currency formatting with locale-aware symbols and separators
    - Implement dual currency display (original + converted)
    - _Requirements: 23.4, 23.5, 23.7, 23.8, 24.5_

  - [ ] 5.2 Create currency context and hooks
    - Create CurrencyContext with provider
    - Implement useCurrency hook for accessing currency state
    - Add currency preference persistence to local storage and cookies
    - Implement geolocation-based currency detection (mock)
    - _Requirements: 23.2, 23.6_

  - [ ] 5.3 Write property tests for currency conversion
    - **Property 38: Currency Conversion Accuracy**
    - **Property 37: Currency Display Formatting**
    - **Property 40: Dynamic Currency Update**
    - **Validates: Requirements 23.5, 23.7, 23.8, 23.9**

- [ ] 6. Mock API layer and data store
  - [ ] 6.1 Create mock data store
    - Create mock-data.ts with in-memory data structures
    - Generate mock destinations (15-20 destinations across categories)
    - Generate mock packages with itineraries and pricing
    - Generate mock users, reviews, and bookings
    - Include localized content for all entities
    - _Requirements: 9.1, 9.2_

  - [ ] 6.2 Implement API client configuration
    - Create APIClient class with request methods (get, post, put, delete)
    - Implement simulated network latency (200-800ms)
    - Add locale and currency enrichment to all requests
    - Implement error response simulation
    - _Requirements: 9.2, 9.6, 11.1_

  - [ ] 6.3 Implement destination service
    - Create DestinationService with getDestinations, getDestinationBySlug, getTrendingDestinations
    - Implement filtering logic (category, price range, duration, rating, tags)
    - Implement sorting logic (price, rating, popularity, name)
    - Implement pagination with metadata
    - _Requirements: 5.1, 5.2, 9.3, 9.5_


  - [ ] 6.4 Implement search service
    - Create SearchService with search, getSuggestions, parseNaturalLanguage methods
    - Implement auto-suggestion logic with debouncing
    - Implement natural language query parsing (extract location, price, duration)
    - Implement recent searches storage and retrieval
    - _Requirements: 4.1, 4.2, 4.3, 4.6_

  - [ ] 6.5 Implement booking service
    - Create BookingService with createBooking, getBookingById, getUserBookings methods
    - Implement booking reference generation
    - Implement availability checking logic
    - Implement booking cancellation
    - _Requirements: 7.7, 9.3_

  - [ ] 6.6 Implement authentication service
    - Create AuthService with login, register, logout, getCurrentUser methods
    - Implement JWT token structure (mock)
    - Implement email and password validation
    - Implement token storage and retrieval
    - _Requirements: 8.1, 8.2, 8.3, 11.4_

  - [ ] 6.7 Write property tests for API services
    - **Property 3: Destination Sorting Correctness**
    - **Property 4: Filter Result Count Accuracy**
    - **Property 12: Paginated Response Structure**
    - **Validates: Requirements 5.2, 5.7, 9.5**

- [ ] 7. Checkpoint - Verify core infrastructure
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 8. Layout components and navigation
  - [ ] 8.1 Create root layout with providers
    - Create app/[locale]/layout.tsx with LocaleProvider, CurrencyProvider, AuthProvider
    - Configure TanStack Query provider with default options
    - Add ErrorBoundary wrapper
    - Include global styles and font imports
    - _Requirements: 1.3, 17.2_

  - [ ] 8.2 Create header component
    - Build Header with logo, navigation, language switcher, currency switcher, auth buttons
    - Implement responsive navigation with mobile hamburger menu
    - Add sticky header behavior on scroll
    - _Requirements: 15.4_


  - [ ] 8.3 Create language and currency switchers
    - Build LanguageSwitcher component with dropdown
    - Build CurrencySwitcher component with dropdown
    - Implement preference persistence on selection
    - Update URL with new locale on language change
    - _Requirements: 22.3, 22.7, 23.3, 23.6_

  - [ ] 8.4 Create footer component
    - Build Footer with links, social media icons, newsletter signup
    - Add copyright and legal links
    - Ensure responsive layout
    - _Requirements: 15.1_

  - [ ] 8.5 Write property tests for locale and currency switching
    - **Property 30: Browser Language Detection**
    - **Property 33: Language Preference Persistence**
    - **Property 36: Geolocation Currency Detection**
    - **Property 39: Currency Preference Persistence**
    - **Validates: Requirements 22.2, 22.7, 23.2, 23.6**

- [ ] 9. Routing and URL preservation
  - [ ] 9.1 Implement dynamic route structure
    - Create route files matching legacy URL patterns
    - Set up /[locale]/tours, /[locale]/city-tour/tour-details/[slug]
    - Set up /[locale]/visa/[category]/[slug]
    - Set up /[locale]/holidays-package, /[locale]/rent-cars
    - Set up /[locale]/[category]/activities
    - _Requirements: 21.1, 21.4_

  - [ ] 9.2 Create route generator utility
    - Implement RouteGenerator class with methods for each route type
    - Ensure kebab-case slug generation
    - Implement URL parameter substitution
    - _Requirements: 21.3_

  - [ ] 9.3 Configure 301 redirects for changed URLs
    - Create redirects configuration in next.config.js
    - Map legacy URLs to new structure where needed
    - _Requirements: 21.2_

  - [ ] 9.4 Write property tests for URL generation
    - **Property 26: URL Pattern Preservation**
    - **Property 28: Legacy URL Backward Compatibility**
    - **Property 29: Query Parameter Preservation**
    - **Validates: Requirements 21.1, 21.3, 21.5, 21.7**


- [ ] 10. Homepage conversion engine
  - [ ] 10.1 Create hero section component
    - Build HeroSection with compelling imagery and headline
    - Embed SearchBar component in hero
    - Add primary CTA button
    - Implement responsive design with mobile-first approach
    - _Requirements: 3.1, 3.2, 3.7_

  - [ ] 10.2 Create trending destinations section
    - Build TrendingDestinations component fetching from API
    - Display destination cards in responsive grid
    - Implement loading skeleton states
    - _Requirements: 3.3, 17.1_

  - [ ] 10.3 Create featured packages section
    - Build FeaturedPackages component with pricing display
    - Add quick booking CTAs on each package card
    - Implement currency-aware price formatting
    - _Requirements: 3.4_

  - [ ] 10.4 Create testimonials section
    - Build Testimonials component with customer reviews
    - Display ratings and verified badges
    - Implement carousel for multiple testimonials
    - _Requirements: 3.5_

  - [ ] 10.5 Create CTA banner
    - Build CTABanner component with prominent booking encouragement
    - Add compelling copy and action button
    - _Requirements: 3.6_

  - [ ] 10.6 Assemble homepage with SSR
    - Create app/[locale]/page.tsx with all sections
    - Configure for Server-Side Rendering
    - Add SEO metadata generation
    - _Requirements: 3.8, 10.2, 16.1_

  - [ ] 10.7 Write unit tests for homepage components
    - Test hero section renders with search bar
    - Test trending destinations fetch and display
    - Test featured packages with currency formatting
    - _Requirements: 3.1, 3.3, 3.4_

- [ ] 11. Checkpoint - Verify homepage functionality
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 12. Smart search implementation
  - [ ] 12.1 Create search bar component
    - Build SearchBar with input, auto-suggestions dropdown
    - Implement debounced search with 300ms delay
    - Display recent searches for returning users
    - Add keyboard navigation for suggestions
    - _Requirements: 4.1, 4.5, 4.6_

  - [ ] 12.2 Create search suggestions component
    - Build SearchSuggestions displaying destinations, packages, activities
    - Show thumbnails and subtitles for each suggestion
    - Implement click and keyboard selection handlers
    - _Requirements: 4.1_

  - [ ] 12.3 Implement natural language query parsing
    - Create NLP parsing logic to extract location, price range, duration
    - Display extracted filters as removable chips
    - Update search results based on extracted parameters
    - _Requirements: 4.2, 4.3, 4.4_

  - [ ] 12.4 Write property tests for search functionality
    - **Property 1: Natural Language Query Parsing**
    - **Property 2: Recent Search Persistence**
    - **Property 19: Search Query Tracking**
    - **Validates: Requirements 4.2, 4.3, 4.6, 13.4**

- [ ] 13. Destination listing page
  - [ ] 13.1 Create search filters component
    - Build SearchFilters with location, price range, duration, package type, rating filters
    - Implement filter state management
    - Add debounced API requests (500ms) on filter changes
    - Display active filters as removable chips
    - _Requirements: 5.1, 5.6_

  - [ ] 13.2 Create destination card component
    - Build DestinationCard with image, title, description, price, rating
    - Support multiple variants (default, featured, compact)
    - Implement currency-aware price display
    - Add hover effects and click handlers
    - _Requirements: 5.1, 14.3_

  - [ ] 13.3 Create destination grid with infinite scroll
    - Build DestinationGrid using TanStack Query's useInfiniteQuery
    - Implement infinite scroll with intersection observer
    - Display loading skeletons during fetch
    - Show total count of matching destinations
    - _Requirements: 5.3, 5.4, 5.5, 5.7_


  - [ ] 13.4 Create tours listing page with ISR
    - Create app/[locale]/tours/page.tsx
    - Integrate SearchFilters and DestinationGrid
    - Configure Incremental Static Regeneration (revalidate: 3600s)
    - Add SEO metadata
    - _Requirements: 10.3, 16.1_

  - [ ] 13.5 Write property tests for filtering and sorting
    - **Property 3: Destination Sorting Correctness**
    - **Property 4: Filter Result Count Accuracy**
    - **Validates: Requirements 5.2, 5.7**

- [ ] 14. Destination detail page
  - [ ] 14.1 Create image gallery component
    - Build ImageGallery with thumbnail navigation
    - Implement full-screen view capability
    - Add keyboard navigation (arrow keys)
    - Optimize images with Next.js Image component
    - _Requirements: 6.1, 10.4_

  - [ ] 14.2 Create itinerary section component
    - Build ItinerarySection with day-by-day breakdown
    - Display activities, meals, accommodation for each day
    - Implement expandable/collapsible days
    - _Requirements: 6.3_

  - [ ] 14.3 Create pricing section component
    - Build PricingSection displaying available packages
    - Show inclusions and exclusions
    - Display currency-aware pricing with dual display
    - Add package selection handlers
    - _Requirements: 6.4_

  - [ ] 14.4 Create reviews section component
    - Build ReviewsSection displaying customer reviews
    - Show ratings, dates, verified badges
    - Implement pagination or load more functionality
    - _Requirements: 6.5_

  - [ ] 14.5 Create sticky booking CTA
    - Build sticky button that remains visible during scroll
    - Show selected package and price
    - Trigger booking flow on click
    - _Requirements: 6.6, 6.7_


  - [ ] 14.6 Create destination detail page with SSR
    - Create app/[locale]/city-tour/tour-details/[slug]/page.tsx
    - Integrate all detail components
    - Configure Server-Side Rendering for SEO
    - Generate dynamic metadata with SEO tags
    - Implement structured data (JSON-LD) for destinations
    - Add hreflang tags for all language versions
    - _Requirements: 6.2, 10.2, 16.1, 16.2, 16.4, 22.10_

  - [ ] 14.7 Write property tests for SEO metadata
    - **Property 20: Unique Meta Tags Generation**
    - **Property 21: Structured Data Presence**
    - **Property 22: Canonical URL Presence**
    - **Property 35: Hreflang Tag Presence**
    - **Validates: Requirements 16.1, 16.2, 16.4, 22.10**

- [ ] 15. Checkpoint - Verify destination pages
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 16. Booking flow implementation
  - [ ] 16.1 Create booking wizard component
    - Build BookingWizard with multi-step state management
    - Implement step navigation (next, previous)
    - Persist data across steps in component state
    - _Requirements: 7.1, 7.5_

  - [ ] 16.2 Create progress indicator component
    - Build ProgressIndicator showing current step and completion
    - Highlight completed steps
    - Display step labels and descriptions
    - _Requirements: 7.2_

  - [ ] 16.3 Create package selection step
    - Build PackageSelection component
    - Display selected package details and pricing
    - Allow traveler count selection
    - Show price calculation based on count
    - _Requirements: 7.1, 7.6_

  - [ ] 16.4 Create traveler details step
    - Build TravelerDetails form with React Hook Form
    - Implement Zod validation schemas for all fields
    - Display inline validation errors
    - Support multiple travelers with dynamic form fields
    - _Requirements: 7.3, 7.4_


  - [ ] 16.5 Create payment summary step
    - Build PaymentSummary displaying booking details
    - Show package, travelers, dates, total price
    - Add terms and conditions checkbox
    - Implement booking submission
    - Display confirmation message with booking reference
    - _Requirements: 7.6, 7.7_

  - [ ] 16.6 Create booking page with CSR
    - Create app/[locale]/booking/[id]/page.tsx
    - Integrate BookingWizard component
    - Configure Client-Side Rendering
    - Add error handling for invalid package IDs
    - _Requirements: 10.3, 17.2_

  - [ ] 16.7 Write property tests for booking flow
    - **Property 5: Booking Form Validation**
    - **Property 6: Booking Data Persistence Across Steps**
    - **Validates: Requirements 7.3, 7.5**

- [ ] 17. Authentication system
  - [ ] 17.1 Create login form component
    - Build LoginForm with email and password fields
    - Implement React Hook Form with Zod validation
    - Display validation errors inline
    - Handle login submission and token storage
    - _Requirements: 8.1, 8.2_

  - [ ] 17.2 Create register form component
    - Build RegisterForm with email, password, name, phone fields
    - Implement password strength validation
    - Add confirm password field with matching validation
    - Handle registration submission
    - _Requirements: 8.1, 8.2_

  - [ ] 17.3 Create auth pages with CSR
    - Create app/[locale]/auth/login/page.tsx
    - Create app/[locale]/auth/register/page.tsx
    - Configure Client-Side Rendering
    - Add redirect to homepage after successful auth
    - _Requirements: 10.3_

  - [ ] 17.4 Implement protected route logic
    - Create useProtectedRoute hook
    - Check authentication state on mount
    - Redirect to login if unauthenticated
    - _Requirements: 8.4_


  - [ ] 17.5 Create user profile page
    - Create app/[locale]/profile/page.tsx with protected route
    - Display user information and booking history
    - Add profile update form
    - Implement logout functionality
    - _Requirements: 8.4, 8.5_

  - [ ] 17.6 Write property tests for authentication
    - **Property 7: Email and Password Validation**
    - **Property 8: Authentication Token Storage**
    - **Property 9: Protected Route Access Control**
    - **Property 10: Logout State Clearing**
    - **Validates: Requirements 8.2, 8.3, 8.4, 8.5**

- [ ] 18. Checkpoint - Verify booking and auth flows
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 19. AI travel assistant
  - [ ] 19.1 Create chat interface component
    - Build ChatInterface with message list and input
    - Display user and assistant messages with distinct styling
    - Implement message submission
    - Add loading indicator during response generation
    - _Requirements: 12.1_

  - [ ] 19.2 Create suggested queries component
    - Build SuggestedQueries displaying common questions
    - Implement click handlers to populate chat input
    - _Requirements: 12.2_

  - [ ] 19.3 Implement AI assistant logic
    - Create useAIChat hook with conversation state
    - Implement mock AI response generation
    - Reference actual destinations and packages in responses
    - Maintain conversation context across messages
    - _Requirements: 12.3, 12.4, 12.5_

  - [ ] 19.4 Create floating assistant widget
    - Build floating button to open/close chat
    - Position in bottom-right corner
    - Add animation for open/close transitions
    - Make accessible from all pages
    - _Requirements: 12.1_

  - [ ] 19.5 Write property tests for AI assistant
    - **Property 14: AI Assistant Data References**
    - **Property 15: AI Conversation Context Preservation**
    - **Validates: Requirements 12.4, 12.5**


- [ ] 20. Personalization engine
  - [ ] 20.1 Implement recently viewed tracking
    - Create useRecentlyViewed hook
    - Store destination views in local storage with timestamps
    - Implement view tracking on destination detail page mount
    - _Requirements: 13.1_

  - [ ] 20.2 Create recently viewed section
    - Build RecentlyViewed component for homepage
    - Fetch and display recently viewed destinations
    - Show in reverse chronological order
    - _Requirements: 13.2_

  - [ ] 20.3 Implement recommendation engine
    - Create useRecommendations hook
    - Implement similarity algorithm based on category, location, price range
    - Generate recommendations from viewing history
    - _Requirements: 13.3_

  - [ ] 20.4 Create recommendations section
    - Build Recommendations component for homepage
    - Display recommended destinations based on user history
    - Show "Because you viewed..." context
    - _Requirements: 13.3_

  - [ ] 20.5 Write property tests for personalization
    - **Property 16: Destination View Tracking**
    - **Property 17: Recently Viewed Display**
    - **Property 18: Recommendation Similarity**
    - **Validates: Requirements 13.1, 13.2, 13.3**

- [ ] 21. Additional route pages
  - [ ] 21.1 Create visa detail pages
    - Create app/[locale]/visa/[category]/[slug]/page.tsx
    - Configure SSR for SEO
    - Add visa-specific content sections
    - _Requirements: 21.1, 21.4_

  - [ ] 21.2 Create holidays package page
    - Create app/[locale]/holidays-package/page.tsx
    - Configure ISR (revalidate: 3600s)
    - Display seasonal packages
    - _Requirements: 21.1_

  - [ ] 21.3 Create car rentals page
    - Create app/[locale]/rent-cars/page.tsx
    - Configure ISR (revalidate: 3600s)
    - Display car rental options
    - _Requirements: 21.1_


  - [ ] 21.4 Create category activities pages
    - Create app/[locale]/[category]/activities/page.tsx
    - Configure ISR (revalidate: 3600s)
    - Display activities by category
    - _Requirements: 21.1_

- [ ] 22. Error handling and loading states
  - [ ] 22.1 Create error boundary component
    - Build ErrorBoundary class component
    - Implement error catching and logging
    - Display user-friendly error fallback UI
    - Add refresh page button
    - _Requirements: 17.2, 17.5_

  - [ ] 22.2 Create loading skeleton components
    - Build Skeleton base component with variants
    - Create DestinationCardSkeleton
    - Create PageSkeleton for full page loading
    - _Requirements: 5.4, 17.1_

  - [ ] 22.3 Create custom error pages
    - Create app/[locale]/not-found.tsx (404 page)
    - Create app/[locale]/error.tsx (500 page)
    - Add navigation options and helpful messaging
    - _Requirements: 17.3, 17.4_

  - [ ] 22.4 Implement API error handling
    - Create ErrorHandler utility class
    - Map HTTP status codes to user-friendly messages
    - Implement retry functionality for failed requests
    - Add error logging for debugging
    - _Requirements: 17.2, 17.5_

  - [ ] 22.5 Write property tests for error handling
    - **Property 13: Error Response Simulation**
    - **Property 23: API Error Handling with Retry**
    - **Validates: Requirements 9.6, 17.2**

- [ ] 23. Checkpoint - Verify error handling and additional pages
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 24. SEO optimization
  - [ ] 24.1 Implement metadata generation
    - Create generateMetadata functions for all pages
    - Generate unique titles and descriptions per destination
    - Add Open Graph tags for social sharing
    - _Requirements: 16.1_

  - [ ] 24.2 Implement structured data
    - Create JSON-LD generators for destinations, packages, reviews
    - Add schema.org markup to all relevant pages
    - Validate structured data with Google's Rich Results Test
    - _Requirements: 16.2_

  - [ ] 24.3 Generate sitemap
    - Create app/sitemap.ts for dynamic sitemap generation
    - Include all public pages with priorities and change frequencies
    - _Requirements: 16.3_

  - [ ] 24.4 Implement semantic HTML
    - Use header, nav, main, article, footer elements appropriately
    - Ensure proper heading hierarchy (h1, h2, h3)
    - Add ARIA landmarks where needed
    - _Requirements: 16.5, 20.2_

  - [ ] 24.5 Write property tests for SEO
    - **Property 20: Unique Meta Tags Generation**
    - **Property 21: Structured Data Presence**
    - **Property 22: Canonical URL Presence**
    - **Validates: Requirements 16.1, 16.2, 16.4**

- [ ] 25. Performance optimization
  - [ ] 25.1 Optimize images
    - Use Next.js Image component for all images
    - Configure image optimization in next.config.js
    - Implement lazy loading for below-fold images
    - Add blur placeholders for better perceived performance
    - _Requirements: 10.4_

  - [ ] 25.2 Implement code splitting
    - Use dynamic imports for heavy components
    - Lazy load AI assistant widget
    - Split routes for optimal bundle sizes
    - _Requirements: 10.5_


  - [ ] 25.3 Configure TanStack Query caching
    - Set appropriate staleTime for different query types
    - Configure gcTime for cache retention
    - Implement prefetching for predictable navigation
    - _Requirements: 5.5, 10.6_

  - [ ] 25.4 Optimize fonts and critical resources
    - Preload critical fonts
    - Use font-display: swap for web fonts
    - Minimize render-blocking resources
    - _Requirements: 10.7_

- [ ] 26. Accessibility compliance
  - [ ] 26.1 Implement keyboard navigation
    - Ensure all interactive elements are keyboard accessible
    - Add visible focus indicators
    - Implement skip-to-content link
    - Test tab order throughout application
    - _Requirements: 20.1, 20.4_

  - [ ] 26.2 Add ARIA labels and roles
    - Add aria-label to icon buttons
    - Implement aria-live regions for dynamic content
    - Add role attributes where semantic HTML is insufficient
    - _Requirements: 20.2_

  - [ ] 26.3 Ensure color contrast
    - Verify all text meets WCAG AA contrast ratios (4.5:1)
    - Test with color contrast analyzer tools
    - Adjust colors if needed
    - _Requirements: 20.3_

  - [ ] 26.4 Add form accessibility
    - Associate all inputs with labels
    - Add aria-describedby for error messages
    - Implement proper fieldset and legend for grouped inputs
    - _Requirements: 20.5_

  - [ ] 26.5 Implement screen reader announcements
    - Add aria-live regions for search results updates
    - Announce booking step changes
    - Announce error messages
    - _Requirements: 20.6_


- [ ] 27. Analytics and tracking
  - [ ] 27.1 Create tracking service abstraction
    - Create TrackingService interface
    - Implement mock tracking methods (pageView, event, identify)
    - Add data attributes to conversion elements
    - _Requirements: 18.2, 18.4_

  - [ ] 27.2 Implement event tracking
    - Track search events with query parameters
    - Track destination view events with destination ID
    - Track booking start and completion events
    - Track authentication events
    - _Requirements: 18.1_

  - [ ] 27.3 Implement page view tracking
    - Create usePageTracking hook
    - Track route changes in App Router
    - Send page view events with route path
    - _Requirements: 18.3_

  - [ ] 27.4 Write property tests for analytics
    - **Property 24: Analytics Event Tracking**
    - **Property 25: Page View Tracking on Route Change**
    - **Validates: Requirements 18.1, 18.3**

- [ ] 28. Mobile responsiveness
  - [ ] 28.1 Implement mobile-first layouts
    - Review all components for mobile-first design
    - Ensure proper breakpoint usage (sm, md, lg, xl, 2xl)
    - Test touch targets are minimum 44x44 pixels
    - _Requirements: 15.1, 15.2, 15.3_

  - [ ] 28.2 Optimize mobile navigation
    - Implement hamburger menu for mobile
    - Add bottom navigation for key actions (optional)
    - Ensure smooth transitions and animations
    - _Requirements: 15.4_

  - [ ] 28.3 Test on mobile devices
    - Test on iOS Safari and Android Chrome
    - Verify touch interactions work correctly
    - Check viewport scaling and zoom behavior
    - _Requirements: 15.5_


- [ ] 29. RTL support for Arabic
  - [ ] 29.1 Implement RTL layout switching
    - Add dir attribute to html element based on locale
    - Configure Tailwind for RTL support
    - Test all components in RTL mode
    - _Requirements: 22.6_

  - [ ] 29.2 Mirror UI elements for RTL
    - Ensure icons and arrows flip appropriately
    - Verify text alignment switches correctly
    - Test navigation and menus in RTL
    - _Requirements: 22.6_

  - [ ] 29.3 Write property tests for RTL
    - **Property 32: RTL Layout for Arabic**
    - **Property 34: URL Structure Consistency Across Locales**
    - **Validates: Requirements 22.6, 22.9**

- [ ] 30. Checkpoint - Verify SEO, performance, and accessibility
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 31. Testing implementation
  - [ ] 31.1 Set up testing infrastructure
    - Configure Vitest for unit and component tests
    - Configure fast-check for property-based tests
    - Set up test utilities and helpers
    - _Requirements: Testing Strategy_

  - [ ] 31.2 Write unit tests for components
    - Test all UI components render correctly
    - Test component props and variants
    - Test user interactions and event handlers
    - Aim for 80%+ code coverage on components
    - _Requirements: Testing Strategy_

  - [ ] 31.3 Write unit tests for services
    - Test API service methods with mock data
    - Test currency conversion logic
    - Test i18n formatting functions
    - Test validation schemas
    - _Requirements: Testing Strategy_


  - [ ] 31.4 Write property-based tests for all 44 properties
    - Implement property tests for search and filtering (Properties 1-4)
    - Implement property tests for booking flow (Properties 5-6)
    - Implement property tests for authentication (Properties 7-10)
    - Implement property tests for API layer (Properties 11-13)
    - Implement property tests for AI assistant (Properties 14-15)
    - Implement property tests for personalization (Properties 16-19)
    - Implement property tests for SEO (Properties 20-22)
    - Implement property tests for error handling (Property 23)
    - Implement property tests for analytics (Properties 24-25)
    - Implement property tests for URL preservation (Properties 26-29)
    - Implement property tests for i18n (Properties 30-35)
    - Implement property tests for currency (Properties 36-40)
    - Implement property tests for i18n infrastructure (Properties 41-44)
    - Configure minimum 100 iterations per property test
    - Tag each test with property number and requirement references
    - _Requirements: Testing Strategy, All Correctness Properties_

- [ ] 32. Final integration and polish
  - [ ] 32.1 Review and refine UI/UX
    - Conduct visual review of all pages
    - Ensure consistent spacing and typography
    - Verify color palette usage
    - Polish animations and transitions
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ] 32.2 Optimize bundle size
    - Analyze bundle with Next.js analyzer
    - Remove unused dependencies
    - Optimize imports (tree-shaking)
    - _Requirements: 10.5_

  - [ ] 32.3 Run Lighthouse audits
    - Run Lighthouse on key pages (homepage, tours, detail, booking)
    - Verify performance score 90+
    - Verify SEO score 90+
    - Address any issues found
    - _Requirements: 10.1, 16.6_

  - [ ] 32.4 Cross-browser testing
    - Test on Chrome, Firefox, Safari, Edge
    - Verify all features work consistently
    - Fix any browser-specific issues
    - _Requirements: 15.5_


  - [ ] 32.5 Documentation
    - Document environment variables and configuration
    - Document API contracts for backend team
    - Document component usage and props
    - Create README with setup instructions
    - _Requirements: 11.3_

- [ ] 33. Final checkpoint - Complete system verification
  - Run all tests (unit, property-based)
  - Verify all 44 correctness properties pass
  - Ensure Lighthouse scores meet targets
  - Confirm all requirements are implemented
  - Ask the user if questions arise before deployment

## Notes

- Tasks marked with `*` are optional testing tasks and can be skipped for faster MVP delivery
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation throughout implementation
- Property-based tests validate universal correctness properties across randomized inputs
- Unit tests validate specific examples and edge cases
- All code should be production-ready with proper error handling and accessibility
- The mock API layer is designed for seamless migration to Go + Chi backend

## Implementation Approach

This plan follows an incremental approach where each task builds on previous work:

1. Foundation (Tasks 1-7): Core infrastructure, types, design system, i18n, currency, mock API
2. Layout & Navigation (Tasks 8-9): Header, footer, routing, URL preservation
3. Homepage (Tasks 10-11): Conversion-optimized homepage with all sections
4. Search & Listing (Tasks 12-13): Smart search and destination listing
5. Detail Pages (Tasks 14-15): Destination detail with booking CTA
6. Booking & Auth (Tasks 16-18): Complete booking flow and authentication
7. Advanced Features (Tasks 19-21): AI assistant, personalization, additional pages
8. Quality & Polish (Tasks 22-30): Error handling, SEO, performance, accessibility, mobile, RTL
9. Testing (Task 31): Comprehensive unit and property-based tests
10. Final Integration (Tasks 32-33): Polish, optimization, documentation, verification

Each checkpoint allows for validation and user feedback before proceeding to the next phase.
