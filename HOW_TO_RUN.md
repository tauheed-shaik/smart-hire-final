# How to Run SmartHire Project

Follow these steps exactly in order whenever you want to work on or test your project. You will need to open **two separate terminal windows** (or tabs) to run both the frontend and backend simultaneously.

---

### Step 1: Start the Database (MySQL)
Before running anything, your backend needs the database to be online.
1. Open your **XAMPP Control Panel**.
2. Click **Start** next to the **MySQL** module.
3. Keep the XAMPP Control Panel running in the background.

---

### Step 2: Start the Backend (Spring Boot API)
This will boot up the server engine that handles your database and routes.
1. Open up a terminal (or command prompt).
2. Navigate to the backend directory:
   ```bash
   cd BACKEND\SmartHire
   ```
3. Run the Spring Boot server using the provided Maven wrapper:
   ```bash
   .\mvnw.cmd spring-boot:run
   ```
4. *Wait until you see `Started SmartHireApplication in X seconds` in the terminal logs before moving to the next step.* **Do not close this terminal.**

---

### Step 3: Start the Frontend (Vite/React)
This will boot up the actual visual interface of your web application.
1. Open a **NEW** terminal tab or window.
2. Navigate to the frontend directory:
   ```bash
   cd FRONTEND
   ```
3. Run the Vite development server:
   ```bash
   npm run dev
   ```
4. **Do not close this terminal.**

---

### Step 4: Access the Application
Everything is now running! 
- **Website:** Open your browser and go to: [http://localhost:5173](http://localhost:5173/)
- **Backend API:** (Running secretly in the background) on port `8080`

**Test Account Details:**
- **Email:** `recruiter@smarthire.com`
- **Password:** `recruiter123`

---

### How to Stop the Project
When you are done for the day:
1. Click into your Frontend terminal and carefully press `Ctrl + C`, then press `Y` to terminate.
2. Click into your Backend terminal and press `Ctrl + C`, then press `Y` to terminate.
3. Open XAMPP Control Panel and click **Stop** next to MySQL.
