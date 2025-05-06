# Getting Started

## prerequisites
- Node.js (v16+) & npm (v7+)
- Git
- VS Code (or similar)
- Docker Desktop (optional for PG mode)

## installation
1. `git clone https://github.com/CSC105-2024/G16-DebtMate.git`
2. `cd G16-DebtMate`
3. `npm run setup`

## env setup
```bash
cd backend
cp .env.example .env
# edit .env (JWT_SECRET, DATABASE_URL etc)
cd ..
