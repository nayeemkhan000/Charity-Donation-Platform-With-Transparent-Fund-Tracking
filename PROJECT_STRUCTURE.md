# Charity Donation Platform - Project Structure

```
charity-donation-platform/
├── src/
│   ├── assets/                 # Static assets (images, icons, etc.)
│   ├── components/            # Reusable components
│   │   ├── layout/           # Layout components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   └── Layout.jsx
│   │   ├── campaigns/        # Campaign-related components
│   │   │   ├── CampaignCard.jsx
│   │   │   ├── CampaignForm.jsx
│   │   │   └── CampaignList.jsx
│   │   ├── donations/        # Donation-related components
│   │   │   ├── DonationForm.jsx
│   │   │   └── PaymentMethods.jsx
│   │   ├── ui/              # UI components
│   │   │   ├── Button.jsx
│   │   │   ├── Input.jsx
│   │   │   └── Modal.jsx
│   │   └── shared/          # Shared components
│   │       ├── Loading.jsx
│   │       └── ErrorBoundary.jsx
│   ├── context/             # React Context providers
│   │   ├── AuthContext.jsx
│   │   └── CampaignContext.jsx
│   ├── hooks/               # Custom React hooks
│   │   ├── useAuth.js
│   │   └── useCampaign.js
│   ├── pages/               # Page components
│   │   ├── LandingPage.jsx
│   │   ├── CampaignDetails.jsx
│   │   ├── CampaignList.jsx
│   │   ├── DonationPage.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── About.jsx
│   │   ├── Contact.jsx
│   │   ├── FAQ.jsx
│   │   └── Dashboard/
│   │       ├── DonorDashboard.jsx
│   │       ├── CharityDashboard.jsx
│   │       └── AdminDashboard.jsx
│   ├── routes/              # Route configurations
│   │   ├── PrivateRoute.jsx
│   │   └── routes.jsx
│   ├── services/            # API and service functions
│   │   ├── auth.js
│   │   ├── campaigns.js
│   │   └── donations.js
│   ├── utils/               # Utility functions
│   │   ├── format.js
│   │   └── validation.js
│   ├── styles/              # Global styles
│   │   └── globals.css
│   ├── App.jsx
│   └── main.jsx
├── public/                  # Public assets
├── .env                     # Environment variables
├── .gitignore
├── package.json
├── README.md
└── vite.config.js
```

## Key Features and Components

### Authentication
- User registration and login
- Role-based access (Donor, Charity, Admin)
- Social login integration
- Password reset functionality

### Campaign Management
- Campaign creation and editing
- Campaign listing and filtering
- Campaign details with progress tracking
- Image upload and management

### Donation System
- Secure payment processing
- Multiple payment methods
- Recurring donations
- Donation history and receipts

### Dashboard Features
- Donor dashboard with donation history
- Charity dashboard with campaign management
- Admin dashboard with platform oversight

### Additional Features
- Responsive design
- Dark mode support
- Real-time updates
- Email notifications
- Analytics and reporting

## Technology Stack

- React.js
- Firebase (Authentication, Firestore)
- Tailwind CSS
- React Router
- Vite
- Payment Gateway Integration

## Getting Started

1. Clone the repository
2. Install dependencies: `npm install`
3. Set up environment variables
4. Run development server: `npm run dev`

## Contributing

Please read CONTRIBUTING.md for details on our code of conduct and the process for submitting pull requests. 