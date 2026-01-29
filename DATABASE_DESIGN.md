# Database Design - Tech Gadgets E-Commerce Platform

## Overview
This document outlines the complete database schema for the Tech Gadgets e-commerce platform. The application uses **MongoDB** as the database system, with collections designed to support customer shopping, order management, and administrative functions.

**Database Name:** `tech_gadgets`

---

## Collections

### 1. **users**
Stores customer account information and profile data.

#### Schema
```javascript
{
  _id: ObjectId,                    // Auto-generated MongoDB ID
  name: String,                     // User's full name
  email: String,                    // User's email (unique, lowercase)
  password_hash: String,            // Bcrypt hashed password
  phone: String,                    // Phone number (optional)
  created_at: DateTime,             // Account creation timestamp
  address: {                        // Shipping address (optional)
    name: String,                   // Recipient name
    street: String,                 // Street address
    city: String,                   // City
    zip: String                     // ZIP/Postal code
  }
}
```

#### Indexes
- `email` (unique) - For fast user lookup and preventing duplicates
- `created_at` - For sorting users by registration date

#### Business Rules
- Email must be unique and stored in lowercase
- Password must be hashed using bcrypt before storage
- Profile must be complete (name, phone, address fields) before checkout
- Created_at is set automatically on registration

#### Sample Document
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d0e"),
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password_hash": "$2b$12$KIXxFz...",
  "phone": "+91-9876543210",
  "created_at": ISODate("2024-11-20T10:30:00Z"),
  "address": {
    "name": "John Doe",
    "street": "123 Main Street, Apt 4B",
    "city": "Mumbai",
    "zip": "400001"
  }
}
```

---

### 2. **admins**
Stores administrator account information for backend management.

#### Schema
```javascript
{
  _id: ObjectId,                    // Auto-generated MongoDB ID
  name: String,                     // Admin's full name
  email: String,                    // Admin's email (unique, lowercase)
  password_hash: String,            // Bcrypt hashed password
  username: String                  // Admin username (optional)
}
```

#### Indexes
- `email` (unique) - For admin authentication

#### Business Rules
- Email must be unique and stored in lowercase
- Password must be hashed using bcrypt
- Auto-seeded from environment variables if no admin exists
- Default credentials: admin@local / admin123 (should be changed in production)

#### Sample Document
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d0f"),
  "name": "Admin User",
  "email": "admin@techgadgets.com",
  "password_hash": "$2b$12$KIXxFz...",
  "username": "admin"
}
```

---

### 3. **products**
Stores product catalog information.

#### Schema
```javascript
{
  _id: ObjectId,                    // Auto-generated MongoDB ID
  title: String,                    // Product name/title
  price: Number,                    // Product price (in rupees)
  description: String,              // Product description
  image_url: String,                // Primary product image URL
  images: [String],                 // Array of additional image URLs
  category_id: ObjectId,            // Reference to categories collection
  specs: [                          // Product specifications
    {
      label: String,                // Spec name (e.g., "RAM")
      value: String                 // Spec value (e.g., "16GB")
    }
  ]
}
```

#### Indexes
- `category_id` - For filtering products by category
- `_id` (descending) - For fetching newest products

#### Relationships
- `category_id` → `categories._id` (Many-to-One)

#### Business Rules
- Price should be a positive number
- At least one image (image_url) is required
- Images array can contain multiple product photos
- Specs are optional but recommended for detailed product information

