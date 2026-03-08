# Setup Instructions

To set up the project, please follow these steps:

1. **Start the services using Docker:**  
   Run the following command in your terminal:
   ```bash
   docker compose up
   ```

2. **Install dependencies:**  
   Navigate to the project root and run:
   ```bash
   pnpm install
   ```

3. **Run database migrations:**  
   Execute the following command to migrate the database:
   ```bash
   prisma migrate
   ```

4. **Seed the database:**  
   Run this command to seed the database:
   ```bash
   prisma seed
   ```

5. **Run the development server:**  
   For the API and web client, run:
   ```bash
   pnpm run dev
   ```

Make sure to configure your environment files located in `apps/api` and `apps/web` for proper setup.