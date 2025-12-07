# Better Auth with Next.js and Prisma

This project demonstrates authentication using Better Auth, Next.js App Router, and Prisma ORM with PostgreSQL, following the [Prisma guide](https://www.prisma.io/docs/guides/betterauth-nextjs).

## Features

- 🔐 Email/password authentication with Better Auth
- 🎨 Modern UI with Tailwind CSS
- 🗄️ PostgreSQL database with Prisma ORM
- 🔄 Session management
- 🛡️ Protected routes
- 📱 Responsive design

## Project Structure

```
├── app/
│   ├── api/auth/[...all]/route.ts  # Better Auth API endpoints
│   ├── sign-up/page.tsx            # User registration page
│   ├── sign-in/page.tsx            # User login page
│   ├── dashboard/page.tsx          # Protected dashboard
│   └── page.tsx                    # Home page
├── lib/
│   ├── auth.ts                     # Better Auth configuration
│   ├── auth-client.ts              # Client-side auth utilities
│   └── prisma.ts                   # Prisma client setup
├── prisma/
│   ├── schema.prisma               # Database schema with auth models
│   └── migrations/                 # Database migration files
├── prisma.config.ts                # Prisma configuration (Prisma 7)
├── .env                            # Environment variables (not in git)
└── generated/
    └── prisma/client/              # Generated Prisma Client
```

## Prerequisites

- Node.js 20+
- npm or yarn package manager
- PostgreSQL database (local or hosted) - or use Prisma Postgres for free hosting

## Setup Instructions

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd betterauth-nextjs-prisma
npm install
```

### 2. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

Then update the values in `.env`:

- Generate `BETTER_AUTH_SECRET` with: `openssl rand -base64 32`
- Set `BETTER_AUTH_URL` to your app URL (default: `http://localhost:3000`)
- Update `DATABASE_URL` with your database connection (or set it up in step 3)

### 3. Set up your database

You have two options:

#### Option A: Use Prisma Postgres (Recommended)

Run the interactive setup command:

```bash
npx prisma init --db
```

This will:

1. Create a hosted Prisma Postgres database
2. Set up your `prisma/schema.prisma` file
3. **Automatically update your `.env` file with `DATABASE_URL`**
4. Set up the `prisma.config.ts` file

Follow the prompts to:

- Select your preferred region
- Name your database (e.g., "Better Auth Project")

#### Option B: Use a local or existing PostgreSQL database

If you're using a local PostgreSQL database, update the `DATABASE_URL` in your `.env` file:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/betterauth_db?schema=public"
```

**Note:** The database configuration is managed in `prisma.config.ts` (Prisma 7), not in `schema.prisma`.

### 4. Run database migrations

Once your `DATABASE_URL` is set, create the database tables:

```bash
npx prisma migrate dev --name init
```

This will:

- Create the User, Session, Account, and Verification tables
- Automatically run `prisma generate` to create the Prisma Client

### 5. Start the development server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to see your app!

## Usage

1. **Home Page**: Navigate to the home page and click "Sign Up" or "Sign In"
2. **Sign Up**: Create a new account with name, email, and password (min 8 characters)
3. **Sign In**: Log in with your credentials
4. **Dashboard**: After authentication, you'll be redirected to the protected dashboard
5. **Sign Out**: Click the "Sign Out" button to log out

## Environment Variables

The `.env` file contains:

```env
# Better Auth
BETTER_AUTH_SECRET=<your-generated-secret>
BETTER_AUTH_URL=http://localhost:3000

# Prisma
DATABASE_URL=<your-database-url>
```

⚠️ **Important**: Never commit your `.env` file to version control!

## Database Schema

The project uses the following Better Auth models:

- **User**: Stores user information (id, name, email, emailVerified, image)
- **Session**: Manages user sessions (id, token, expiresAt, userId)
- **Account**: Handles OAuth providers and passwords (id, accountId, providerId, userId)
- **Verification**: Email verification tokens (id, identifier, value, expiresAt)

## Development Tools

### View your database

Open Prisma Studio to view and edit your database:

```bash
npx prisma studio
```

This opens a web interface at [http://localhost:5555](http://localhost:5555).

### Reset your database

To reset the database (⚠️ deletes all data):

```bash
npx prisma migrate reset
```

## Troubleshooting

### Database connection errors

If you see database connection errors:

1. Verify your `DATABASE_URL` is correct in `.env`
2. Ensure your PostgreSQL server is running (if using local database)
3. Check that the database exists and is accessible
4. Verify network connectivity to the database
5. For Prisma Postgres, ensure the connection string from `npx prisma init --db` is properly set

### Table does not exist errors

If you see "table does not exist" errors:

```bash
npx prisma migrate dev --name init
```

This will create all necessary tables in your database.

### TypeScript errors

If you see import errors for `@/generated/prisma/client`:

```bash
npx prisma generate
```

### Migration issues

Check migration status:

```bash
npx prisma migrate status
```

If migrations are out of sync, you can reset (⚠️ deletes all data):

```bash
npx prisma migrate reset
```

## Next Steps

- Add social login (Google, GitHub, etc.)
- Implement email verification
- Add password reset functionality
- Customize the UI/UX
- Deploy to Vercel
- Add user profile management

## Resources

- [Better Auth Documentation](https://www.better-auth.com/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Next.js App Router](https://nextjs.org/docs/app)
- [Original Guide](https://www.prisma.io/docs/guides/betterauth-nextjs)

## License

MIT
