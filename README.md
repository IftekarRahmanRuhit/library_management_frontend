# LibraryHub - Library Management System

A modern, responsive library management system built with React and TypeScript. This application provides a comprehensive solution for managing books, tracking borrowing activities, and maintaining library operations.

🌐 **Live Demo**: [https://smartlibarary.netlify.app/](https://smartlibarary.netlify.app/)

## ✨ Features

### 📚 Book Management
- **View All Books**: Browse the complete library catalog with pagination
- **Add New Books**: Create new book entries with detailed information
- **Edit Books**: Update existing book details and availability
- **Delete Books**: Remove books from the library with confirmation
- **Book Details**: View comprehensive information about each book

### 📖 Borrowing System
- **Borrow Books**: Allow users to borrow available books
- **Borrower Information**: Collect borrower name, email, and due date
- **Quantity Management**: Support borrowing multiple copies
- **Borrow Tracking**: Monitor all borrowing activities
- **Borrow Summary**: View aggregated borrowing statistics

### 🎨 User Interface
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Modern UI**: Clean, intuitive interface with TailwindCSS styling
- **Interactive Elements**: Smooth animations and hover effects
- **Loading States**: Visual feedback during data operations
- **Error Handling**: User-friendly error messages and notifications

## 🛠️ Technology Stack

- **Frontend Framework**: React 19.1.1 with TypeScript
- **State Management**: Redux Toolkit Query (RTK Query)
- **Styling**: TailwindCSS with custom animations
- **Routing**: React Router DOM v7
- **Notifications**: React Hot Toast & SweetAlert2
- **Build Tool**: Create React App (CRA)
- **Deployment**: Netlify

## 📁 Project Structure

```
src/
├── components/
│   ├── books/
│   │   ├── BookForm.tsx      # Reusable book creation/edit form
│   │   └── BookTable.tsx     # Book listing with actions
│   └── common/
│       ├── Footer.tsx        # Site footer with links
│       ├── LoadingSpinner.tsx # Loading indicator component
│       └── Navbar.tsx        # Navigation header
├── pages/
│   ├── BookDetails.tsx       # Individual book details view
│   ├── BookList.tsx          # Main books listing page
│   ├── BorrowBook.tsx        # Book borrowing form
│   ├── BorrowList.tsx        # All borrow records
│   ├── BorrowSummary.tsx     # Borrowing statistics
│   ├── CreateBook.tsx         # Add new book page
│   ├── EditBook.tsx          # Edit existing book page
│   └── Home.tsx              # Landing page
├── store/
│   ├── api/
│   │   └── libraryApi.ts     # RTK Query API definitions
│   └── index.ts             # Redux store configuration
├── App.tsx                  # Main app component with routing
└── index.tsx               # App entry point
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd library-management-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration (Optional)**
   ```bash
   # Create .env file for API configuration
   REACT_APP_API_URL=https://your-backend.vercel.app/api
   ```

4. **Start development server**
   ```bash
   npm start
   ```

5. **Build for production**
   ```bash
   npm run build
   ```

## 🔧 API Configuration

The application uses RTK Query for API management with flexible endpoint configuration:

- **Base URL Resolution**:
  - `VITE_API_URL` (Vite environment)
  - `REACT_APP_API_URL` (Create React App environment)
  - Fallback: `http://localhost:5000/api`

### Available Endpoints

#### Books API
- `GET /books` - List all books (with pagination, search, filtering)
- `GET /books/:id` - Get specific book details
- `POST /books` - Create new book
- `PUT /books/:id` - Update existing book
- `DELETE /books/:id` - Delete book

#### Borrowing API
- `POST /borrows` - Create new borrow record
- `GET /borrows` - List borrow records (paginated)
- `GET /borrows/summary` - Get borrowing statistics

## 🎯 Key Features Implementation

### Book Management
- **Form Validation**: Client-side validation for required fields
- **Genre Selection**: Predefined genre options with custom support
- **Availability Toggle**: Enable/disable books for borrowing
- **Copy Management**: Track multiple copies of the same book

### Borrowing System
- **User-Friendly Forms**: Intuitive borrowing interface
- **Date Validation**: Due date selection with validation
- **Quantity Control**: Support for borrowing multiple copies
- **Status Tracking**: Monitor borrow status (active, returned, overdue)

### User Experience
- **Responsive Navigation**: Mobile-friendly navigation menu
- **Loading States**: Visual feedback during API calls
- **Error Handling**: Comprehensive error messages and fallbacks
- **Confirmation Dialogs**: Safe deletion with SweetAlert2

## 🌐 Deployment

### Netlify Deployment
The application is configured for Netlify deployment with:

- **Build Command**: `npm run build`
- **Publish Directory**: `build`
- **Redirects**: API proxy and SPA fallback configuration
- **Environment Variables**: API URL configuration

### Configuration Files
- `netlify.toml`: Deployment and redirect configuration
- `tailwind.config.js`: TailwindCSS customization
- `postcss.config.js`: PostCSS configuration

## 📱 Responsive Design

The application is fully responsive with:
- **Mobile-First Approach**: Optimized for mobile devices
- **Breakpoint Management**: TailwindCSS responsive utilities
- **Touch-Friendly Interface**: Appropriate button sizes and spacing
- **Adaptive Navigation**: Collapsible mobile menu

## 🎨 UI/UX Features

- **Gradient Backgrounds**: Modern gradient color schemes
- **Smooth Animations**: CSS transitions and hover effects
- **Icon Integration**: Emoji icons for visual appeal
- **Consistent Spacing**: TailwindCSS spacing utilities
- **Typography**: Clean, readable font hierarchy

## 🔧 Available Scripts

- `npm start` - Start development server
- `npm run build` - Create production build
- `npm test` - Run test suite
- `npm run lint` - Run ESLint
- `npm run lint:fix` - Fix ESLint issues

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- React team for the amazing framework
- TailwindCSS for the utility-first CSS framework
- Redux Toolkit team for excellent state management
- Netlify for seamless deployment platform