#### Sample Document
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d10"),
  "title": "iPhone 15 Pro Max",
  "price": 159900,
  "description": "The ultimate iPhone with titanium design, A17 Pro chip, and advanced camera system.",
  "image_url": "https://example.com/images/iphone15pro.jpg",
  "images": [
    "https://example.com/images/iphone15pro-1.jpg",
    "https://example.com/images/iphone15pro-2.jpg",
    "https://example.com/images/iphone15pro-3.jpg"
  ],
  "category_id": ObjectId("674a1b2c3d4e5f6a7b8c9d20"),
  "specs": [
    { "label": "Display", "value": "6.7-inch Super Retina XDR" },
    { "label": "Chip", "value": "A17 Pro" },
    { "label": "Storage", "value": "256GB" },
    { "label": "Camera", "value": "48MP Main + 12MP Ultra Wide + 12MP Telephoto" }
  ]
}
```

---

### 4. **categories**
Stores product categories for organization and filtering.

#### Schema
```javascript
{
  _id: ObjectId,                    // Auto-generated MongoDB ID
  name: String                      // Category name
}
```

#### Indexes
- `name` - For category lookup and display

#### Business Rules
- Category names should be unique (enforced at application level)
- Deleting a category doesn't delete associated products (category_id becomes null)

#### Sample Documents
```javascript
[
  {
    "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d20"),
    "name": "Smartphones"
  },
  {
    "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d21"),
    "name": "Laptops"
  },
  {
    "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d22"),
    "name": "Wearables"
  },
  {
    "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d23"),
    "name": "Audio"
  }
]
```

---

### 5. **orders**
Stores customer order information.

#### Schema
```javascript
{
  _id: ObjectId,                    // Auto-generated MongoDB ID
  order_id: String,                 // Unique order identifier (UUID hex)
  user_id: String,                  // Reference to users collection (stored as string)
  items: [                          // Array of ordered items
    {
      id: String,                   // Product ID
      title: String,                // Product title (snapshot)
      price: Number,                // Product price at time of order (snapshot)
      quantity: Number,             // Quantity ordered
      image_url: String             // Product image (snapshot)
    }
  ],
  total: Number,                    // Total order amount
  created_at: DateTime,             // Order creation timestamp
  status: String                    // Order status: "confirmed", "processing", "shipped", "delivered", "cancelled"
}
```

#### Indexes
- `order_id` (unique) - For order lookup
- `user_id` - For fetching user's order history
- `created_at` (descending) - For sorting orders by date

#### Business Rules
- Order ID is generated using UUID v4 hex format
- Items are snapshots (denormalized) to preserve historical pricing
- Total is calculated from items at checkout time
- Default status is "confirmed"
- User must be authenticated and have complete profile to place order

#### Sample Document
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d30"),
  "order_id": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
  "user_id": "674a1b2c3d4e5f6a7b8c9d0e",
  "items": [
    {
      "id": "674a1b2c3d4e5f6a7b8c9d10",
      "title": "iPhone 15 Pro Max",
      "price": 159900,
      "quantity": 1,
      "image_url": "https://example.com/images/iphone15pro.jpg"
    },
    {
      "id": "674a1b2c3d4e5f6a7b8c9d11",
      "title": "AirPods Pro (2nd Gen)",
      "price": 24900,
      "quantity": 2,
      "image_url": "https://example.com/images/airpods-pro.jpg"
    }
  ],
  "total": 209700,
  "created_at": ISODate("2024-11-22T14:30:00Z"),
  "status": "confirmed"
}
```

---

### 6. **wishlist**
Stores user wishlist items.

#### Schema
```javascript
{
  _id: ObjectId,                    // Auto-generated MongoDB ID
  user_id: String,                  // Reference to users collection (stored as string)
  items: [String]                   // Array of product IDs (as strings)
}
```

#### Indexes
- `user_id` (unique) - One wishlist per user

#### Relationships
- `user_id` → `users._id` (One-to-One)
- `items[]` → `products._id` (One-to-Many)

#### Business Rules
- Each user has exactly one wishlist document
- Items array contains product IDs as strings
- Duplicate product IDs are prevented using `$addToSet`
- Wishlist is created on first item addition (upsert)

#### Sample Document
```javascript
{
  "_id": ObjectId("674a1b2c3d4e5f6a7b8c9d40"),
  "user_id": "674a1b2c3d4e5f6a7b8c9d0e",
  "items": [
    "674a1b2c3d4e5f6a7b8c9d12",
    "674a1b2c3d4e5f6a7b8c9d13",
    "674a1b2c3d4e5f6a7b8c9d14"
  ]
}
```

