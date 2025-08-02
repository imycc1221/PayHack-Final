# Boss Bayar! - MSME Point of Sale Application

A comprehensive, modern Point of Sale (POS) application designed for Malaysian Micro, Small, and Medium Enterprises (MSMEs). Built with React and Tailwind CSS, featuring a clean, Apple-inspired design language.

## Features

### 🚀 Onboarding Flow
- Multi-step business registration
- Business classification (MICRO, SMALL, MEDIUM, LARGE)
- Complete profile setup with 5 sections:
  - Business Details
  - Owner Details
  - Bank Connection
  - E-Wallet Connection
  - Credit Check Authorization

### 💳 Point of Sale
- Product catalog with categories
- Quick add to cart functionality
- Dual payment methods (QR & Cash)
- Real-time cart management
- Custom product addition

### 📊 Analytics Dashboard
- Revenue tracking
- Transaction history
- Top-selling products
- Performance metrics by period

### 📱 Services Hub
- Business financing options
- Insurance integration
- Smart accounting
- Digital marketing tools
- Inventory management
- Delivery integration

### 👤 Profile Management
- Business information
- Connected accounts
- Settings and preferences
- Profile completion tracking

## Technology Stack

- **Frontend Framework**: React 18.2
- **Routing**: React Router v6
- **Styling**: Tailwind CSS 3.4
- **State Management**: React Context API
- **Build Tool**: Create React App
- **Package Manager**: npm

## Installation & Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Start the development server**:
   ```bash
   npm start
   ```
   The app will open at [http://localhost:3000](http://localhost:3000)

3. **Build for production**:
   ```bash
   npm run build
   ```

## Project Structure

```
src/
├── components/           # Reusable components
│   ├── onboarding/      # Onboarding flow components
│   ├── pos/             # Point of sale components
│   ├── AppLayout.js     # Main app layout wrapper
│   └── BottomNav.js     # Bottom navigation bar
├── context/             # Global state management
│   └── AppContext.js    # Main app context
├── pages/               # Main page components
│   ├── Onboarding.js    # Onboarding controller
│   ├── HomePage.js      # POS main page
│   ├── DataPage.js      # Analytics dashboard
│   ├── ServicePage.js   # Services hub
│   ├── ProfilePage.js   # User profile
│   └── EInvoicePage.js  # Invoice display
├── App.js               # Main app component
├── App.css              # Global styles
├── index.js             # App entry point
└── index.css            # Tailwind imports
```

## Key Features Implementation

### State Management
The app uses React Context API for global state management, storing:
- Business information
- Cart items
- Products catalog
- Transaction history
- User preferences

### Data Persistence
Local Storage is used to persist:
- Onboarding completion status
- Business data
- Transaction history

### Payment Flow
1. **QR Payment**: Simulates DuitNow QR code generation
2. **Cash Payment**: Includes change calculation with number pad

### Responsive Design
- Mobile-first approach
- Tablet and desktop optimized
- Touch-friendly interface

## Usage Guide

### First Time Setup
1. Launch the app - you'll be directed to onboarding
2. Answer business classification questions
3. Complete all 5 profile sections
4. Start using the POS system

### Daily Operations
1. **Add Products**: Click "Add Product" on home page
2. **Process Sales**: Add items to cart → Checkout → Select payment
3. **View Analytics**: Navigate to Data tab
4. **Manage Services**: Explore Services tab for business tools

### Profile Management
- View completion status in Profile tab
- Update business information
- Manage connected accounts
- Access help and support

## Development Notes

### Adding New Features
1. Create component in appropriate folder
2. Update routing in App.js if needed
3. Add to AppContext for state management
4. Follow existing design patterns

### Styling Guidelines
- Use Tailwind utility classes
- Follow the established color scheme
- Maintain consistent spacing (4px grid)
- Use rounded corners (rounded-xl, rounded-2xl)

### Code Style
- Functional components with hooks
- Descriptive variable names
- Component-based architecture
- Clear file organization

## Future Enhancements
- Real payment gateway integration
- Inventory tracking system
- Multi-language support
- Cloud data sync
- Receipt printer integration
- Advanced reporting features

## License
This project is created for demonstration purposes.

## Support
For issues or questions, please refer to the Help Center in the app's Profile section.