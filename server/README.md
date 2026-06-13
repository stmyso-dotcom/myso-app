# MYSO App - Server README

Backend API built with Express.js and MongoDB for the MYSO membership platform.

## Getting Started

### Prerequisites
- Node.js 16+
- MongoDB 4.4+
- npm or yarn

### Installation

```bash
cd server
npm install
```

### Environment Variables

Create a `.env` file in the server directory:

```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/myso-app
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRE=7d
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
```

### Development

```bash
npm run dev
```

The API will be available at `http://localhost:5000`

## API Routes

### Public Routes (No Authentication Required)

#### Members Directory
- `GET /api/public/directory` - Get all public member profiles with pagination
- `GET /api/public/profile/:userId` - Get single member profile
- `GET /api/public/city/:city` - Get members by city
- `GET /api/public/department/:department` - Get members by department

### Authentication Routes
- `POST /api/auth/register` - Register new member
- `POST /api/auth/login` - Login member

### Protected Routes (Authentication Required)

#### Member Management
- `PUT /api/members/profile` - Update member profile
- `GET /api/members/profile` - Get authenticated member's profile

#### ID Card Management (Protected)
- `POST /api/idcard/generate` - Generate member ID card
- `GET /api/idcard/:cardId` - Get ID card details
- `GET /api/idcard/user/:userId` - Get user's ID cards

#### QR Code Verification (Protected)
- `POST /api/qrcode/verify` - Verify QR code
- `GET /api/qrcode/scan/:qrData` - Scan QR code

### Admin Routes (Admin Role Required)

#### Admin Dashboard
- `GET /api/admin/statistics` - Get platform statistics
- `GET /api/admin/members` - Get all members with filters
- `POST /api/admin/members/:userId/verify` - Verify member profile
- `POST /api/admin/members/:userId/reject` - Reject member profile

#### Event Management
- `POST /api/admin/events` - Create event
- `GET /api/admin/events` - List all events
- `PUT /api/admin/events/:eventId` - Update event
- `DELETE /api/admin/events/:eventId` - Delete event

## Project Structure

```
src/
├── models/          # MongoDB schemas
├── routes/          # API routes
├── middleware/      # Custom middleware
├── controllers/     # Route handlers
├── services/        # Business logic
├── types/           # TypeScript interfaces
├── utils/           # Helper functions
└── index.ts         # Server entry point
```

## Database Models

### User
- firstName, lastName
- email, password (hashed)
- phone, dateOfBirth
- role (member, admin, moderator)
- joinDate, isVerified, isActive

### MemberProfile
- userId (reference to User)
- phone, email, address
- city, state, dateOfBirth
- department, skills
- profilePhoto, bio
- socialLinks (twitter, facebook, instagram, linkedin)
- isPublicProfile, verificationStatus

### IdCard
- userId (reference to User)
- cardNumber, qrCodeData
- issueDate, expiryDate
- isActive

## Building for Production

```bash
npm run build
npm start
```

## Testing

```bash
npm test
```

## Technologies Used

- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT + bcryptjs
- **Validation**: express-validator
- **QR Code**: qrcode
- **File Upload**: multer
- **Environment**: dotenv

## Security Features

- Password hashing with bcryptjs
- JWT token-based authentication
- Request validation with express-validator
- CORS protection
- Environment variable protection

## License

MIT
