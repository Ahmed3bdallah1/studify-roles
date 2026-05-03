# Studify — Support (README)

This file is **project documentation** for how users, partners, and developers can get **help** with **Studify** (Android: `com.qeema.studify`).  
Replace all `[placeholders]` with your real channels before publishing or linking from stores.

---

## 1. Product

| Item | Value |
|------|--------|
| **Name** | Studify |
---

## 2. End-user support (customers)

### 2.1 Recommended contact channels

| Channel | Detail |
|---------|--------|
| **Email** | *[support@yourdomain.com]* |
| **Phone / WhatsApp** | *[+country code number]* |
| **Hours** | *[e.g. Sun–Thu, 09:00–17:00 Asia/Riyadh]* |
| **Language** | *[e.g. Arabic & English]* |

### 2.2 In-app & backend

- The app may load **policies and informational content** from your API (see settings / policy flows).
- Your API defines a **contacts** route used for website/support-style content: `ApiPath.support` → `website/contacts` (relative to your API base URL). Ensure that endpoint returns **accurate contact data** if the app or web clients rely on it.

### 2.3 What to include when contacting support

Ask users to provide:

- **Studify version** (Settings / About, or Play Store version).
- **Device model** and **Android version**.
- **Account role** (e.g. student, doctor, institute) — without sending passwords.
- **Steps to reproduce** and **screenshots** for bugs.
- **Order / print / cart IDs** if the issue is transactional (only if your team can look them up).

---

## 3. Common topics (FAQ — edit to match your product)

- **Login / OTP** — phone format, country code, resend limits.
- **Cart & orders** — payment methods you actually support; institute / wholesale flows if applicable.
- **Print & uploads** — allowed file types and size limits (align with in-app copy).
- **Notifications** — how to enable FCM / system notification settings.
- **Account deletion** — link to policy and actual process (in-app + backend).

---

## 4. Developers & integrators

### 4.1 Building the app

- See the main **[README](../README.md)** (repository root) for Flutter version, `flutter pub get`, and run instructions.

### 4.2 Configuration

- **API base URL** and environment-specific values (staging vs production).
- **Firebase** — `google-services.json` / `GoogleService-Info.plist` per flavor; do not commit secrets to public repos.

### 4.3 Release & signing

- Android **release** signing: `android/key.properties` + keystore (local only; not for public Git).
- **Privacy & compliance** — see **[PRIVACY_POLICY_README](./PRIVACY_POLICY_README.md)**.

---

## 5. Bug reports & feature requests

| Type | Where |
|------|--------|
| **Public issues** | *[GitHub Issues URL]* |
| **Private / security-sensitive** | *[security@yourdomain.com]* — do **not** open public issues for tokens or keys |

Include: minimal reproduction, logs (with secrets redacted), expected vs actual behavior.

---

## 6. Security disclosure

If you discover a vulnerability:

1. Email **[security@yourdomain.com]** with details (or your published security.txt program).
2. Do **not** exploit or publicly disclose until the team has had a reasonable time to respond.

---

## 7. Status & maintenance

| Item | Link / note |
|------|----------------|
| **Uptime / incidents** | *[status page URL or “N/A”]* |
| **Planned maintenance** | *[how you announce — email, in-app, social]* |

---

## 8. Related documents

- **[PRIVACY_POLICY_README](./PRIVACY_POLICY_README.md)** — privacy & terms template and checklist.

---

**Last updated (template):** *[YYYY-MM-DD]*
