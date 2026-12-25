---
title: Privacy Policy — At A Glance+: Smart Widget
permalink: /at-a-glance-plus/privacy-policy
---

# Privacy Policy — At A Glance+: Smart Widget

**Effective Date:** December 25, 2026  
**Package Name:** `com.ataglanceplus.widget`

At A Glance+: Smart Widget is a **100% free, non-commercial** Android home screen and lock screen widget app. It contains **no advertisements, no analytics SDKs, no user accounts, and no tracking**.

---

## Summary

- **Developer Data Collection:** None. The developer does not operate any backend servers and never receives, stores, sells, or shares your personal data.
- **Weather Requests (Open-Meteo):** If you grant optional approximate location permission, your device sends your approximate coordinates (latitude/longitude) directly over HTTPS to [Open-Meteo](https://open-meteo.com/) to fetch local weather conditions, precipitation alerts, and tomorrow's forecast.
- **On-Device Only Processing:** Calendar events, Bluetooth audio device status, and Notification Access (active timers, rideshare/delivery updates, flashlight state) are processed **strictly on your device** and never leave your phone.

---

## Permissions & How Data Is Used

All permissions below are **optional**. You can use the widget with any subset of permissions enabled and revoke any permission at any time in Android Settings.

### 1. Approximate Location (`ACCESS_COARSE_LOCATION`)
- **Purpose:** Displays local current temperature, weather condition icon, severe weather/rain alerts, and tomorrow's forecast on your widget.
- **Transmission:** Your device's approximate latitude and longitude are sent directly over HTTPS to the public [Open-Meteo Forecast API](https://open-meteo.com/). No personal identifiers, device IDs, or account details are attached.
- **Storage:** Your most recent approximate coordinates and weather snapshot are cached locally on-device so the widget loads instantly between periodic refreshes. If permission is denied, a default fallback location is used.

### 2. Calendar (`READ_CALENDAR`)
- **Purpose:** Displays upcoming meetings and flight information (flight number, gate, boarding countdown) starting soon.
- **Processing:** Read strictly on-device. Calendar data is never transmitted off your device or shared with any third party.

### 3. Nearby Devices / Bluetooth (`BLUETOOTH_CONNECT`)
- **Purpose:** Displays the name and battery percentage of connected Bluetooth audio devices (earbuds and headphones).
- **Processing:** Read strictly on-device. Bluetooth device information never leaves your device.

### 4. Notification Access (`BIND_NOTIFICATION_LISTENER_SERVICE`)
- **Purpose:** Displays live widget updates for active Clock timers, rideshare and delivery status updates (such as Uber, Lyft, DoorDash, Uber Eats, Instacart, Grubhub, Amazon, UPS, FedEx, and USPS), and a flashlight-on reminder.
- **Processing:** Active notifications are inspected strictly on-device in memory and an ephemeral local cache (`pixel_essentials_live_context`) that automatically expires stale entries and is **excluded from Android cloud backups and device transfers**. Notification contents are never logged externally, transmitted, or shared.

---

## Third-Party Services

The only external network service contacted by the app is:
- **Open-Meteo** ([https://open-meteo.com/](https://open-meteo.com/)) — used solely to retrieve weather forecast data using approximate coordinates. Please refer to Open-Meteo's privacy terms for information on how they handle API requests.

The app does not include advertising networks, crash-reporting trackers, or third-party analytics SDKs.

---

## Data Retention & Deletion

- **Widget Settings:** Your preferences (temperature unit, feature toggles, text contrast, and default weather app) are stored locally on your device and may be backed up by Android Auto Backup if enabled on your device.
- **Ephemeral Live Context:** Temporary timer, rideshare/delivery, Bluetooth, and flashlight states are stored only on-device and are excluded from backups.
- **Deletion:** You can clear all app data at any time via **Android Settings → Apps → At A Glance+: Smart Widget → Storage → Clear data**, or by uninstalling the app.

---

## Children's Privacy

This app does not knowingly collect personal information from anyone, including children under the age of 13.

---

## Changes to This Privacy Policy

If this policy is updated, the revised version will be posted at this URL with an updated effective date.

---

## Contact

If you have any questions about this Privacy Policy, please contact:  
**Email:** [zahidrangwala3@gmail.com](mailto:zahidrangwala3@gmail.com)
