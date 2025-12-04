# API Integration Guide

## Quick Start

This guide explains how to use the dynamic API integration in your BookBins application.

---

## 1. API Service Setup

### Importing the API Service

```javascript
import { apiService } from '@/services/apiService';

// Or use the class directly
import ApiService from '@/services/apiService';
const api = new ApiService();
```

### Setting Authentication Token

```javascript
// After user login
apiService.setAuthToken(userToken);

// Clear token on logout
apiService.setAuthToken(null);
```

---

## 2. Making API Calls

### Method 1: Using Custom Hooks (Recommended)

```javascript
import { useBooks, useNewReleases, useBookById } from '@/hooks/useApi';

function BooksComponent() {
  // Auto-fetch on mount
  const { data: books, loading, error } = useBooks(autoFetch = true);
  
  // Manual fetch
  const { data: book, execute: fetchBook } = useBookById(bookId);
  
  const handleClick = async () => {
    try {
      const result = await fetchBook();
      console.log(result);
    } catch (err) {
      console.error(err);
    }
  };

  return (
    <div>
      {loading && <p>Loading...</p>}
      {error && <p>Error: {error}</p>}
      {books && books.map(book => <BookCard key={book.id} book={book} />)}
      <button onClick={handleClick}>Fetch Book {bookId}</button>
    </div>
  );
}
```

### Method 2: Using API Service Directly

```javascript
import { apiService } from '@/services/apiService';

async function fetchBooks() {
  try {
    // Get all books
    const books = await apiService.getBooks();
    
    // Get with parameters
    const pageBooks = await apiService.getBooks({ page: 1, limit: 20 });
    
    console.log(books);
  } catch (error) {
    console.error('Failed to fetch books:', error);
  }
}

async function createNewOrder() {
  try {
    const order = await apiService.createOrder({
      items: [
        { bookId: 1, quantity: 2 },
        { bookId: 3, quantity: 1 }
      ],
      shippingAddress: {
        street: '123 Book Lane',
        city: 'Reading City',
        zip: '110001'
      }
    });
    
    console.log('Order created:', order);
  } catch (error) {
    console.error('Failed to create order:', error);
  }
}
```

---

## 3. Available API Endpoints

### Books

```javascript
// Get all books (with optional pagination)
await apiService.getBooks({ page: 1, limit: 20 });

// Get specific book
await apiService.getBookById(bookId);

// Get books by category
await apiService.getBooksByCategory('Fiction', { sort: 'popularity' });

// Get new releases
await apiService.getNewReleases({ limit: 10 });

// Get popular books
await apiService.getPopularBooks();

// Search books
await apiService.searchBooks('Harry Potter', { 
  category: 'Fiction',
  minPrice: 200,
  maxPrice: 500
});
```

### Categories

```javascript
// Get all categories
await apiService.getCategories();

// Get specific category
await apiService.getCategoryById(categoryId);
```

### User Authentication & Profile

```javascript
// Login
const user = await apiService.login('email@example.com', 'password');
// Automatically sets token: apiService.setAuthToken(user.token);

// Register
const newUser = await apiService.register({
  name: 'John Doe',
  email: 'john@example.com',
  password: 'securePassword',
  phone: '9876543210'
});

// Get profile
const profile = await apiService.getUserProfile();

// Update profile
await apiService.updateUserProfile({
  name: 'Jane Doe',
  phone: '9876543211'
});
```

### Wishlist

```javascript
// Get wishlist
const wishlist = await apiService.getWishlist();

// Add to wishlist
await apiService.addToWishlist(bookId);

// Remove from wishlist
await apiService.removeFromWishlist(bookId);
```

### Cart

```javascript
// Get cart
const cart = await apiService.getCart();

// Add item to cart
await apiService.addToCart({
  bookId: 1,
  quantity: 2
});

// Update cart item
await apiService.updateCartItem(itemId, {
  quantity: 3
});

// Remove from cart
await apiService.removeFromCart(itemId);

// Checkout
const order = await apiService.checkout({
  shippingAddress: { ... },
  paymentMethod: 'card',
  couponCode: 'SAVE20'
});
```

### Orders

```javascript
// Get all orders
const orders = await apiService.getOrders();

// Get specific order
const order = await apiService.getOrderById(orderId);

// Create order
const newOrder = await apiService.createOrder({
  items: [...],
  shippingAddress: {...}
});

// Update order
await apiService.updateOrder(orderId, {
  status: 'shipped'
});

// Cancel order
await apiService.cancelOrder(orderId);
```

### Reviews

```javascript
// Get reviews for a book
const reviews = await apiService.getBookReviews(bookId);

// Create review
await apiService.createReview({
  bookId: 1,
  rating: 5,
  title: 'Amazing book!',
  comment: 'Highly recommended...'
});

// Update review
await apiService.updateReview(reviewId, {
  rating: 4,
  comment: 'Updated comment'
});

// Delete review
await apiService.deleteReview(reviewId);
```

### Testimonials

```javascript
// Get testimonials
const testimonials = await apiService.getTestimonials();

// Create testimonial
await apiService.createTestimonial({
  name: 'John Doe',
  role: 'Customer',
  text: 'Great service!',
  rating: 5
});
```

---

## 4. Error Handling

### Understanding Error Structure

```javascript
try {
  await apiService.someMethod();
} catch (error) {
  // Error object structure:
  // {
  //   status: 400,           // HTTP status code
  //   message: 'Error text', // Error message
  //   data: { ... }          // Additional error data from API
  // }
  
  if (error.status === 401) {
    // Unauthorized - redirect to login
  } else if (error.status === 404) {
    // Not found
  } else if (error.status === 500) {
    // Server error
  }
  
  console.error(error.message);
}
```

