# Sleep-cycle-based-Smart-Alarm
The feeling of frustration or grogginess, even after a long sleep, happens because it's not about the total time you sleep, but when you wake up.
# 😴 Sleep Cycle-Based Smart Alarm

**Status:** In Development | **Target Platform:** Android

A Smart Alarm application designed to wake the user during the optimal moment of their sleep cycle (Light Sleep) to eliminate morning grogginess and enhance alertness.

---

## 💡 The Problem with Conventional Alarms (The Science Explained)

Have you ever felt miserable after 7-8 hours of sleep, yet fresh after only 5-6? This happens because **it's not about the total time you sleep, but *when* you wake up.**

We conceptualize sleep as a journey on a **Sleep Train** with cycles of approximately **90 minutes**.

### Why Conventional Alarms Fail: Sleep Inertia

| Sleep Stage (Train Section) | Feeling Upon Waking | Reason |
| :--- | :--- | :--- |
| **Light Sleep (N1/N2)** | **Fresh & Ready!** | This is the natural "station" where waking is easy. |
| **Deep Sleep (N3)** | **Groggy & Frustrated!** | This is the "deepest tunnel." Waking here causes **sleep inertia** (confusion and heaviness). |

A regular alarm stops the train at a **fixed time** (e.g., 7:00 AM), risking jolting the user awake in the Deep Sleep Tunnel.

---

## ✅ The Smart Alarm Solution: The Conductor

Our application acts as a **Smart Conductor** for the Sleep Train, following two simple rules to guarantee an optimal wake-up:

### Rule 1: Minimum Rest (The Mandatory Stop)
The conductor first ensures the train has completed enough trips—the user must achieve a minimum of **5 to 7 hours of total sleep** before the smart wake process begins.

### Rule 2: Finding the Best Exit (The Light Sleep Window)
1.  We set a **"Smart Window"** (e.g., 30 minutes) before the absolute target alarm time (e.g., between 6:30 AM and 7:00 AM).
2.  During this window, the conductor (our app) continuously monitors sleep data from the smartwatch, searching for the **Light Sleep Station**.
3.  The moment the data confirms **Light Sleep**, the alarm gently sounds.

**The Result:** You wake up naturally, potentially a few minutes early, because we chose the optimal transition moment for your body, ensuring you feel alert and ready.

---

## 🛠 Technology & Architecture

The system is built on a backend service that continuously polls sleep data from the Google Fit API.

### A. System Components

| Component | Purpose & Requirement | Details |
| :--- | :--- | :--- |
| **1. Smartwatch / Data Source** | Must accurately report sleep stages (Light, Deep, REM) to the Google Fit platform. | Requires integration with Google Fit's data writing APIs (`com.google.sleep.segment`). |
| **2. Mobile Application (Client)** | Handles user authentication, alarm triggering, and runs in the background. | **Required Platform:** Android (due to Google Fit/Health Connect reliance). |
| **3. Google Fit API Access** | Grants permission to read granular sleep segment data. | Requires Google API Console registration and OAuth scope: `https://www.googleapis.com/auth/fitness.sleep.read` (requires Google verification). |
| **4. Cloud/Backend Service** | Stores settings, performs complex sleep logic, and manages continuous polling for reliability. | Recommended service (e.g., Python/Node.js on AWS/GCP/Azure) to run logic 24/7. |
| **5. Database** | Stores user-specific settings (wake time, minimum sleep hours) and historical data. | Technologies like Firestore, PostgreSQL, or NoSQL are suitable. |

### B. Core Logic Implementation

The backend performs three sequential checks within the Smart Window:

| Check | Description | Logic Implementation |
| :--- | :--- | :--- |
| **1. Minimum Sleep Check** | Ensure minimum sleep hours (e.g., 5-7 hours) have elapsed since sleep start. | `TotalElapsedTime >= MinimumHours` |
| **2. Wake Window Definition** | Verify current time (`now`) is within the defined 30-minute window (e.g., 6:30 AM - 7:00 AM). | `WindowStartTime <= now <= AbsoluteAlarmTime` |
| **3. Light Sleep Detection** | Check the latest sleep segments for a Light Sleep stage. | Look for Google Fit data where `intVal` is **`4`** (Light Sleep). **If all three conditions are met, trigger the alarm.** |

---

## ⚙️ Implementation Steps (The Technical Guide)

### Step 1: Smartwatch Data Integration
Ensure the company smartwatch uses the **SessionsClient** or **REST API (`activityType=72`)** to correctly write sleep stage data using the `com.google.sleep.segment` data type to Google Fit.

### Step 2: API & Platform Setup
1.  **Google API Console:** Create a new project and enable the **Fitness API**.
2.  **OAuth Consent:** Configure your consent screen, requesting the **Restricted Scope**: `https://www.googleapis.com/auth/fitness.sleep.read`.
3.  **User Authentication:** Implement the OAuth flow in the mobile app to link the user's Google Fit data to your application.

### Step 3: Backend Design and Continuous Polling
1.  **Scheduler:** Set up a scheduled job (e.g., cron job or Cloud Function) to **poll the Google Fit REST API** every 5-10 minutes during the user's wake-up window.
2.  **Data Retrieval:** The job calls the Google Fit REST API's `Sessions` endpoint, querying for the most recent sleep segments.

### Step 4: Data Parsing and Logic Engine
The backend parses the JSON response, specifically looking for:
```json
{
  // ...
  "dataTypeName": "com.google.sleep.segment",
  "value": [
    {
      "intVal": 4, // 4 = Light Sleep is the trigger
      // ...
    }
  ]
}
