# RecipeHub - Recipe Management Application

A full-stack recipe management application built with Next.js, featuring user authentication, CRUD operations, MySQL database with 6 relational tables, and image upload functionality.

## Features

✅ **User Authentication**
- Secure registration and login with JWT tokens
- Password hashing with bcrypt
- HTTP-only cookies for session management

✅ **Recipe Management (CRUD)**
- Create new recipes with ingredients and images
- View all recipes with search functionality
- Update your own recipes
- Delete your own recipes

✅ **Database Architecture**
- 6 MySQL relational tables:
  - `users` - User accounts
  - `recipes` - Recipe information
  - `categories` - Recipe categories
  - `ingredients` - Ingredient library
  - `recipe_ingredients` - Junction table linking recipes and ingredients
  - `recipe_images` - Recipe images stored as BLOB

✅ **Image Upload**
- Upload multiple images per recipe
- Images stored directly in MySQL as BLOB
- Primary image designation
- Image preview and management

✅ **Modern UI**
- Responsive design with Tailwind CSS
- Glassmorphism effects
- Smooth animations
- Dark mode support

## Prerequisites

- Node.js (v16 or higher)
- XAMPP with MySQL running
- Web browser

## Installation & Setup

### 1. Install Dependencies

\`\`\`bash
npm install
\`\`\`

### 2. Configure Environment Variables

The `.env.local` file has been created with default XAMPP settings:

\`\`\`env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=recipeapp
DB_PORT=3306

JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=7d
\`\`\`

**Important:** Change the `JWT_SECRET` to a random string in production!

### 3. Initialize Database

**Option A: Using MySQL Command Line**

\`\`\`bash
# Navigate to XAMPP MySQL bin directory (example path)
cd C:\\xampp\\mysql\\bin

# Run the initialization script
mysql -u root -p < "C:\\Users\\Hp VICTUS\\Documents\\3rd Year 2025-2026\\jonie\\recipeapp\\scripts\\init-db.sql"
\`\`\`

**Option B: Using phpMyAdmin**

1. Open phpMyAdmin (http://localhost/phpmyadmin)
2. Click on "Import" tab
3. Choose the file: `scripts/init-db.sql`
4. Click "Go"

### 4. Start the Development Server

\`\`\`bash
npm run dev
\`\`\`

The application will be available at: **http://localhost:3000**

## Database Schema

### Tables Overview

1. **users** - Stores user accounts with hashed passwords
2. **recipes** - Main recipe information (title, instructions, times, etc.)
3. **categories** - Pre-populated recipe categories (Breakfast, Lunch, Dinner, etc.)
4. **ingredients** - Ingredient library (auto-populated when creating recipes)
5. **recipe_ingredients** - Links recipes to ingredients with quantities
6. **recipe_images** - Stores recipe images as BLOB data

### User Interactions with Tables

- **Users Table**: Register, login (read/write)
- **Recipes Table**: Create, read, update, delete recipes (full CRUD)
- **Recipe_Ingredients Table**: Add/remove ingredients when creating/editing recipes
- **Recipe_Images Table**: Upload/delete images for recipes

## Usage Guide

### 1. Register an Account

1. Navigate to http://localhost:3000
2. Click "Sign Up"
3. Fill in username, email, and password
4. Click "Create Account"

### 2. Create a Recipe

1. Click "Create Recipe" in the navigation
2. Fill in recipe details:
   - Title (required)
   - Description
   - Category (required)
   - Prep/Cook time
   - Servings (required)
   - Ingredients (add multiple)
   - Instructions (required)
   - Upload images (optional)
3. Click "Create Recipe"

### 3. View Recipes

- Browse all recipes on the homepage
- Use the search bar to find specific recipes
- Click on a recipe card to view full details

### 4. Edit/Delete Your Recipes

- Open one of your recipes
- Click "Edit" to modify
- Click "Delete" to remove (with confirmation)

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user

### Recipes
- `GET /api/recipes` - List all recipes (with search)
- `POST /api/recipes` - Create recipe (auth required)
- `GET /api/recipes/[id]` - Get recipe details
- `PUT /api/recipes/[id]` - Update recipe (owner only)
- `DELETE /api/recipes/[id]` - Delete recipe (owner only)

### Categories & Ingredients
- `GET /api/categories` - List all categories
- `GET /api/ingredients` - List/search ingredients

### Images
- `POST /api/upload` - Upload recipe image (auth required)
- `GET /api/images/[id]` - Retrieve image

## Technology Stack

- **Frontend**: Next.js, React, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: MySQL (via XAMPP)
- **Authentication**: JWT, bcryptjs
- **File Upload**: Multer
- **HTTP Client**: Axios
- **Icons**: Lucide React

## Project Structure

\`\`\`
recipeapp/
├── scripts/
│   └── init-db.sql          # Database initialization
├── src/
│   ├── components/          # React components
│   │   ├── Layout.js
│   │   ├── Navbar.js
│   │   └── RecipeCard.js
│   ├── contexts/            # React contexts
│   │   └── AuthContext.js
│   ├── lib/                 # Backend utilities
│   │   ├── db.js           # Database connection
│   │   ├── auth.js         # Auth utilities
│   │   └── models/         # Database models
│   ├── middleware/          # API middleware
│   │   └── authMiddleware.js
│   ├── pages/
│   │   ├── api/            # API routes
│   │   ├── auth/           # Auth pages
│   │   ├── recipes/        # Recipe pages
│   │   └── index.js        # Homepage
│   └── styles/
│       └── globals.css     # Global styles
└── package.json
\`\`\`

## Troubleshooting

### Database Connection Issues

1. Ensure XAMPP MySQL is running
2. Check that the database `recipeapp` exists
3. Verify credentials in `.env.local`

### Port Already in Use

If port 3000 is busy:
\`\`\`bash
npm run dev -- -p 3001
\`\`\`

### Image Upload Fails

- Check file size (max 5MB)
- Ensure only image files are uploaded
- Verify you're logged in

## Security Notes

- Passwords are hashed with bcrypt (salt rounds: 10)
- JWT tokens stored in HTTP-only cookies
- SQL injection prevention via parameterized queries
- User can only edit/delete their own recipes

## License

This project is for educational purposes.
