# VBC Analytics Platform

## Live Demo
You can access the live application here: [VBC Analytics Platform](http://vbc-analytics-platform-a6gjbgcjahg2h5e0.centralindia-01.azurewebsites.net/)

## Project Overview
The **VBC Analytics Platform** is a comprehensive web application designed to support **Medicare Value-Based Care (VBC)** programs. It bridges the gap between **CMS** (Centers for Medicare & Medicaid Services) and **ACOs** (Accountable Care Organizations) by providing actionable insights, data visualization, and AI-driven analytics to improve decision-making and patient care outcomes.

## Key Features

### 🔐 Role-Based Access Control
*   **CMS View:** tailored for high-level oversight of multiple ACOs.
*   **ACO View:** dedicated dashboards for individual ACOs to track their own performance metrics.

### 📊 Interactive Dashboards
*   **Performance Tracking:** Visualize Spending vs. Benchmark, Quality Scores, and Shared Savings/Losses.
*   **Risk Dashboard:** Analyze risk predictions and stratification for patient populations.
*   **ACO List:** Browse and review ACOs sorted by quality metrics.

### 🤖 AI-Powered Intelligence (Groq & Llama 3.1)
*   **VBC Advisor Chatbot:** A specialized AI assistant that answers questions about CMS regulations, quality metrics, and financial models.
*   **Automated Summaries:** Generates instant natural language summaries of complex ACO performance data.

### 📈 Predictive Modeling
*   **Cost Prediction:** Utilizes machine learning models (`vbc_cost_model.pkl`) to forecast future costs based on key inputs like Net Agreed Benchmark (N_AB) and previous savings/losses.
*   **What-If Analysis:** Interactive tools to explore how changes in variables affect financial outcomes.

### 🛠️ Technology Stack
*   **Backend:** Flask (Python) with MSSQL Database integration.
*   **Frontend:** HTML5, CSS3, JavaScript (with dynamic Chart.js visualizations).
*   **AI/ML:** Scikit-learn for cost models, Groq API (Llama 3.1-8b) for the AI assistant.
*   **Data Processing:** Pandas and NumPy.

## Login Credentials
Use the following credentials to access the platform:

| Role | Email | Password | Access Level |
|------|-------|----------|--------------|
| **CMS** | `cms@example.com` | `cms_password123` | Full Administrative Access |
| **ACO** | `aco@example.com` | `aco_password123` | Single ACO Dashboard Access |
