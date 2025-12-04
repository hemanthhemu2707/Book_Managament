# BookBins - Book Distribution Platform (JavaScript Version)

A modern, responsive React-based book distribution platform with Tailwind CSS and dynamic API integration.

## Project Structure

```
bookbins/
├── public/
├── src/
│   ├── config/
│   │   ├── api.js              # API endpoints configuration
│   │   └── env.js              # Environment configuration
│   ├── services/
│   │   └── apiService.js       # Centralized API service
│   ├── hooks/
│   │   └── useApi.js           # Custom hooks for API calls
│   ├── utils/
│   │   ├── constants.js        # Application constants
│   │   └── helpers.js          # Helper utilities
│   ├── components/
│   │   ├── figma/
│   │   │   └── ImageWithFallback.jsx
│   │   ├── App.jsx
│   │   ├── Header.jsx
│   │   ├── Hero.jsx
│   │   ├── PopularCategories.jsx
│   │   ├── NewRelease.jsx
│   │   ├── Features.jsx
│   │   ├── BookShowcase.jsx
│   │   ├── Testimonials.jsx
│   │   ├── Newsletter.jsx
│   │   ├── Footer.jsx
│   │   └── ProductCategoryPage.jsx
│   ├── styles/
│   │   └── globals.css
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js              # Vite configuration (JavaScript)
├── .env                         # Environment variables
├── .env.example                 # Example environment file
└── README.md
```

## Key Features

✅ **Dynamic API Integration** - Centralized API service with configurable endpoints
✅ **Modern React Hooks** - Custom hooks for API calls with loading/error states
✅ **Responsive Design** - Tailwind CSS with mobile-first approach
✅ **Smooth Animations** - Motion/Framer Motion animations throughout
✅ **Component Architecture** - Well-organized, reusable components
✅ **Configuration Management** - Env-based configuration
✅ **Helper Utilities** - Common helper functions for date, price, validation, etc.
✅ **Production Ready** - Optimized build with Vite

## Technology Stack

- **React 18** - UI library
- **Vite** - Fast build tool
- **Tailwind CSS** - Utility-first CSS framework
- **Motion/Framer Motion** - Animation library
- **Lucide React** - Icon library
- **Radix UI** - Accessible UI components
- **Fetch API** - For HTTP requests

## Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/bookbins.git
cd bookbins
```

2. Install dependencies
```bash
npm install
```

3. Create environment file
```bash
cp .env.example .env
```

4. Configure API endpoint in `.env`
```
VITE_API_BASE_URL=http://localhost:3000/api
```

## Development

Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## Building for Production

Build the application:
```bash
npm run build
```

This creates an optimized production build in the `dist/` folder.

## API Integration

### Using the API Service

The `apiService` provides all API methods automatically:

```javascript
import { apiService } from '@/services/apiService';

// Get all books
const books = await apiService.getBooks();

// Get books by category
const categoryBooks = await apiService.getBooksByCategory('Fiction');

// Create order
const order = await apiService.createOrder({ items: [...] });

// Set authentication token
apiService.setAuthToken(userToken);
```

### Using the API Hooks

Custom hooks for common operations:

```javascript
import { useBooks, useNewReleases, useCategories } from '@/hooks/useApi';

function MyComponent() {
  const { data: books, loading, error, execute } = useBooks(autoFetch = true);
  const { data: newReleases, loading: loadingNew } = useNewReleases();
  
  return (
    // Component JSX
  );
}
```

## API Endpoints

All endpoints are configured in `src/config/api.js`:

### Books
- `GET /books` - Get all books
- `GET /books/:id` - Get book details
- `GET /books/category/:category` - Get books by category
- `GET /books/new-releases` - Get new releases
- `GET /books/popular` - Get popular books
- `GET /books/search` - Search books

### Categories
- `GET /categories` - Get all categories
- `GET /categories/:id` - Get category details

### Users
- `POST /users/login` - User login
- `POST /users/register` - User registration
- `GET /users/profile` - Get user profile
- `PUT /users/profile` - Update profile
- `GET /users/wishlist` - Get wishlist
- `POST /users/wishlist` - Add to wishlist
- `DELETE /users/wishlist/:id` - Remove from wishlist

### Orders & Cart
- `GET /cart` - Get cart
- `POST /cart/items` - Add to cart
- `PUT /cart/items/:id` - Update cart item
- `DELETE /cart/items/:id` - Remove from cart
- `POST /cart/checkout` - Checkout
- `GET /orders` - Get orders
- `POST /orders` - Create order

## Component Documentation

### Header
Navigation header with responsive mobile menu

**Props:** None

### Hero
Landing section with animated background and offer slider

**Props:** None

### PopularCategories
Horizontal scrolling book marquee with categories

**Props:** None

### NewRelease
Grid display of new and trending books

**Props:** 
- `onBookClick` - Callback when book is clicked

### Features
Six feature cards highlighting platform benefits

**Props:** None

### BookShowcase
Featured books with category filtering

**Props:** None

### Testimonials
Customer testimonials carousel

**Props:** None

### Newsletter
Email subscription section

**Props:** None

### Footer
Footer with links and contact information

**Props:** None

### ProductCategoryPage
Product listing page with filters and sorting

**Props:**
- `onClose` - Callback to close page

## Utility Functions

### Helpers (`utils/helpers.js`)

- `formatPrice(price, currency)` - Format price with currency
- `calculateDiscount(originalPrice, salePrice)` - Calculate discount percentage
- `truncateText(text, length)` - Truncate text
- `formatDate(date, format)` - Format date
- `getTimeAgo(date)` - Get relative time string
- `localStorage` - Safe localStorage wrapper
- `debounce(func, delay)` - Debounce function
- `throttle(func, delay)` - Throttle function
- `validateEmail(email)` - Email validation
- `validatePhoneNumber(phone)` - Phone validation

### Constants (`utils/constants.js`)

- `BOOK_CATEGORIES` - Available book categories
- `SORT_OPTIONS` - Sorting options
- `PRICE_RANGES` - Price range presets
- `HTTP_STATUS` - HTTP status codes
- `STORAGE_KEYS` - LocalStorage keys

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_BASE_URL` | API server URL | `https://api.bookbins.local` |
| `VITE_API_TIMEOUT` | API request timeout (ms) | `30000` |
| `VITE_APP_NAME` | Application name | `BookBins` |
| `VITE_APP_VERSION` | App version | `1.0.0` |
| `VITE_ENABLE_AUTH` | Enable authentication | `true` |
| `VITE_ENABLE_CHECKOUT` | Enable checkout | `true` |
| `VITE_STRIPE_PUBLIC_KEY` | Stripe public key | `` |
| `VITE_GOOGLE_ANALYTICS_ID` | Google Analytics ID | `` |

## Performance Optimizations

- Code splitting with Vite
- Lazy loading components
- Image optimization with fallback
- Efficient API caching strategies
- Debounced search and filter operations

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - See LICENSE file for details

## Support

For issues and questions, please create an issue on the GitHub repository.

## Contributing

Contributions are welcome! Please follow the standard GitHub workflow:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request