### Using Custom Hooks with Error Handling

```javascript
import { useBooks } from '@/hooks/useApi';

function MyComponent() {
  const { data, loading, error, reset } = useBooks();

  if (loading) return <LoadingSpinner />;
  
  if (error) {
    return (
      <div>
        <p>Error: {error}</p>
        <button onClick={reset}>Retry</button>
      </div>
    );
  }

  return <BooksList books={data} />;
}
```

---

## 5. Configuration

### Environment Variables

Set these in `.env`:

```env
VITE_API_BASE_URL=http://localhost:3000/api
VITE_API_TIMEOUT=30000
```

### Custom Configuration

Modify `src/config/api.js` to add/remove endpoints:

```javascript
export const API_CONFIG = {
  BASE_URL: API_BASE_URL,
  TIMEOUT: API_TIMEOUT,
  ENDPOINTS: {
    BOOKS: {
      GET_ALL: '/books',
      GET_BY_ID: (id) => `/books/${id}`,
      // Add more endpoints here
    },
  },
};
```

---

## 6. Advanced Usage

### Request with Custom Options

```javascript
// With timeout override
await apiService.request('/books', {
  method: 'GET',
  timeout: 60000,  // 60 seconds
});

// With custom headers
await apiService.request('/books', {
  method: 'POST',
  headers: { 'X-Custom-Header': 'value' },
  data: { ... }
});
```

### Chaining Requests

```javascript
// Get user, then get their orders
async function getUserWithOrders(userId) {
  const user = await apiService.getUserProfile();
  const orders = await apiService.getOrders();
  return { user, orders };
}
```

### Parallel Requests

```javascript
// Fetch multiple resources in parallel
const [books, categories, testimonials] = await Promise.all([
  apiService.getBooks(),
  apiService.getCategories(),
  apiService.getTestimonials()
]);
```

---

## 7. Example Component

### Complete Example: Book List with Filtering

```javascript
import { useState } from 'react';
import { useBooks, useCategories } from '@/hooks/useApi';
import { apiService } from '@/services/apiService';

export function BookListing() {
  const [selectedCategory, setSelectedCategory] = useState('All');
  const [searchTerm, setSearchTerm] = useState('');
  
  // Auto-fetch books and categories
  const { data: books, loading: booksLoading, error: booksError } = useBooks(true);
  const { data: categories, loading: categoriesLoading } = useCategories(true);

  const handleSearch = async (e) => {
    const term = e.target.value;
    setSearchTerm(term);
    
    if (term.length > 2) {
      try {
        const results = await apiService.searchBooks(term);
        // Handle results
      } catch (error) {
        console.error(error);
      }
    }
  };

  const handleAddToCart = async (bookId) => {
    try {
      await apiService.addToCart({ bookId, quantity: 1 });
      alert('Added to cart!');
    } catch (error) {
      alert(`Error: ${error.message}`);
    }
  };

  if (booksLoading || categoriesLoading) return <div>Loading...</div>;
  if (booksError) return <div>Error: {booksError}</div>;

  const filtered = selectedCategory === 'All'
    ? books
    : books?.filter(b => b.category === selectedCategory);

  return (
    <div>
      {/* Category Filter */}
      <select value={selectedCategory} onChange={(e) => setSelectedCategory(e.target.value)}>
        <option>All</option>
        {categories?.map(cat => <option key={cat.id}>{cat.name}</option>)}
      </select>

      {/* Search */}
      <input
        type="text"
        placeholder="Search books..."
        value={searchTerm}
        onChange={handleSearch}
      />

      {/* Books List */}
      <div>
        {filtered?.map(book => (
          <div key={book.id}>
            <h3>{book.title}</h3>
            <p>{book.author}</p>
            <p>₹{book.price}</p>
            <button onClick={() => handleAddToCart(book.id)}>Add to Cart</button>
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## 8. Debugging

### Enable Console Logging

The API service logs errors automatically:

```javascript
// All errors are logged to console
// Check browser DevTools Console for details
```

### Common Issues

**401 Unauthorized**
- Ensure token is set: `apiService.setAuthToken(token)`
- Token may have expired, prompt user to re-login

**404 Not Found**
- Check endpoint URL in `src/config/api.js`
- Verify resource exists on server

**Network Timeout**
- Increase timeout: `VITE_API_TIMEOUT=60000` in `.env`
- Check server connectivity

---

## 9. Best Practices

✅ **Do:**
- Use custom hooks for common operations
- Set authentication token after login
- Handle errors gracefully
- Use environment variables for configuration
- Reset state when needed with hook's `reset()` method

❌ **Don't:**
- Mix API calls between hooks and direct service calls
- Hardcode API URLs
- Ignore error states
- Make requests without error handling
- Create multiple API service instances

---

## 10. Migration Checklist

When migrating to a real backend:

- [ ] Update `VITE_API_BASE_URL` in `.env`
- [ ] Verify all endpoints exist on backend
- [ ] Test authentication flow
- [ ] Test error responses
- [ ] Setup CORS if needed
- [ ] Add rate limiting handling
- [ ] Setup API documentation
- [ ] Configure caching strategies
- [ ] Add request/response logging
- [ ] Setup monitoring/analytics

---

## Support

For issues:
1. Check `src/services/apiService.js` implementation
2. Review `src/config/api.js` endpoints
3. Check `.env` configuration
4. View browser console for detailed errors
5. Enable verbose logging if needed

---

**Last Updated**: December 4, 2025
**API Version**: 1.0
**Framework**: React 18 + Vite
