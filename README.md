# MedAccess Platform - Complete Project Specification

## Project Overview
MedAccess is a comprehensive web-based healthcare platform that solves real-time medicine availability, improves health compliance, and digitizes medical shop inventory. The platform connects customers with nearby pharmacies, enables medicine ordering, prescription management, and provides pharmacy owners with inventory management tools.

## Core Problem Statement
- **Real-time Medicine Availability:** Users struggle to find specific medicines in nearby pharmacies
- **Health Compliance:** Patients forget dosage timings and medication schedules
- **Digitized Inventory:** Medical shops lack digital inventory management systems
- **Customer Experience:** No centralized platform to manage prescriptions and medicine records

## Platform Goals
1. Enable users to search medicines and find pharmacies within 5 KM radius instantly
2. Provide pharmacy owners with complete inventory and order management dashboards
3. Allow customers to upload and store digital prescriptions and medicine records
4. Send smart reminders for medication timing and refills
5. Suggest medicine substitutes when primary medicine is unavailable
6. Alert users about medicine expiry and refill requirements
7. Provide SOS (emergency) mode for urgent medicine needs
8. Enable ratings and reviews for pharmacy transparency
9. Offer admin dashboard for platform governance and dispute resolution
10. Track health trends and provide analytics

---

## User Roles & Capabilities

### 1. CUSTOMERS
**Authentication:** Email/Password with secure session management

**Capabilities:**
- Search medicines by name, composition, or manufacturer
- View nearby pharmacies within 5 KM radius on interactive map
- Check real-time medicine availability and pricing
- Add medicines to shopping cart
- Upload prescriptions (digital storage)
- Create and manage medicine records (dosage, frequency, timing)
- Place medicine orders with delivery
- Track order status (pending → confirmed → delivered)
- Receive medication reminders based on dosage schedule
- View expiry alerts for stored medicines
- Get refill notifications based on prescription duration
- Access medicine substitutes when primary unavailable
- Rate and review pharmacies
- SOS mode for emergency medicine needs
- View order history and past prescriptions

**Key Pages:**
- `/` - Landing page
- `/register` - Customer registration
- `/login` - Login
- `/search` - Medicine search with map and results
- `/dashboard` - Customer dashboard (orders, reminders, prescriptions)
- `/cart` - Shopping cart
- `/orders` - Order tracking
- `/prescriptions` - Digital prescription storage
- `/medicine-records` - Active medication tracking with reminders
- `/alerts` - Expiry and refill notifications
- `/pharmacy/[id]/reviews` - Pharmacy ratings and reviews

---

### 2. PHARMACY OWNERS
**Authentication:** Email/Password with business verification

**Capabilities:**
- Register pharmacy with location (latitude/longitude) and details
- Add and update medicine inventory with:
  - Medicine name, composition, manufacturer
  - Batch numbers and expiry dates
  - Stock quantity and pricing
  - Stock status (OK, Low, Out)
- View incoming customer orders in real-time
- Update order status (pending → confirmed → processing → ready → out_for_delivery → delivered)
- Track inventory with low stock alerts
- Receive expiry alerts for medicines expiring soon
- Configure delivery service settings:
  - Enable/disable delivery
  - Set delivery radius
  - Set operating hours (or 24-hour mode)
- Edit pharmacy profile (name, phone, email, address)
- View sales analytics and trends
- Manage prescription fulfillment
- Receive new order notifications
- Monitor ratings and customer feedback

**Key Pages:**
- `/pharmacy/dashboard` - Main pharmacy dashboard with stats and recent orders
- `/pharmacy/inventory` - Manage medicine stock (add, edit, delete)
- `/pharmacy/orders` - View and manage customer orders
- `/pharmacy/settings` - Profile and delivery service configuration

---

### 3. ADMINS
**Authentication:** Email/Password with admin privileges

**Capabilities:**
- Approve/reject new pharmacy registrations
- Manage pharmacy verification and licensing
- Monitor all platform users (customers and pharmacy owners)
- Activate/deactivate user accounts
- Track and manage customer disputes
- Update dispute status (open → in_review → resolved/rejected)
- View platform analytics:
  - Popular medicines
  - Total orders and revenue
  - User and pharmacy growth trends
  - System health metrics
