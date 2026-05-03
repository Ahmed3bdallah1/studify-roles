# Studify — Privacy Policy & Terms (README)

This document is a **project-level summary and template** for **Studify** (Android package: `com.qeema.studify`). It is meant for **store listings**, **GitHub documentation**, and **stakeholder review**.  
**It does not replace** a jurisdiction-specific privacy policy or terms of service prepared by qualified counsel.

---

## How this relates to the app

- This README describes **typical categories of data and services** used by a Flutter app like Studify (auth, Firebase, APIs, device permissions). **Update** the placeholders and bullets to match your **actual** backend, analytics, and third-party processors.

---

## 1. Who we are

| Field | Value |
|--------|--------|
| **Product** | Studify |
| **Controller / legal entity** | *[COMPANY_LEGAL_NAME — add]* |
| **Contact (privacy)** | *[qeemamobile@gmail.com]* |
| **General support** | *[qeematech@gmail.com]* |

---

## 2. What data we may collect

Depending on features you enable and user actions, Studify may process:

### 2.1 Account & profile

- Phone number, name, email, profile image, role (e.g. student / doctor / institute), and related identifiers returned by your **authentication API**.
- Session tokens (e.g. access and refresh tokens) stored on the device for signed-in use.

### 2.2 App usage & diagnostics

- **Firebase** (or similar) services you configure, such as **Analytics**, **Crashlytics**, and **Cloud Messaging (FCM)** for push notifications — subject to your Firebase project settings and user consent where required.
- Device and technical data commonly collected by mobile SDKs (e.g. OS version, app version, crash logs).

### 2.3 Content users provide

- Materials, uploads, cart / order data, chat or support messages, and other content users submit through the app to your **APIs**.

### 2.4 Permissions (when requested by the OS)

Examples your stack may use (list only what you **actually** request in manifests / runtime):

- **Internet** — API calls.
- **Storage / photos / files** — picking or saving documents and images.
- **Camera** — if used for capture.
- **Biometrics** — if used for optional local login (e.g. `local_auth`).
- **Notifications** — push delivery.

---

## 3. Why we process data (purposes)

- Provide and improve Studify (accounts, orders, printing, supplies, institute flows, etc.).
- Authenticate users and secure sessions.
- Operate, monitor, and fix crashes; understand aggregate usage where analytics are enabled.
- Send transactional or service messages (including push where enabled and permitted).
- Comply with law and respond to lawful requests.

---

## 4. Legal bases (if you serve EEA / UK users)

Where GDPR-style rules apply, you typically rely on one or more of: **contract**, **legitimate interests**, **consent**, or **legal obligation**. Map each processing activity to a basis with your counsel.

---

## 5. Sharing & subprocessors

Data may be shared with:

- **Your backend** (API host under your control).
- **Google Firebase** and related Google services, as configured in your project.
- **Payment or logistics providers** if you integrate them (describe each).
- **Authorities** when required by law.

Maintain a **subprocessor list** and update it when vendors change.

---

## 6. Retention

Define how long you keep account data, logs, orders, and user-generated content. Delete or anonymize when no longer needed unless a longer period is required by law or dispute resolution.

---

## 7. Security

Describe measures at a high level (TLS for API traffic, token handling, access controls, Firebase security rules). Avoid claiming “absolute security.”

---

## 8. User rights

Depending on region, users may have rights to **access**, **correct**, **delete**, **export**, **restrict**, or **object** to certain processing, and to **withdraw consent** where processing is consent-based. Explain how they can exercise rights (e.g. in-app settings, email, or account deletion flow).

---

## 9. Children’s privacy

If Studify is not directed at children under a statutory age, state that clearly. If it is, describe parental consent and COPPA/GDPR-Kids considerations with counsel.

---

## 10. International transfers

If servers or subprocessors are outside the user’s country, describe safeguards (e.g. SCCs, adequacy decisions) with counsel.

---

## 11. Changes to this policy

Explain how you will notify users of material changes (in-app notice, email, updated “last updated” date on the server-rendered policy).

---

## 12. Terms of use (summary pointer)

Host full **Terms of Use / Terms of Service** in the same way as privacy content (e.g. separate API endpoint or section). Cover at least:

- Acceptable use, account eligibility, prohibited conduct.
- Intellectual property, user content license to operate the service.
- Disclaimers, limitation of liability, indemnity (as allowed by law).
- Governing law and dispute resolution.

---

## 13. Related documents

- **[SUPPORT_README](./SUPPORT_README.md)** — support channels, FAQ pointers, and developer notes.

---

## 14. Checklist before publishing

- [ ] Replace all `[placeholders]` and bracketed notes with real legal entity and contact details.
- [ ] Align bullets with **actual** permissions, SDKs, and APIs in `AndroidManifest.xml`, iOS `Info.plist`, and `pubspec.yaml` / native code.
- [ ] Ensure the **in-app HTML policy** from the backend matches store submissions and this README (or clearly state precedence).
- [ ] Add **last updated** date and version in the server policy.
- [ ] Have qualified counsel review for your target countries.

---

**Last updated (template):** *[YYYY-MM-DD]*
