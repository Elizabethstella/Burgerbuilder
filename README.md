## Burger Builder Platform
A custom burger builder platform tailored for the Angolan market. Build your burger, place orders, earn loyalty points, and share your creations.

## Features
Build your burger – Select ingredients by category (Bread, Meat, Cheese, Sauces, Vegetables, Extras)

Real-time preview – See your burger come together as you add ingredients

Reorder ingredients – Drag or click to rearrange layers (bread stays fixed)

Loyalty points – Earn 1 point per 1,000 Kz spent

Order history – View all your past orders

Save favorites – Save and reuse your favorite recipes

Share – Share your burger on social media

AI-generated images – Realistic ingredient images (optional)

##Tech Stack
Frontend-Backend-Database
Next.js 16, Next.js API Routes,	SQLite (Prisma) JWT Auth
TailwindCSS 4	TypeScript	PostgreSQL/MySQL ready	bcrypt
Lucide Icons	OpenAI API		html2canvas

##Quick Start
bash
# Clone the repo
git clone https://github.com/yourusername/burger-builder-platform.git
cd burger-builder-platform

# Install dependencies

npm install

# Setup environment

cp .env.example .env.local
# Add your DATABASE_URL and JWT_SECRET

# Setup database

npx prisma generate
npx prisma db push
npx prisma db seed

# (Optional) Generate AI ingredient images

npm run generate-images

# Start development server
npm run dev -- --webpack# Burgerbuilder
An online burger ordering platform, where customer can build their desired burger in real-time. 