- Manage system-wide settings
- View user feedback and reviews

**Key Pages:**
- `/admin/dashboard` - Platform overview with metrics
- `/admin/pharmacies` - Manage pharmacy registrations and verification
- `/admin/users` - Manage users by role
- `/admin/disputes` - Handle customer complaints
- `/admin/analytics` - View trends and analytics

---

## Database Schema

### 1. users
\`\`\`
- id (PK)
- email (UNIQUE)
- password_hash (bcrypt)
- user_type (enum: customer, pharmacy, admin)
- phone
- full_name
- address
- city
- latitude / longitude
- is_active (boolean)
- created_at
- updated_at
\`\`\`

### 2. pharmacies
\`\`\`
- id (PK)
- owner_id (FK → users)
- name
- phone
- email
- address
- city
- latitude / longitude
- license_number
- is_verified (boolean)
- delivery_enabled (boolean)
- delivery_radius_km
- operating_hours_start / end (or 24hr_mode)
- average_rating
- created_at
- updated_at
\`\`\`

### 3. medicines
\`\`\`
- id (PK)
- name
- composition
- manufacturer
- form (tablet, syrup, injection)
- strength
- description
- created_at
\`\`\`

### 4. pharmacy_inventory
\`\`\`
- id (PK)
- pharmacy_id (FK → pharmacies)
- medicine_id (FK → medicines)
- batch_number
- quantity
- price
- expiry_date
- stock_status (OK, Low, Out)
- created_at
- updated_at
\`\`\`

### 5. orders
\`\`\`
- id (PK)
- customer_id (FK → users)
- pharmacy_id (FK → pharmacies)
- total_amount
- delivery_address
- special_instructions
- prescription_required (boolean)
- order_status (pending, confirmed, processing, ready, out_for_delivery, delivered, cancelled)
- created_at
- updated_at
\`\`\`

### 6. order_items
\`\`\`
- id (PK)
- order_id (FK → orders)
- medicine_id (FK → medicines)
- quantity
- price_per_unit
\`\`\`

### 7. prescriptions
\`\`\`
- id (PK)
- customer_id (FK → users)
- doctor_name
- prescription_date
- notes
- file_url
- created_at
\`\`\`

### 8. medicine_records
\`\`\`
- id (PK)
- customer_id (FK → users)
- medicine_id (FK → medicines)
- dosage
- frequency (once_daily, twice_daily, thrice_daily, as_needed)
- start_date
- end_date
- reminder_time_1 / 2 / 3
- notes
- created_at
- updated_at
\`\`\`

### 9. pharmacy_ratings
\`\`\`
- id (PK)
- pharmacy_id (FK → pharmacies)
- customer_id (FK → users)
- rating (1-5 stars)
- review_text
- created_at
\`\`\`

### 10. medicine_substitutes
\`\`\`
- id (PK)
- original_medicine_id (FK → medicines)
- substitute_medicine_id (FK → medicines)
- effectiveness_rating
\`\`\`

### 11. alerts
\`\`\`
- id (PK)
- customer_id (FK → users)
- alert_type (expiry, refill, low_stock, sos)
- related_id (medicine_id or order_id)
- message
- severity (low, medium, high)
- is_acknowledged
- created_at
\`\`\`

### 12. disputes
\`\`\`
- id (PK)
- customer_id (FK → users)
- pharmacy_id (FK → pharmacies)
- order_id (FK → orders, nullable)
- issue_type (wrong_item, not_delivered, damaged, pricing)
- description
- status (open, in_review, resolved, rejected)
- resolution_notes
- created_at
- updated_at
\`\`\`

### 13. sos_alerts
\`\`\`
- id (PK)
- customer_id (FK → users)
- medicine_id (FK → medicines)
- latitude / longitude
- is_fulfilled
- created_at
\`\`\`

---

## API Endpoints

### Authentication Routes
- `POST /api/auth/register` - Register new user (customer/pharmacy)
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/me` - Get current user info

