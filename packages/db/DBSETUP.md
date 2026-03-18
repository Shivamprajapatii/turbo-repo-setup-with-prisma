
## Start Database Locally
    > pnpm init 
    > npx tsc --inti
    > pnpm intsall prisma
    > pnpm prisma init

    > docker run -d --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=mysecret -e POSTGRES_DB=todoapp postgres    
    - Update .env value also (DATABASE_URL=postgresql://postgres:mysecret@localhost:5432/todoapp)  
    - change the schema.prisma as i did no output need
    
    > pnpm prisma migrate dev
    > pnpm i @prisma/client
    > pnpm prisma generate
-   Add type module in package.json 
    
    Now import psimaClient and Export it in variable these all logic would be inside index.ts

## Verify DB and Tables 
    > pnpm prisma studio    

# -------------------------------------------------------------------------
