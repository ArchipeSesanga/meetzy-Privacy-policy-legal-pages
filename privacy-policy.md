# Privacy Policy — Meetzy

**Effective date:** _[YYYY-MM-DD — fill in before publishing]_

This Privacy Policy describes what data Meetzy ("Meetzy", "we", "us") collects
when you use the Meetzy mobile application, why we collect it, who we share it
with, and the choices you have. Meetzy is operated by _[Your legal name or
company — fill in before publishing]_.

If you have questions about this policy or want to exercise any of the rights
described below, contact us at **_[contact@example.com — fill in before
publishing]_**.

---

## 1. What we collect

We only collect the data we need to run the app.

### 1.1 Account data (Firebase Authentication)

When you create an account we collect:

- Your **email address** (for email/password sign-in), or
- Your **Google account identifier, name, email, and profile picture URL** (if
  you sign in with Google Sign-In).

This is handled by Google Firebase Authentication. We do not store your password
ourselves — Firebase does.

### 1.2 Profile data (Cloud Firestore — `users` collection)

When you complete your profile we store:

- Display name
- Email address
- Phone number (and a normalized digits-only copy used for search)
- Account type (Personal or Business)
- Profile photo URL (if any)
- Account creation timestamp

### 1.3 Schedule and meeting data (Cloud Firestore — `schedules` and `meetings` collections)

When you create or accept a schedule or meeting we store:

- Title, location, optional note
- Start and end times
- Participants (your user ID and the other party's user ID)
- Sender and recipient names and avatar URLs at the time the request was sent
- Status (pending, approved, declined)
- Reminder preference (minutes before)
- Creation timestamp

### 1.4 Device contacts (read-and-write)

If you grant the Contacts permission, Meetzy reads the contacts on your device
to populate your Friends list inside the app, and can create, edit, or delete
contacts in your device address book when you use the Friends create/edit/
delete actions.

**Your device contacts are not uploaded to our servers.** They are only used
on-device to render the Friends UI.

### 1.5 Notifications

Meetzy uses on-device scheduled notifications (via Android's notification
system) to remind you about upcoming meetings. We do not send push
notifications from a server, and we do not collect or store any notification
tokens.

### 1.6 Future Storage uploads

The app's Firebase Storage integration is currently inactive but the
infrastructure is in place. If you upload a profile photo in a future version,
the image file would be stored in Firebase Cloud Storage under a path scoped
to your user ID and deleted when you delete your account.

### 1.7 Information collected automatically by Firebase

Google Firebase services log standard technical metadata for security and
service reliability — for example, IP addresses, device type, and API request
counts. We do not enable Firebase Analytics, Crashlytics, or Performance
Monitoring at this time.

---

## 2. How we use your data

| Data | Purpose |
|---|---|
| Email / Google identifier | Authenticate you on sign-in |
| Profile (name, phone, photo URL) | Display your profile, let others find you when they search |
| Schedules and meetings | Show your calendar, deliver meeting requests, send reminders |
| Device contacts | On-device only — populate the Friends list |
| Firebase technical metadata | Security, abuse prevention, service operation |

We do not use your data for advertising. We do not sell your data.

---

## 3. Who we share data with

- **Google Firebase** (Authentication, Cloud Firestore, Cloud Functions,
  Cloud Storage) — our infrastructure provider. Their handling is governed by
  Google's privacy policy: https://policies.google.com/privacy
- **Other Meetzy users you interact with.** When you send a meeting request,
  the recipient sees your name, profile photo URL, and the meeting details.
  When someone searches for you by email, phone, or name, they may see your
  name and profile photo URL.

We do not share your data with any other third party.

---

## 4. How long we keep your data

- **Account, profile, schedule, and meeting data:** retained until you delete
  your account or we close the service.
- **Device contacts:** never leave your device.
- **Firebase technical logs:** managed by Google according to their retention
  policies.

When you delete your account (Section 6) we remove your profile and all
schedules and meetings you are a participant in, then delete your Firebase
Authentication record.

---

## 5. Your rights

Depending on where you live (GDPR in the EU/UK, CCPA in California, and
similar laws elsewhere) you may have the right to:

- Access the data we hold about you
- Correct inaccurate data
- Delete your data
- Object to or restrict certain processing
- Receive a copy of your data in a portable format
- Withdraw consent for any processing based on consent

To exercise these rights, contact **_[contact@example.com]_** or use the
in-app account deletion described in Section 6.

---

## 6. Deleting your account

You can delete your Meetzy account in two ways:

1. **In the app:** Profile → Delete Account. After you re-authenticate, we
   delete your profile, every schedule and meeting you are a participant in,
   and your Firebase Authentication record. The deletion is permanent and
   immediate.
2. **By request, if you no longer have the app installed:** see
   https://USERNAME.github.io/meetzy-legal/delete-account.html (replace with
   the actual GitHub Pages URL before publishing) or email us at
   **_[contact@example.com]_**. We will complete deletion within 30 days.

Note that schedules and meetings you participated in will be removed from
both your view and the other participant's view as part of deletion.

---

## 7. Children

Meetzy is not intended for children under 13 (or under the age of digital
consent in your jurisdiction). We do not knowingly collect data from
children. If you believe a child has created an account, contact us and we
will delete it.

---

## 8. Security

We rely on Google Firebase's security infrastructure (encryption in transit
via HTTPS, encryption at rest, IAM-based access controls). Firestore access
is restricted by security rules so that users can only read and write their
own data and data they participate in.

No system is perfectly secure. If you become aware of a vulnerability,
please report it to **_[contact@example.com]_**.

---

## 9. International data transfers

Firebase services may store and process data in the United States and other
countries where Google operates infrastructure. By using Meetzy you consent
to this transfer.

---

## 10. Changes to this policy

We may update this policy. The "Effective date" at the top reflects the most
recent change. Material changes will be announced in the app.

---

## 11. Contact

**_[Your legal name or company]_**
**_[contact@example.com]_**
