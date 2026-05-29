# Environment Variables Template

Create a `.env.local` file in the root directory with the following variables:

```bash
# ============================================================
# Next.js Configuration
# ============================================================
NEXT_PUBLIC_APP_NAME=Klas
NEXT_PUBLIC_APP_URL=http://localhost:3000
NODE_ENV=development

# ============================================================
# Supabase Configuration
# ============================================================
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here
SUPABASE_ADMIN_API_KEY=your_admin_api_key_here

# ============================================================
# Database Configuration
# ============================================================
DATABASE_URL=postgresql://user:password@localhost:5432/klas_db
DIRECT_URL=postgresql://user:password@localhost:5432/klas_db

# ============================================================
# JWT Configuration
# ============================================================
JWT_SECRET=your_jwt_secret_key_here_at_least_32_characters
JWT_EXPIRATION=24h
REFRESH_TOKEN_EXPIRATION=7d

# ============================================================
# Email Configuration (SMTP)
# ============================================================
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password_here
SMTP_FROM_EMAIL=noreply@klas.app
SMTP_FROM_NAME=Klas

# ============================================================
# Authentication Configuration
# ============================================================
NEXT_PUBLIC_AUTH_PROVIDER=supabase
AUTH_URL=http://localhost:3000
AUTH_REDIRECT_URL=http://localhost:3000/auth/callback

# ============================================================
# API Configuration
# ============================================================
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/api
API_TIMEOUT=30000

# ============================================================
# File Upload Configuration
# ============================================================
NEXT_PUBLIC_MAX_FILE_SIZE=10485760
UPLOAD_DIRECTORY=./public/uploads
ALLOWED_FILE_TYPES=pdf,doc,docx,jpg,jpeg,png,xlsx,csv

# ============================================================
# Analytics & Monitoring
# ============================================================
NEXT_PUBLIC_ANALYTICS_ID=your_analytics_id_here
SENTRY_DSN=your_sentry_dsn_here

# ============================================================
# Feature Flags
# ============================================================
NEXT_PUBLIC_ENABLE_MFA=false
NEXT_PUBLIC_ENABLE_SOCIAL_AUTH=false
NEXT_PUBLIC_MAINTENANCE_MODE=false

# ============================================================
# Application Configuration
# ============================================================
SESSION_TIMEOUT=3600000
MAX_LOGIN_ATTEMPTS=5
LOCK_TIME=900000
PASSWORD_MIN_LENGTH=8
PASSWORD_REQUIRE_UPPERCASE=true
PASSWORD_REQUIRE_NUMBERS=true
PASSWORD_REQUIRE_SPECIAL_CHARS=false

# ============================================================
# Rate Limiting
# ============================================================
RATE_LIMIT_ENABLED=true
RATE_LIMIT_WINDOW=60
RATE_LIMIT_MAX_REQUESTS=100

# ============================================================
# Logging
# ============================================================
LOG_LEVEL=info
LOG_FORMAT=json
LOG_TO_FILE=true
LOG_FILE_PATH=./logs
```

## Development Setup

For local development, you can use:

```bash
# Copy template
cp .env.local.example .env.local

# Update with your local values
nano .env.local
```

## Production Deployment

For production, ensure:
- All secrets are stored in secure environment variable management (e.g., GitHub Secrets, Vercel Environment Variables)
- Use strong, unique values for JWT_SECRET
- Enable all security features (MFA, HTTPS, etc.)
- Use proper SSL certificates
- Implement rate limiting
- Enable audit logging
