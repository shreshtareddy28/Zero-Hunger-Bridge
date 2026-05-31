# Zero-Hunger-Bridge

A comprehensive solution to bridge the gap between food waste and food insecurity.

## Overview

Zero-Hunger-Bridge is a platform designed to connect surplus food from restaurants, grocery stores, and other food businesses with individuals and communities in need. Our mission is to reduce food waste while simultaneously addressing hunger and food insecurity.

## Features

- **Food Listing**: Businesses can easily list available surplus food with descriptions, quantities, and pickup times
- **Matching Algorithm**: Intelligent system to match food supplies with nearby organizations and individuals
- **Real-time Notifications**: Users receive instant updates about available food near them
- **User-Friendly Dashboard**: Intuitive interface for managing donations and requests
- **Community Impact Tracking**: View the impact of contributions to the community

## Tech Stack

### Frontend
- **Framework**: React + Vite
- **Build Tool**: Vite for fast development and optimized production builds
- **Styling**: Modern CSS/styling solutions
- **State Management**: React hooks and context API

### Backend
- JavaScript-based backend

## Project Structure

```
Zero-Hunger-Bridge/
├── frontend/          # React + Vite frontend application
├── backend/           # Backend API server
├── README.md          # Project documentation
└── ...
```

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a frontend env file if you need a remote API URL:
   ```bash
   copy .env.example .env
   ```

4. Update `.env` with your backend URLs if the frontend and backend are deployed separately:
   - `VITE_API_URL=https://your-backend-host.com/api`
   - `VITE_SOCKET_URL=https://your-backend-host.com`

5. Start the development server:
   ```bash
   npm run dev
   ```

6. Open your browser and navigate to `http://localhost:5173`

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Copy the example environment file:
   ```bash
   copy .env.example .env
   ```

3. Update `.env` with your deployment values:
   - `MONGO_URI` should point to your remote MongoDB Atlas or cloud-hosted database
   - `JWT_SECRET` should be a strong secret
   - `CLIENT_URL` should be the deployed frontend URL
   - `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET` should be set if you want image uploads stored in Cloudinary

4. Install backend dependencies:
   ```bash
   npm install
   ```

5. Start the backend server:
   ```bash
   npm run dev
   ```

6. Validate backend health:
   - `http://localhost:5000/api/health`

## Development

### Available Scripts

#### Frontend
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint checks

## Contributing

We welcome contributions! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Contact & Support

For questions or support, please open an issue on the GitHub repository.

---

**Together, we can bridge the gap between surplus and need. Zero-Hunger-Bridge: Reducing waste, ending hunger.**