---

## Entity Relationship Diagram

```
┌─────────────┐
│    users    │
│             │
│ _id (PK)    │◄─────────┐
│ name        │          │
│ email       │          │
│ password    │          │
│ phone       │          │
│ address     │          │
│ created_at  │          │
└─────────────┘          │
       ▲                 │
       │                 │
       │                 │
       │                 │
┌──────┴──────┐   ┌──────┴──────┐
│  wishlist   │   │   orders    │
│             │   │             │
│ _id (PK)    │   │ _id (PK)    │
│ user_id (FK)│   │ order_id    │
│ items[]     │   │ user_id (FK)│
└─────────────┘   │ items[]     │
                  │ total       │
                  │ status      │
                  │ created_at  │
                  └─────────────┘

┌─────────────┐
│  products   │
│             │
│ _id (PK)    │◄──────┐
│ title       │       │
│ price       │       │
│ description │       │
│ image_url   │       │
│ images[]    │       │
│ category_id │───────┼──────┐
│ specs[]     │       │      │
└─────────────┘       │      │
       ▲              │      │
       │              │      │
       │              │      │
    (referenced       │      │
     by wishlist      │      │
     & orders)        │      │
                      │      │
                      │      ▼
                      │  ┌──────────────┐
                      │  │ categories   │
                      │  │              │
                      └──│ _id (PK)     │
                         │ name         │
                         └──────────────┘

┌─────────────┐
│   admins    │
│             │
│ _id (PK)    │
│ name        │
│ email       │
│ password    │
│ username    │
└─────────────┘
```

---

## Data Flow & Key Operations

### 1. **User Registration & Authentication**
```
1. User submits registration form
2. System validates email uniqueness
3. Password is hashed with bcrypt
4. User document created in 'users' collection
5. Session created with user_id
```

### 2. **Product Browsing**
```
1. Fetch products from 'products' collection
2. Join with 'categories' to get category names
3. Return product list with category information
4. Cache category map for performance
```

### 3. **Wishlist Management**
```
1. User adds product to wishlist
2. System upserts wishlist document for user
3. Product ID added to items array using $addToSet
4. Return updated wishlist
```

### 4. **Checkout Process**
```
1. Verify user authentication
2. Check profile completeness (name, phone, address)
3. Validate cart items
4. Calculate order total
5. Create order document with item snapshots
6. Generate unique order_id
7. Set status to 'confirmed'
8. Return order confirmation
```

### 5. **Admin Product Management**
```
1. Admin authentication check
2. CRUD operations on 'products' collection
3. Category assignment via category_id
4. Image and specification management
```

---

## Performance Considerations

### Indexing Strategy
1. **users.email** - Unique index for fast authentication
2. **products.category_id** - For category filtering
3. **orders.user_id** - For user order history
4. **orders.order_id** - Unique index for order lookup
5. **wishlist.user_id** - Unique index, one per user

### Denormalization
- **Orders**: Product details (title, price, image) are denormalized to preserve historical data
- **Category names**: Fetched via joins but could be denormalized for better performance

### Query Optimization
- Use projection to limit returned fields
- Limit result sets (e.g., 50 products, 5 recent orders)
- Cache category mappings in memory
- Use `$in` operator for batch product lookups

---

## Security Considerations

### Password Security
- All passwords hashed using bcrypt with salt
- Minimum 12 rounds for bcrypt hashing
- Never store plain text passwords

### Session Management
- User sessions stored server-side
- Session IDs in secure cookies
- Separate sessions for users and admins

### Data Validation
- Email format validation
- Price must be positive numbers
- Required fields enforced at application level
- Input sanitization to prevent injection

### Authorization
- User authentication required for:
  - Wishlist operations
  - Checkout
  - Profile management
  - Order viewing
- Admin authentication required for:
  - Product CRUD
  - Category CRUD
  - Order management
  - Admin settings