### Medicine & Pharmacy Routes
- `GET /api/medicines/search` - Search medicines with filters
- `GET /api/pharmacies/nearby` - Find pharmacies within 5 KM radius
- `GET /api/pharmacy/[id]/details` - Get pharmacy details
- `GET /api/pharmacy/[id]/inventory` - Get pharmacy's available medicines
- `GET /api/medicine-substitutes` - Get alternative medicines

### Pharmacy Dashboard Routes
- `GET /api/pharmacy/profile` - Get pharmacy profile
- `PUT /api/pharmacy/profile` - Update pharmacy settings
- `POST /api/pharmacy/inventory` - Add/update medicine stock
- `DELETE /api/pharmacy/inventory/[id]` - Remove medicine from stock
- `GET /api/pharmacy/orders` - Fetch pharmacy's orders
- `PUT /api/pharmacy/orders/[id]` - Update order status
- `GET /api/pharmacy/analytics` - Get pharmacy sales trends

### Customer Order Routes
- `POST /api/orders/create` - Create new order
- `GET /api/orders` - Fetch user's orders
- `PUT /api/orders/[id]` - Cancel or modify order
- `POST /api/orders/[id]/track` - Track order status

### Prescription & Medicine Records
- `POST /api/prescriptions` - Upload prescription
- `GET /api/prescriptions` - Fetch user's prescriptions
- `DELETE /api/prescriptions/[id]` - Delete prescription
- `POST /api/medicine-records` - Create medicine record
- `GET /api/medicine-records` - Fetch user's medicine records
- `PUT /api/medicine-records/[id]` - Update medicine record

### Alerts & Reminders
- `GET /api/alerts` - Fetch all user alerts
- `GET /api/alerts/expiry` - Fetch expiry alerts
- `GET /api/alerts/refill` - Fetch refill alerts
- `PUT /api/alerts/[id]` - Acknowledge alert
- `DELETE /api/alerts/[id]` - Dismiss alert

### Ratings & Reviews
- `POST /api/ratings` - Submit pharmacy rating
- `GET /api/ratings/pharmacy/[id]` - Fetch pharmacy reviews

### SOS & Emergency
- `POST /api/sos` - Trigger emergency medicine alert
- `GET /api/sos/nearby` - Find nearby pharmacies with emergency medicines

### Admin Routes
- `GET /api/admin/pharmacies` - List all pharmacies with status
- `PUT /api/admin/pharmacies/[id]` - Approve/reject pharmacy
- `GET /api/admin/users` - List all users
- `PUT /api/admin/users/[id]` - Activate/deactivate user
- `GET /api/admin/disputes` - Fetch all disputes
- `PUT /api/admin/disputes/[id]` - Update dispute status
- `GET /api/admin/analytics` - Platform analytics

---

## Key Features

### 1. Real-Time Medicine Search
- Search by medicine name, composition, manufacturer
- Filter by price range, rating, delivery availability
- Location-based results within 5 KM radius
- Display stock status (Available, Low, Out of Stock)
- Show pharmacy distance and delivery time estimate

### 2. Interactive Pharmacy Map Display
- Google Maps styled UI showing nearby pharmacies
- Pharmacy markers with medicine availability
- Click to view pharmacy details and in-stock medicines
- Distance calculation using geolocation
- Pharmacy list sidebar with sorting options

### 3. Shopping & Checkout
- Add medicines to cart
- Specify quantity
- Upload prescription if required
- Checkout with delivery address
- Special instructions for pharmacy

### 4. Order Management
- Real-time order status tracking
- Order history with timeline
- Pharmacy contact information
- Delivery address and timing
- Order cancellation option

### 5. Digital Prescriptions & Records
- Upload and store prescriptions
- Create active medicine records
- Track dosage and frequency
- Set reminder times
- View prescription history

### 6. Smart Reminders & Alerts
- Medication timing reminders based on dosage schedule
- Expiry alerts for stored medicines
- Refill notifications based on prescription end date
- Low stock alerts for frequently used medicines
- Critical alerts for medicines expiring soon

### 7. Medicine Substitutes
- Suggest alternative medicines when unavailable
- Display effectiveness ratings
- Compare pricing of substitutes
- One-click reorder with substitute

