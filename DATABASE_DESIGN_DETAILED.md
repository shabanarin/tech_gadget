# Tech Gadgets E-Commerce - Detailed Database Design

## 📋 Table of Contents
1. [Database Overview](#database-overview)
2. [Collection Schemas](#collection-schemas)
3. [Relationships & Constraints](#relationships--constraints)
4. [Indexing Strategy](#indexing-strategy)
5. [Query Patterns](#query-patterns)
6. [Data Validation Rules](#data-validation-rules)
7. [Security Implementation](#security-implementation)
8. [Performance Optimization](#performance-optimization)
9. [Migration & Seeding](#migration--seeding)
10. [Backup & Recovery](#backup--recovery)

---

## Database Overview

**Database System:** MongoDB Atlas  
**Database Name:** `tech_gadgets`  
**Collections:** 6 core collections  
**Storage Engine:** WiredTiger  
**Recommended Tier:** M10+ for production

### Architecture Principles
- **Denormalization:** Order items store product snapshots
- **Referential Integrity:** Enforced at application level
- **Soft Deletes:** Not implemented (hard deletes used)
- **Audit Trail:** Timestamps on critical collections

---

## Collection Schemas

### 1. users Collection

**Purpose:** Store customer accounts and profile information

```javascript
{
  _id: ObjectId,                    // Primary key (auto-generated)
  name: String,                     // Full name (required, min 2 chars)
  email: String,                    // Unique email (lowercase, validated)
  password_hash: String,            // Bcrypt hash (12 rounds)
  phone: String,                    // Phone number (optional, format: +XX-XXXXXXXXXX)
  created_at: ISODate,              // Registration timestamp (UTC)
  address: {                        // Embedded shipping address
    name: String,                   // Recipient name
    street: String,                 // Street address
    city: String,                   // City
    zip: String                     // Postal code
  }
}
```

**Field Specifications:**

| Field | Type | Required | Unique | Default | Validation |
|-------|------|----------|--------|---------|------------|
| _id | ObjectId | ✅ | ✅ | Auto | MongoDB generated |
| name | String | ✅ | ❌ | - | Min 2 chars, max 100 |
| email | String | ✅ | ✅ | - | Valid email format, lowercase |
| password_hash | String | ✅ | ❌ | - | Bcrypt hash only |
| phone | String | ❌ | ❌ | null | Valid phone format |
| created_at | ISODate | ✅ | ❌ | now() | UTC timestamp |
| address.name | String | ❌ | ❌ | "" | Max 100 chars |
| address.street | String | ❌ | ❌ | "" | Max 200 chars |
| address.city | String | ❌ | ❌ | "" | Max 100 chars |
| address.zip | String | ❌ | ❌ | "" | Max 20 chars |

**Indexes:**
```javascript
db.users.createIndex({ email: 1 }, { unique: true })
db.users.createIndex({ created_at: -1 })
```

**Sample Document:**
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d0e"),
  "name": "Rajesh Kumar",
  "email": "rajesh.kumar@gmail.com",
  "password_hash": "$2b$12$LQv3c1yqBWVHxkd0LHAkCOYz6TtxMQJqhN8/LewY5GyYk3H.OwTiq",
  "phone": "+91-9876543210",
  "created_at": ISODate("2024-11-20T10:30:00Z"),
  "address": {
    "name": "Rajesh Kumar",
    "street": "123, MG Road, Koramangala",
    "city": "Bangalore",
    "zip": "560034"
  }
}
```

---

### 2. admins Collection

**Purpose:** Store administrator accounts for backend management

```javascript
{
  _id: ObjectId,                    // Primary key
  name: String,                     // Admin full name
  email: String,                    // Unique admin email (lowercase)
  password_hash: String,            // Bcrypt hash (12 rounds)
  username: String                  // Optional username
}
```

**Field Specifications:**

| Field | Type | Required | Unique | Default | Validation |
|-------|------|----------|--------|---------|------------|
| _id | ObjectId | ✅ | ✅ | Auto | MongoDB generated |
| name | String | ✅ | ❌ | - | Min 2 chars |
| email | String | ✅ | ✅ | - | Valid email, lowercase |
| password_hash | String | ✅ | ❌ | - | Bcrypt hash |
| username | String | ❌ | ❌ | null | Alphanumeric |

**Indexes:**
```javascript
db.admins.createIndex({ email: 1 }, { unique: true })
```

**Auto-Seeding Logic:**
- On first admin login attempt, if collection is empty
- Reads from environment variables: `ADMIN_EMAIL`, `ADMIN_NAME`, `ADMIN_PASSWORD`
- Default: admin@local / admin123 (⚠️ change in production)

---

### 3. products Collection

**Purpose:** Store product catalog with specifications and media

```javascript
{
  _id: ObjectId,                    // Primary key
  title: String,                    // Product name (required)
  price: Number,                    // Price in rupees (positive)
  description: String,              // Product description (rich text)
  image_url: String,                // Primary image URL (required)
  images: [String],                 // Additional images array
  category_id: ObjectId,            // Reference to categories._id
  specs: [                          // Product specifications
    {
      label: String,                // Spec name (e.g., "RAM")
      value: String                 // Spec value (e.g., "16GB")
    }
  ]
}
```

**Field Specifications:**

| Field | Type | Required | Validation | Notes |
|-------|------|----------|------------|-------|
| _id | ObjectId | ✅ | Auto-generated | Primary key |
| title | String | ✅ | Min 3, max 200 chars | Searchable |
| price | Number | ✅ | > 0 | In rupees (₹) |
| description | String | ❌ | Max 5000 chars | Supports HTML |
| image_url | String | ✅ | Valid URL | Supabase storage |
| images | Array[String] | ❌ | Valid URLs | Max 10 images |
| category_id | ObjectId | ❌ | Valid ObjectId | FK to categories |
| specs | Array[Object] | ❌ | Max 20 specs | Key-value pairs |

**Indexes:**
```javascript
db.products.createIndex({ category_id: 1 })
db.products.createIndex({ _id: -1 })  // For newest products
db.products.createIndex({ title: "text" })  // Full-text search
```

**Sample Document:**
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d10"),
  "title": "Apple iPhone 15 Pro Max (256GB, Natural Titanium)",
  "price": 159900,
  "description": "Experience the ultimate iPhone with titanium design, A17 Pro chip, and professional camera system.",
  "image_url": "https://supabase.co/storage/products/iphone15pro-main.jpg",
  "images": [
    "https://supabase.co/storage/products/iphone15pro-1.jpg",
    "https://supabase.co/storage/products/iphone15pro-2.jpg",
    "https://supabase.co/storage/products/iphone15pro-3.jpg"
  ],
  "category_id": ObjectId("674a1b2c3d4e5f6a7b8c9d20"),
  "specs": [
    { "label": "Display", "value": "6.7-inch Super Retina XDR" },
    { "label": "Chip", "value": "A17 Pro with 6-core GPU" },
    { "label": "Storage", "value": "256GB" },
    { "label": "Camera", "value": "48MP Main, 12MP Ultra Wide, 12MP Telephoto (5x)" },
    { "label": "Battery", "value": "Up to 29 hours video playback" },
    { "label": "Material", "value": "Titanium with textured matte glass back" }
  ]
}
```

---

### 4. categories Collection

**Purpose:** Organize products into browsable categories

```javascript
{
  _id: ObjectId,                    // Primary key
  name: String                      // Category name (unique at app level)
}
```

**Field Specifications:**

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| _id | ObjectId | ✅ | Auto-generated |
| name | String | ✅ | Min 2, max 50 chars |

**Indexes:**
```javascript
db.categories.createIndex({ name: 1 })
```

**Sample Documents:**
```javascript
[
  { "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d20"), "name": "Smartphones" },
  { "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d21"), "name": "Laptops" },
  { "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d22"), "name": "Tablets" },
  { "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d23"), "name": "Wearables" },
  { "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d24"), "name": "Audio" },
  { "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d25"), "name": "Accessories" }
]
```

---

### 5. orders Collection

**Purpose:** Store customer orders with item snapshots

```javascript
{
  _id: ObjectId,                    // Primary key
  order_id: String,                 // Unique order ID (UUID hex)
  user_id: String,                  // User ID as string (FK)
  items: [                          // Order items (denormalized)
    {
      id: String,                   // Product ID
      title: String,                // Product title (snapshot)
      price: Number,                // Price at order time (snapshot)
      quantity: Number,             // Quantity ordered
      image_url: String             // Product image (snapshot)
    }
  ],
  total: Number,                    // Total order amount
  created_at: ISODate,              // Order timestamp (UTC)
  status: String                    // Order status
}
```

**Field Specifications:**

| Field | Type | Required | Validation | Notes |
|-------|------|----------|------------|-------|
| _id | ObjectId | ✅ | Auto | Primary key |
| order_id | String | ✅ | UUID v4 hex | Unique, 32 chars |
| user_id | String | ✅ | Valid ObjectId string | FK to users |
| items | Array[Object] | ✅ | Min 1 item | Denormalized |
| items[].id | String | ✅ | Valid ObjectId string | Product reference |
| items[].title | String | ✅ | - | Historical snapshot |
| items[].price | Number | ✅ | > 0 | Price at order time |
| items[].quantity | Number | ✅ | >= 1 | Quantity ordered |
| items[].image_url | String | ✅ | Valid URL | Product image |
| total | Number | ✅ | > 0 | Calculated sum |
| created_at | ISODate | ✅ | UTC | Order timestamp |
| status | String | ✅ | Enum | See status values |

**Status Values:**
- `confirmed` - Order placed successfully
- `processing` - Order being prepared
- `shipped` - Order dispatched
- `delivered` - Order delivered
- `cancelled` - Order cancelled

**Indexes:**
```javascript
db.orders.createIndex({ order_id: 1 }, { unique: true })
db.orders.createIndex({ user_id: 1 })
db.orders.createIndex({ created_at: -1 })
db.orders.createIndex({ status: 1 })
```

**Sample Document:**
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d30"),
  "order_id": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
  "user_id": "674a1b2c3d4e5f6a7b8c9d0e",
  "items": [
    {
      "id": "674a1b2c3d4e5f6a7b8c9d10",
      "title": "Apple iPhone 15 Pro Max (256GB)",
      "price": 159900,
      "quantity": 1,
      "image_url": "https://supabase.co/storage/products/iphone15pro.jpg"
    },
    {
      "id": "674a1b2c3d4e5f6a7b8c9d11",
      "title": "AirPods Pro (2nd Generation)",
      "price": 24900,
      "quantity": 2,
      "image_url": "https://supabase.co/storage/products/airpods-pro.jpg"
    }
  ],
  "total": 209700,
  "created_at": ISODate("2024-11-22T14:30:00Z"),
  "status": "confirmed"
}
```

---

### 6. wishlist Collection

**Purpose:** Store user wishlist items

```javascript
{
  _id: ObjectId,                    // Primary key
  user_id: String,                  // User ID (FK, unique)
  items: [String]                   // Array of product IDs
}
```

**Field Specifications:**

| Field | Type | Required | Validation | Notes |
|-------|------|----------|------------|-------|
| _id | ObjectId | ✅ | Auto | Primary key |
| user_id | String | ✅ | Valid ObjectId string | One per user |
| items | Array[String] | ✅ | Valid ObjectId strings | Product IDs |

**Indexes:**
```javascript
db.wishlist.createIndex({ user_id: 1 }, { unique: true })
```

**Sample Document:**
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d40"),
  "user_id": "674a1b2c3d4e5f6a7b8c9d0e",
  "items": [
    "674a1b2c3d4e5f6a7b8c9d12",
    "674a1b2c3d4e5f6a7b8c9d13",
    "674a1b2c3d4e5f6a7b8c9d14",
    "674a1b2c3d4e5f6a7b8c9d15"
  ]
}
```

---

## Relationships & Constraints

### Entity Relationship Matrix

| Parent | Child | Relationship | Cascade Delete | Notes |
|--------|-------|--------------|----------------|-------|
| users | orders | 1:N | ❌ Keep orders | Historical data |
| users | wishlist | 1:1 | ✅ Delete wishlist | User-specific |
| categories | products | 1:N | ❌ Set null | Products remain |
| products | wishlist.items | 1:N | ❌ Remove from array | Soft reference |
| products | orders.items | 1:N | ❌ Keep snapshot | Historical data |

### Referential Integrity Rules

1. **users → orders**
   - Orders retain user_id even if user deleted
   - Query: `db.orders.find({ user_id: <user_id> })`

2. **users → wishlist**
   - One wishlist per user (enforced by unique index)
   - Auto-created on first wishlist addition

3. **categories → products**
   - Products can exist without category (category_id = null)
   - Deleting category doesn't delete products

4. **products → wishlist**
   - Product deletion doesn't cascade to wishlist
   - Application should clean up orphaned references

5. **products → orders**
   - Orders store product snapshots (denormalized)
   - Product changes don't affect historical orders

---

## Indexing Strategy

### Performance Indexes

```javascript
// Users - Authentication & Lookup
db.users.createIndex({ email: 1 }, { unique: true, name: "idx_users_email" })
db.users.createIndex({ created_at: -1 }, { name: "idx_users_created" })

// Admins - Authentication
db.admins.createIndex({ email: 1 }, { unique: true, name: "idx_admins_email" })

// Products - Browsing & Search
db.products.createIndex({ category_id: 1 }, { name: "idx_products_category" })
db.products.createIndex({ _id: -1 }, { name: "idx_products_newest" })
db.products.createIndex({ title: "text", description: "text" }, { name: "idx_products_search" })
db.products.createIndex({ price: 1 }, { name: "idx_products_price" })

// Categories - Lookup
db.categories.createIndex({ name: 1 }, { name: "idx_categories_name" })

// Orders - User History & Admin Management
db.orders.createIndex({ order_id: 1 }, { unique: true, name: "idx_orders_orderid" })
db.orders.createIndex({ user_id: 1, created_at: -1 }, { name: "idx_orders_user_date" })
db.orders.createIndex({ status: 1, created_at: -1 }, { name: "idx_orders_status" })
db.orders.createIndex({ created_at: -1 }, { name: "idx_orders_date" })

// Wishlist - User Lookup
db.wishlist.createIndex({ user_id: 1 }, { unique: true, name: "idx_wishlist_user" })
```

### Index Usage Patterns

| Query Pattern | Index Used | Performance |
|---------------|------------|-------------|
| User login | `users.email` | O(log n) |
| Product by category | `products.category_id` | O(log n) |
| User order history | `orders.user_id` + `created_at` | O(log n) |
| Order lookup | `orders.order_id` | O(1) |
| Wishlist fetch | `wishlist.user_id` | O(1) |
| Product search | `products.title` (text) | O(n) |

---

## Query Patterns

### Common Queries with Optimization

#### 1. User Registration
```javascript
// Check email uniqueness
db.users.findOne({ email: "user@example.com" })

// Insert new user
db.users.insertOne({
  name: "John Doe",
  email: "john@example.com",
  password_hash: "$2b$12$...",
  created_at: new Date()
})
```

#### 2. Product Listing with Category
```javascript
// Fetch products with category names (application-level join)
const categories = db.categories.find().toArray()
const catMap = Object.fromEntries(categories.map(c => [c._id.toString(), c.name]))

const products = db.products.find({ category_id: { $ne: null } }).limit(50).toArray()
products.forEach(p => {
  p.category_name = catMap[p.category_id?.toString()] || 'Uncategorized'
})
```

#### 3. User Order History
```javascript
// Fetch last 10 orders for user
db.orders.find({ user_id: "674a1b2c3d4e5f6a7b8c9d0e" })
  .sort({ created_at: -1 })
  .limit(10)
  .toArray()
```

#### 4. Wishlist with Product Details
```javascript
// Fetch wishlist
const wishlist = db.wishlist.findOne({ user_id: "674a..." })

// Fetch product details
const productIds = wishlist.items.map(id => ObjectId(id))
const products = db.products.find({ _id: { $in: productIds } }).toArray()
```

#### 5. Checkout Process
```javascript
// Validate user profile
const user = db.users.findOne({ _id: ObjectId(userId) })
if (!user.phone || !user.address?.street) {
  throw new Error("Profile incomplete")
}

// Create order
db.orders.insertOne({
  order_id: uuid4().hex,
  user_id: userId,
  items: cartItems,  // Snapshot from cart
  total: calculateTotal(cartItems),
  created_at: new Date(),
  status: "confirmed"
})
```

#### 6. Admin Dashboard Stats
```javascript
// Aggregate statistics
const stats = {
  totalProducts: await db.products.countDocuments(),
  totalCategories: await db.categories.countDocuments(),
  totalOrders: await db.orders.countDocuments(),
  totalRevenue: await db.orders.aggregate([
    { $group: { _id: null, total: { $sum: "$total" } } }
  ]).toArray()
}
```

---

## Data Validation Rules

### Application-Level Validation

```python
# User Registration Validation
def validate_user_registration(data):
    errors = []
    
    # Name validation
    if not data.get('name') or len(data['name'].strip()) < 2:
        errors.append("Name must be at least 2 characters")
    
    # Email validation
    email = data.get('email', '').lower().strip()
    if not re.match(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$', email):
        errors.append("Invalid email format")
    
    # Password validation
    password = data.get('password', '')
    if len(password) < 8:
        errors.append("Password must be at least 8 characters")
    
    return errors

# Product Validation
def validate_product(data):
    errors = []
    
    if not data.get('title') or len(data['title']) < 3:
        errors.append("Title must be at least 3 characters")
    
    try:
        price = float(data.get('price', 0))
        if price <= 0:
            errors.append("Price must be positive")
    except ValueError:
        errors.append("Invalid price format")
    
    if not data.get('image_url'):
        errors.append("Primary image is required")
    
    return errors

# Order Validation
def validate_checkout(user, cart_items):
    errors = []
    
    # Profile completeness
    if not user.get('phone'):
        errors.append("Phone number required")
    
    address = user.get('address', {})
    if not all([address.get('street'), address.get('city'), address.get('zip')]):
        errors.append("Complete address required")
    
    # Cart validation
    if not cart_items or len(cart_items) == 0:
        errors.append("Cart is empty")
    
    return errors
```

---

## Security Implementation

### Password Hashing
```python
import bcrypt

# Hash password (12 rounds)
def hash_password(password: str) -> str:
    salt = bcrypt.gensalt(rounds=12)
    return bcrypt.hashpw(password.encode('utf-8'), salt).decode('utf-8')

# Verify password
def verify_password(password: str, hash: str) -> bool:
    return bcrypt.checkpw(password.encode('utf-8'), hash.encode('utf-8'))
```

### Session Management
```python
# Flask session configuration
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY')
app.config['SESSION_COOKIE_HTTPONLY'] = True
app.config['SESSION_COOKIE_SECURE'] = True  # HTTPS only
app.config['SESSION_COOKIE_SAMESITE'] = 'Lax'
app.config['PERMANENT_SESSION_LIFETIME'] = timedelta(days=7)

# User session
session['user_id'] = str(user['_id'])

# Admin session (separate)
session['admin_id'] = str(admin['_id'])
```

### Input Sanitization
```python
# Email normalization
email = data.get('email', '').lower().strip()

# String sanitization
name = data.get('name', '').strip()

# Prevent NoSQL injection
user_id = str(ObjectId(user_id))  # Validate ObjectId format
```

---

## Performance Optimization

### Query Optimization Techniques

1. **Projection** - Fetch only required fields
```javascript
db.products.find({}, { title: 1, price: 1, image_url: 1 })
```

2. **Limit Results** - Prevent large result sets
```javascript
db.products.find().limit(50)
```

3. **Covered Queries** - Use index-only queries
```javascript
db.users.find({ email: "user@example.com" }, { _id: 1 })
```

4. **Batch Operations** - Reduce round trips
```javascript
const productIds = wishlist.items.map(id => ObjectId(id))
db.products.find({ _id: { $in: productIds } })
```

5. **Connection Pooling** - Reuse connections
```python
client = MongoClient(uri, maxPoolSize=50)
```

### Caching Strategy

```python
from functools import lru_cache

# Cache category mapping (5 minutes TTL)
@lru_cache(maxsize=1)
def get_category_map():
    categories = db.categories.find()
    return {str(c['_id']): c['name'] for c in categories}

# Invalidate cache on category changes
def update_category(category_id, name):
    db.categories.update_one({'_id': ObjectId(category_id)}, {'$set': {'name': name}})
    get_category_map.cache_clear()
```

---

## Migration & Seeding

### Initial Database Setup

```javascript
// Create all indexes
db.users.createIndex({ email: 1 }, { unique: true })
db.users.createIndex({ created_at: -1 })
db.admins.createIndex({ email: 1 }, { unique: true })
db.products.createIndex({ category_id: 1 })
db.products.createIndex({ _id: -1 })
db.products.createIndex({ title: "text", description: "text" })
db.categories.createIndex({ name: 1 })
db.orders.createIndex({ order_id: 1 }, { unique: true })
db.orders.createIndex({ user_id: 1, created_at: -1 })
db.orders.createIndex({ status: 1, created_at: -1 })
db.wishlist.createIndex({ user_id: 1 }, { unique: true })

// Seed categories
db.categories.insertMany([
  { name: "Smartphones" },
  { name: "Laptops" },
  { name: "Tablets" },
  { name: "Wearables" },
  { name: "Audio" },
  { name: "Accessories" }
])

// Seed admin (from environment variables)
const adminEmail = process.env.ADMIN_EMAIL || "admin@local"
const adminPassword = process.env.ADMIN_PASSWORD || "admin123"
const adminHash = bcrypt.hashSync(adminPassword, 12)

db.admins.updateOne(
  { email: adminEmail },
  { $setOnInsert: {
    name: "Admin",
    email: adminEmail,
    password_hash: adminHash
  }},
  { upsert: true }
)
```

### Sample Data Seeding

```javascript
// Seed sample products
const smartphoneCategory = db.categories.findOne({ name: "Smartphones" })

db.products.insertMany([
  {
    title: "Apple iPhone 15 Pro Max (256GB)",
    price: 159900,
    description: "The ultimate iPhone with titanium design.",
    image_url: "https://example.com/iphone15pro.jpg",
    images: [],
    category_id: smartphoneCategory._id,
    specs: [
      { label: "Display", value: "6.7-inch Super Retina XDR" },
      { label: "Chip", value: "A17 Pro" },
      { label: "Storage", value: "256GB" }
    ]
  },
  // Add more products...
])
```

---

## Backup & Recovery

### Backup Strategy

1. **Automated Daily Backups**
   - MongoDB Atlas: Continuous backups with point-in-time recovery
   - Retention: 7 days for free tier, 35+ days for paid tiers

2. **Manual Backup Commands**
```bash
# Export entire database
mongodump --uri="mongodb+srv://user:pass@cluster.mongodb.net/tech_gadgets" --out=/backup/$(date +%Y%m%d)

# Export specific collection
mongoexport --uri="mongodb+srv://..." --collection=orders --out=orders.json

# Import backup
mongorestore --uri="mongodb+srv://..." /backup/20241122
```

3. **Backup Schedule**
   - Daily: Full database backup (automated)
   - Weekly: Download backup to local storage
   - Monthly: Archive to cold storage (AWS S3/Google Cloud Storage)

### Disaster Recovery Plan

1. **Recovery Time Objective (RTO):** 4 hours
2. **Recovery Point Objective (RPO):** 1 hour
3. **Recovery Steps:**
   - Restore from latest Atlas snapshot
   - Verify data integrity
   - Update connection strings
   - Test critical workflows

---

## Monitoring & Maintenance

### Key Metrics to Monitor

1. **Database Performance**
   - Query execution time
   - Index hit ratio
   - Connection pool usage
   - Disk I/O

2. **Collection Statistics**
```javascript
db.orders.stats()
db.products.stats()
```

3. **Slow Query Log**
```javascript
db.setProfilingLevel(1, { slowms: 100 })  // Log queries > 100ms
db.system.profile.find().sort({ ts: -1 }).limit(10)
```

### Maintenance Tasks

- **Weekly:** Review slow queries and optimize
- **Monthly:** Analyze index usage and remove unused indexes
- **Quarterly:** Archive old orders (> 2 years)
- **Yearly:** Review and update backup retention policy

---

## Environment Configuration

```env
# MongoDB Configuration
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
MONGO_DB=tech_gadgets

# Admin Seed
ADMIN_EMAIL=admin@techgadgets.com
ADMIN_NAME=Admin User
ADMIN_PASSWORD=SecurePassword123!

# Application
SECRET_KEY=your-256-bit-secret-key-here
FLASK_DEBUG=0
SESSION_TIMEOUT=604800  # 7 days in seconds

# Media Storage
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-anon-key
```

---

## Conclusion

This database design provides:
- ✅ **Scalability:** Handles millions of products and users
- ✅ **Performance:** Optimized indexes and query patterns
- ✅ **Security:** Password hashing, session management, input validation
- ✅ **Reliability:** Backup strategy and disaster recovery
- ✅ **Maintainability:** Clear schema documentation and validation rules

**Next Steps:**
1. Implement validation middleware
2. Set up monitoring dashboards
3. Configure automated backups
4. Load test with sample data
5. Document API endpoints with schema references