---

## Backup & Maintenance

### Recommended Practices
1. **Daily backups** of entire database
2. **Point-in-time recovery** enabled
3. **Replica sets** for high availability
4. **Regular index optimization**
5. **Archive old orders** (>2 years) to separate collection

### Data Retention
- User accounts: Indefinite (until user requests deletion)
- Orders: Minimum 7 years for tax purposes
- Wishlist: Cleared after 1 year of inactivity
- Admin logs: 90 days

---

## Future Enhancements

### Potential Schema Additions

#### 1. **reviews** Collection
```javascript
{
  _id: ObjectId,
  product_id: ObjectId,
  user_id: String,
  rating: Number,              // 1-5 stars
  comment: String,
  created_at: DateTime,
  verified_purchase: Boolean
}
```

#### 2. **coupons** Collection
```javascript
{
  _id: ObjectId,
  code: String,                // Unique coupon code
  discount_type: String,       // "percentage" or "fixed"
  discount_value: Number,
  min_order_value: Number,
  max_uses: Number,
  used_count: Number,
  valid_from: DateTime,
  valid_until: DateTime,
  active: Boolean
}
```

#### 3. **inventory** Collection
```javascript
{
  _id: ObjectId,
  product_id: ObjectId,
  quantity: Number,
  reserved: Number,            // Items in active carts
  low_stock_threshold: Number,
  last_restocked: DateTime
}
```

#### 4. **notifications** Collection
```javascript
{
  _id: ObjectId,
  user_id: String,
  type: String,                // "order", "promotion", "system"
  title: String,
  message: String,
  read: Boolean,
  created_at: DateTime
}
```

#### 5. **payment_transactions** Collection
```javascript
{
  _id: ObjectId,
  order_id: String,
  user_id: String,
  amount: Number,
  payment_method: String,      // "card", "upi", "netbanking", "cod"
  transaction_id: String,
  status: String,              // "pending", "success", "failed"
  created_at: DateTime,
  completed_at: DateTime
}
```

---

## Migration Scripts

### Initial Setup
```javascript
// Create indexes
db.users.createIndex({ email: 1 }, { unique: true });
db.admins.createIndex({ email: 1 }, { unique: true });
db.orders.createIndex({ order_id: 1 }, { unique: true });
db.orders.createIndex({ user_id: 1 });
db.orders.createIndex({ created_at: -1 });
db.products.createIndex({ category_id: 1 });
db.wishlist.createIndex({ user_id: 1 }, { unique: true });

// Seed default admin (if not exists)
db.admins.updateOne(
  { email: "admin@local" },
  {
    $setOnInsert: {
      name: "Admin",
      email: "admin@local",
      password_hash: "$2b$12$..." // bcrypt hash of "admin123"
    }
  },
  { upsert: true }
);

// Seed sample categories
db.categories.insertMany([
  { name: "Smartphones" },
  { name: "Laptops" },
  { name: "Tablets" },
  { name: "Wearables" },
  { name: "Audio" },
  { name: "Accessories" }
]);
```

---

## Environment Variables

Required environment variables for database configuration:

```env
# MongoDB Configuration
MONGO_URI=mongodb://localhost:27017
MONGO_DB=tech_gadgets

# Admin Seed Configuration
ADMIN_EMAIL=admin@techgadgets.com
ADMIN_NAME=Admin User
ADMIN_PASSWORD=SecurePassword123!

# Application Configuration
SECRET_KEY=your-secret-key-here
FLASK_DEBUG=0
```

---

## Conclusion

This database design provides a solid foundation for the Tech Gadgets e-commerce platform. The schema is:

- **Scalable**: Can handle growing product catalogs and user base
- **Performant**: Optimized indexes and denormalization where needed
- **Secure**: Password hashing, session management, and authorization
- **Flexible**: Easy to extend with new features
- **Maintainable**: Clear structure and documentation

The MongoDB document model allows for flexible schema evolution while maintaining data integrity through application-level validation and business rules.