### 8. SOS (Emergency) Mode
- One-click emergency alert
- Auto-locates user
- Finds nearby pharmacies with urgent medicines
- Notifies nearby pharmacies
- Tracks emergency request

### 9. Pharmacy Ratings & Reviews
- 5-star rating system
- Customer review text
- Average pharmacy rating
- Review visibility and authenticity

### 10. Pharmacy Dashboard
- Real-time order notifications
- Inventory management with batch tracking
- Stock alerts and expiry warnings
- Operating hours and delivery configuration
- Sales analytics and trends

### 11. Admin Governance
- Pharmacy verification system
- User account management
- Dispute resolution workflow
- Platform analytics and insights
- System health monitoring

---

## Technology Stack

### Frontend
- **Framework:** Next.js 16 with App Router
- **Language:** TypeScript
- **UI Library:** shadcn/ui components
- **Styling:** Tailwind CSS v4
- **State Management:** SWR for data fetching and caching
- **Map Integration:** Google Maps API (or similar)

### Backend
- **Runtime:** Node.js with Next.js API Routes
- **Authentication:** Bcrypt for password hashing, HTTP-only cookies for sessions
- **Database:** MySQL (local)
- **ORM:** Direct SQL queries with mysql2/promise

### Database
- **Engine:** MySQL
- **Tables:** 13+ interconnected tables
- **Indexing:** Optimized for geolocation and search queries
- **Relationships:** Foreign keys with proper constraints

### Security
- Password hashing with bcrypt
- Secure session management with HTTP-only cookies
- Input validation and sanitization
- SQL injection prevention with parameterized queries
- CORS protection
- Role-based access control (RBAC)

### Deployment Ready
- Environment variables for configuration
- Scalable architecture with API routes
- Prepared for cloud deployment (Vercel, AWS, etc.)

---

## Design System

### Color Palette
- **Primary:** Deep Teal (#0D7377) - Trust, healthcare
- **Accent:** Warm Sage (#C9E4CA) - Growth, health
- **Secondary:** Soft White (#F7F9F8) - Clean, approachable
- **Neutral:** Charcoal (#2C3E50) - Text, depth
- **Error/Alert:** Coral Red (#FF6B6B) - Urgency, warnings

### Typography
- **Headings:** Sans-serif (Geist or system font)
- **Body:** Clean sans-serif for readability
- **Sizes:** Responsive scaling across devices

### Layout Approach
- Mobile-first responsive design
- Flexbox for most layouts
- CSS Grid for complex dashboard layouts
- Consistent spacing and padding system

---

## Implementation Status

### Completed Phases
- ✅ Database schema and initialization scripts
- ✅ Authentication system with login/register
- ✅ Medicine search with filtering
- ✅ Pharmacy geolocation (5 KM radius)
- ✅ Interactive map display UI
- ✅ Pharmacy dashboard with inventory management
- ✅ Order creation and tracking
- ✅ Prescription management and storage
- ✅ Medicine records with dosage tracking
- ✅ Admin panel with pharmacy/user management
- ✅ Dispute resolution system
- ✅ SOS emergency mode
- ✅ Pharmacy ratings and reviews
- ✅ Medicine substitutes
- ✅ Expiry and refill alerts

### Remaining Tasks (Optional)
- Real Google Maps API integration
- SMS/Email notification service
- Payment gateway integration (Stripe, PhonePe)
- Mobile app version (React Native)
- Advanced analytics dashboard
- Machine learning for medicine recommendations
- Doctor network and consultation
- Inventory forecasting and demand prediction
- Multi-language support
- Push notifications for reminders

---

## Success Metrics

1. **User Engagement:** Daily active users, search frequency
2. **Medicine Availability:** % of medicines found on first search
3. **Order Fulfillment:** Order completion rate, average fulfillment time
4. **Pharmacy Performance:** Average rating, order volume, inventory accuracy
5. **Health Compliance:** Medication reminder acknowledgment rate
6. **Platform Health:** System uptime, dispute resolution time

---

## Contact & Support
For feature requests, bug reports, or integration questions, contact the development team.

**Version:** 1.0
**Last Updated:** December 6, 2025
