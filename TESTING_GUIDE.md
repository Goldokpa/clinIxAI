# ClinixAI Testing Guide

This guide explains how to verify the functionality of the ClinixAI application, including the UI flows and backend integration.

## 🧪 Automated Testing

We have created a comprehensive integration test suite that verifies the critical user flows without needing a physical device.

### Running the Tests

Open a terminal in the `clinix_app` directory and run:

```bash
cd clinix_app
flutter test test/integration_flow_test.dart
```

### What is Tested?

1.  **Authentication UI**: Verifies the login screen renders correctly and the OTP flow works.
2.  **Symptom Input**: Verifies that symptoms can be added to the list and the UI updates accordingly.
3.  **Triage Results**: Verifies that the results screen correctly displays high-urgency alerts (Level 2) based on the data model.
4.  **Service Layer**: Verifies that the API service correctly handles responses (mocked).

## 📱 Manual Testing Guide

If you are running the app on a device or emulator, follow these steps to verify each feature.

### 1. Authentication

*   **Launch App**: You should see the Login screen.
*   **Phone Entry**: Enter a valid phone number (e.g., `712345678`).
*   **OTP**: Click "Send OTP". Wait for the simulation (2 seconds).
*   **Verify**: Enter any 6-digit code (e.g., `123456`).
*   **Success**: You should be redirected to the Home Screen.

### 2. Home Dashboard

*   **Header**: Check that "Welcome back" is displayed.
*   **Network Status**: Look for the wifi icon in the top right.
    *   Green: Online & API reachable.
    *   Orange: Offline mode.
*   **Quick Actions**: Verify all 4 buttons are clickable.

### 3. Symptom Assessment (Main Feature)

*   **Start**: Tap "New Triage" or "Start Triage".
*   **Input**:
    *   Type "Severe headache and fever".
    *   Set severity slider to 8/10.
    *   Select "Head" as location.
    *   Tap "Add Symptom".
*   **Quick Select**: Tap "Nausea" chip to add it quickly.
*   **Vital Signs**: Add a temperature of "39.5".
*   **Analyze**: Tap "Analyze Symptoms".

### 4. Triage Results

*   **Urgency**: Verify you see a colored card (likely Orange/Red for severe symptoms).
*   **Analysis**: Read the AI assessment text.
*   **Actions**: Check that "Call Emergency Services" appears if urgency is high.
*   **Details**: Expand "Possible Conditions" to see probabilities.

### 5. Offline Mode (Simulation)

*   **Disable Internet**: Turn off wifi/data on your device.
*   **Status**: The app top bar icon should turn orange.
*   **Triage**: Try running a triage. It should use the local Cactus/LLM model (if downloaded) or show a fallback message.
*   **Sync**: When internet is restored, tap "Sync Data" on the home screen.

## 🛠️ Troubleshooting

*   **API Connection Error**: Ensure the backend is running (`docker-compose up`) and your device is on the same network.
*   **Local AI Not Loading**: The first time you run local triage, it needs to download the model (~1GB). Ensure you have good wifi and keep the app open.

