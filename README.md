<div align="center">
  <h1 align="center">SmartHire</h1>
  <p align="center">
    <strong>An AI-Based Multi-Process Hiring and Recruitment Platform</strong>
  </p>
</div>

<br />

## 📖 Table of Contents
- [About the Project](#about-the-project)
  - [Motivation: Why We Created SmartHire](#motivation-why-we-created-smarthire)
  - [Existing Solutions & Our Advantages](#existing-solutions--our-advantages)
  - [Use Cases & Features](#use-cases--features)
- [Why This Tech Stack?](#why-this-tech-stack)
- [Tech Stack Overview](#tech-stack-overview)
- [Getting Started (How to Run)](#getting-started-how-to-run)
  - [Prerequisites](#prerequisites)
  - [Installation & Execution](#installation--execution)
- [Test Credentials](#test-credentials)

---

## 🎯 About the Project

### Motivation: Why We Created SmartHire
Traditional hiring pipelines are notoriously disjointed and slow. Recruiters often juggle multiple platforms: an Applicant Tracking System (ATS) to gather resumes, a separate email service to correspond with candidates, and third-party coding assessment tools to evaluate technical skills. 

**SmartHire** was created to unify these stages. By integrating a centralized recruitment pipeline with an in-browser code evaluation environment and automated communications, SmartHire significantly reduces the time-to-hire, minimizes data silos, and vastly improves both the recruiter and candidate experiences.

### Existing Solutions & Our Advantages
**Existing Solutions** (e.g., *Greenhouse*, *HackerRank*, *Workday*): 
Most modern systems either focus *only* on applicant tracking or *only* on candidate assessments, forcing companies to pay for expensive APIs to link them together.

**The SmartHire Advantage**:
1. **All-in-One Hub**: Combines resume management, email automation, and a fully functional coding environment (via `react-ace`).
2. **Cost-Effective Architecture**: Built natively to handle everything from initial screening down to final test evaluations.
3. **Automated Documentation**: Programmatically generates candidate reports and PDFs automatically without needing separate reporting software.

### Use Cases & Features
*   **For Recruiters / HR**:
    *   Monitor the complete journey of multiple applicants inside a single dashboard.
    *   Automatically send updates via the Spring Boot Mail integration.
    *   Generate and export detailed candidate assessment PDFs for team syncs.
*   **For Candidates**:
    *   Engage with a beautifully animated, responsive UI instead of clunky legacy hiring sites.
    *   Complete technical assessments utilizing a seamless embedded IDE directly in the browser.

---

## 🛠️ Why This Tech Stack?

We meticulously selected our technologies to ensure security, performance, and developer experience.

*   **Java 17 & Spring Boot (Backend)**: Chosen for its enterprise-level stability, rigorous security (Spring Security), and exceptional data management capabilities via Hibernate / Data JPA. Spring Boot's multi-threading handles complex tasks (like automated mail processing) effortlessly.
*   **React 19 & Vite (Frontend)**: React dominates modern UI development resulting in incredible component reusability. Vite ensures blazing fast Hot Module Replacement (HMR) speeds for lightning-fast builds over traditional Webpack.
*   **Tailwind CSS & Framer Motion**: Traditional CSS can lead to massive global stylesheet bloat. Tailwind provides utility-first efficiency, while Framer Motion bridges the gap of providing native-feeling application micro-animations that WOW the users.
*   **MySQL**: Given recruitment data is highly relational (Recruiters &rarr; Job Listings &rarr; Candidates &rarr; Code Assessments), a structured SQL DBMS offers significantly better data-integrity guarantees than NoSQL alternatives here.

### Tech Stack Overview

| Area | Technologies Used |
| :--- | :--- |
| **Frontend Core** | React 19, Vite, React Router DOM |
| **UI / UX** | Tailwind CSS (v4), Framer Motion, Lucide React Icons |
| **Frontend Libraries** | React-Ace (Code Editor), React-PDF/Renderer, Axios |
| **Backend Core** | Spring Boot 3.4.1, Java 17 |
| **Database & ORM** | MySQL, Spring Data JPA |
| **Security & Utils**| Spring Security Crypto, Spring Boot Mail, Jackson, Gson |

---

## 🚀 Getting Started (How to Run)

To run the application locally, you will need to open **two separate terminal windows** to run both the frontend and backend simultaneously.

### Prerequisites
- Java 17 installed
- Node.js & npm installed
- XAMPP (for MySQL Database)

### Installation & Execution

1. **Start the Database (MySQL):**
   - Open **XAMPP Control Panel** and start the **MySQL** module.

2. **Start the Backend:**
   - Open a terminal and navigate to the backend directory:
     ```bash
     cd BACKEND\SmartHire
     ```
   - Run the Spring Boot server using the Maven wrapper:
     ```bash
     .\mvnw.cmd spring-boot:run
     ```
   - *Wait until you see the `Started SmartHireApplication` log.* **Do not close this terminal.**

3. **Start the Frontend:**
   - Open a **NEW** terminal tab or window and navigate to the frontend directory:
     ```bash
     cd FRONTEND
     ```
   - Start the Vite development server:
     ```bash
     npm run dev
     ```

4. **Access the Application:**
   - **Frontend App:** [http://localhost:5173](http://localhost:5173/)
   - **Backend API:** `http://localhost:8080`

### 🔑 Test Credentials
To explore the application as an authorized user, use the following recruiter details:
- **Email:** `recruiter@smarthire.com`
- **Password:** `recruiter123`

---

## 🛑 How to Stop the Project
1. Press `Ctrl + C` in both your Frontend and Backend terminals to terminate the respective servers.
2. Open the XAMPP Control Panel and click **Stop** next to MySQL.
