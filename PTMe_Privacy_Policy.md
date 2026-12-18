# Privacy Policy for PT Me

**Last updated:** 17 December 2026

PT Me is published by **Peak Geek Ltd**, trading as **Mettle & Mind Labs** ("we", "us", "our"), a company registered in England and Wales and based in Sheffield, United Kingdom. This policy explains what information PT Me handles, how it is protected, and the choices you control. It applies to the PT Me app for iPhone and the PT Me website at [mettleandmindlab.com/ptme.html](https://mettleandmindlab.com/ptme.html).

If you have questions about this policy or your data, contact us at **support@mettleandmindlab.com**.

---

## 1. The short version

- **Apple Health data stays private on your phone.** Connecting Apple Health / Apple Watch is completely optional. Physiology data derived from Apple Health for your Readiness score stays on your device, is cleared when you sign out, and is never sold, shared with advertisers, or sent to AI models.
- **You choose how meals are analysed.** Nutritional analysis can run privately **on-device** (so your meal descriptions never leave your iPhone), or via a **cloud LLM** when you choose to use cloud analysis.
- **Cloud backup is under your control.** Your training logs, nutrition entries, habits, and settings can be backed up securely on Microsoft Azure so your progress moves with you to a new phone — and you can export your data or delete your cloud data and account at any time.
- **No adverts, no data selling, no tracking SDKs.** PT Me does not sell your personal information and contains no third-party advertising or cross-app tracking code.

---

## 2. Who we are

PT Me is developed and operated by **Peak Geek Ltd**, trading as **Mettle & Mind Labs**, based in Sheffield, United Kingdom. For the purposes of UK GDPR and the Data Protection Act 2018, we are the **data controller** for the account and backup information you choose to store with us.

---

## 3. Information PT Me handles

| Information | Why PT Me uses it | Where it is kept |
|---|---|---|
| **Account details** (email address, display name) | To create your account, link your subscription, and enable backup and restore across devices | Secure database hosted on Microsoft Azure. We do **not** store your plain-text password. |
| **Training & habit data** (fitness level 1–12, workouts, session duration & RPE, training load, personal bests, daily habits, points, streaks, SMART goals) | To run your programmes, track workload and progress, and sync across device backups | On your device, with optional secure cloud backup on Microsoft Azure |
| **Nutrition & Kitchen data** (logged meals, macro targets, saved recipes, Kitchen ingredient list) | To track daily totals against your targets and generate Make a Meal suggestions | On your device, with optional cloud backup on Microsoft Azure |
| **Body measurements & progress photos** (optional weight, height, age, body fat, Front/Side/Back photos) | To calculate macro targets and let you review your own progress over time | Stored under your account; deleting a progress photo removes it permanently |
| **Apple Health / Apple Watch data** (optional: heart rate, resting HR, HRV, respiratory rate, blood oxygen, wrist temperature, sleep & sleep stages, active energy, workouts, body measurements) | To pre-fill Readiness check-ins, calculate your personal baseline, import watch workouts, and estimate daily energy balance | **Stays on your device** for Readiness calculations and is cleared when you sign out |
| **Meal text / label text for AI estimation** | To estimate calories, protein, carbs, fat, and fibre when you tap Analyse | **On-device** when on-device mode is selected; sent securely over HTTPS to a cloud LLM endpoint only when you choose cloud analysis |

We do **not** collect or store payment card details. Subscription billing and free trials are handled entirely by Apple through StoreKit and the App Store under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

---

## 4. Apple Health and HealthKit privacy

Connecting Apple Health is **100% optional** — every value in PT Me can be entered manually, and you can grant or revoke individual Apple Health permissions at any time in your iPhone's **Settings** app.

In strict accordance with Apple's HealthKit guidelines:

- We **never** sell, rent, or trade data obtained from Apple Health / HealthKit.
- We **never** use Apple Health data for advertising, marketing, or data-broker purposes.
- We **never** send Apple Health / HealthKit physiology data to third-party AI or LLM providers.
- Physiology data derived from Apple Health for your personal Readiness baseline stays on your iPhone and is cleared when you sign out.

---

## 5. On-device AI vs. cloud LLM nutritional analysis

PT Me gives you control over how plain-language meal logging and nutrition analysis work:

- **Private on-device analysis:** Meal descriptions are processed directly on your iPhone. Nothing is sent over the internet.
- **Cloud LLM analysis (optional):** When you choose cloud analysis, only the meal description or nutrition label text needed to estimate nutrients (plus relevant macro/kitchen context when using Make a Meal) is transmitted over an encrypted HTTPS/TLS connection to generate your estimate. We do not include your name, email address, progress photos, or Apple Health physiology data in these requests.
- **Barcode & label scanning:** Scanning a packaged barcode queries standard product nutrition data using only the barcode number. Label photos are read via on-device text recognition first.

---

## 6. Third parties we rely on

We use a small number of trusted service providers solely to operate PT Me. None of them are permitted to use your information for advertising or their own independent purposes.

| Provider | Role | What they may process |
|---|---|---|
| **Apple** | App Store distribution, StoreKit subscriptions & trials, optional Apple Health / Apple Watch integration, optional anonymous crash diagnostics (if enabled in iOS Settings) | Purchase and subscription status; anonymous crash diagnostics if opted in |
| **Microsoft Azure** | Hosts our backend services, authentication, and encrypted cloud backup/restore | Account email, display name, entitlement status, and your backed-up app data |
| **Cloud LLM provider** *(only when you select cloud nutritional analysis)* | Processes meal descriptions / Make a Meal requests to return nutrition estimates and meal ideas | Submitted meal text or ingredient/macro request only (no Apple Health data or account identity) |

We do not use third-party advertising networks, marketing trackers, or cross-app tracking SDKs in PT Me.

---

## 7. Why we process your information (UK GDPR legal basis)

Under UK GDPR and the Data Protection Act 2018, we rely on:

- **Performance of a contract** — to provide your account, subscription/trial, programmes, nutrition estimates, and cloud backup/restore.
- **Explicit consent** — for optional health, body composition, and Apple Health integrations (which you can withdraw at any time in Settings).
- **Legitimate interests** — to keep the service secure, reliable, and answer support emails you send us.

---

## 8. Data retention, export, and deletion

- We keep your account and cloud backup data only for as long as your account remains active.
- You can **export your data** (profile, health metrics, workouts, personal bests, and points) from within the app.
- You can **delete your cloud data** or **delete your entire account** directly within PT Me, or by emailing **support@mettleandmindlab.com**. Once requested, we delete your account and cloud backup within a reasonable period, except where limited records must be kept by law or for accounting/fraud-prevention purposes.
- Support emails are used solely to reply to your enquiry and deleted when no longer needed (and in any case within 24 months).

---

## 9. Our website

The PT Me website does not use cookies for tracking or advertising. Our web host (Microsoft Azure Static Web Apps) may retain standard server logs, such as IP addresses and pages visited, for security purposes for up to 30 days.

---

## 10. Your rights

Under UK data protection law, you have the right to:

- Access the personal information we hold about you;
- Correct inaccurate information;
- Request deletion of your account and cloud data;
- Restrict or object to certain processing;
- Receive a copy of your data in a portable format;
- Withdraw consent at any time where processing relies on consent.

To exercise any of these rights, email **support@mettleandmindlab.com** or use the data export and deletion controls inside PT Me. If you are unhappy with our response, you have the right to complain to the UK [Information Commissioner's Office (ICO)](https://ico.org.uk/).

---

## 11. Adults only (18+)

PT Me is designed for adults aged **18 and over**. We do not knowingly collect personal information from anyone under 18. If you believe someone under 18 has created an account, please email **support@mettleandmindlab.com** so we can delete it promptly.

---

## 12. Security and international transfers

We protect data in transit using HTTPS/TLS encryption and use industry-standard cloud security controls on Microsoft Azure. Where service providers operate infrastructure outside the UK, appropriate safeguards (such as Standard Contractual Clauses) are maintained as required under UK GDPR.

---

## 13. Changes to this policy

We may update this policy as PT Me evolves. When we do, we will update the "Last updated" date at the top of this page and highlight significant changes in the app or on the website.

---

## 14. Contact

**Email:** support@mettleandmindlab.com  
**Company:** Peak Geek Ltd, trading as Mettle & Mind Labs  
**Location:** Sheffield, United Kingdom

