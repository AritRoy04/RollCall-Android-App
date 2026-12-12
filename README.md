# RollCall – Attendance & Student Fee Management App

**RollCall** is an Android attendance and student-management app for teachers, tutors, coaching centres, classes, and small teams. It helps administrators organise groups, manage members, record attendance, review monthly performance, track fee payments, and share PDF reports.

> **This repository distributes the RollCall Android APK through GitHub Releases. The Android source code is not included.**

## 📲 Download RollCall

**[Download the latest RollCall APK](../../releases/latest)**

1. Open the latest release.
2. Download the `.apk` file under **Assets**.
3. Open the downloaded APK on your Android phone.
4. If Android asks, allow your browser or file manager to install apps from that source.
5. Continue with the installation and open RollCall.

Only install APK files published in the Releases section of the official repository. Android may show a security warning because the APK is installed outside Google Play.

## 🌐 Web version

**https://myrollcall.netlify.app/**

RollCall is also available on the web. The Android app and web version are designed to use the same account and Firebase backend.

---

## ✨ Features

### 1. Account sign-in
- Create an account with an email address and password.
- Sign in with an existing account.
- Use the same account on the Android app and web version.
- Sign out from the app's Settings section.

### 2. Groups and classes
Create separate groups for classes, batches, teams, or departments.

- Create, open, and switch between groups.
- View group information, member counts, and register information.
- Share group access using an invitation code.
- Join a group using an invitation code.
- Leave a group without deleting the group's records.
- Group deletion is an owner-only action and requires confirmation.

**Leaving a group is different from deleting it.** Leaving removes the current user's access. Deleting a group is a separate owner-only action and can remove the group's associated data.

### 3. Owner, Editor, and Viewer access

| Role | Access |
|---|---|
| **Owner** | Manages the group, members, access, and owner-only actions such as group deletion. |
| **Editor** | Helps manage group information, members, and attendance according to permissions granted by the owner. |
| **Viewer** | Can view the group but does not receive the same editing permissions as an Editor. |

Access-management features:
- View the Editor access list in Settings.
- Remove someone's Editor privileges while keeping that person in the group as a Viewer.
- Remove a person from Editor access and from the group completely.
- An existing Viewer can enter the group's Editor invitation code to upgrade the existing membership. They do not need to leave and join again.
- A shared member can leave a group themselves.

To upgrade an existing membership, the person must be signed in with the same account already associated with the group.

### 4. Member management
- Add members to a selected group.
- View member names and available contact details.
- Edit member details.
- Remove a member from a group.
- Open an individual member's attendance and fee information.
- Access individual yearly attendance PDF actions from the member card.

### 5. Attendance recording
Record attendance for a selected group and date.

- Mark each member **Present** or **Absent**.
- Use **All present** or **All absent** for faster marking.
- Change the attendance date when recording or reviewing a register.
- Save attendance records to the shared Firebase backend.
- View attendance summaries on the dashboard.

Always check the selected group and date before saving attendance.

### 6. Monthly attendance reports
Review attendance month by month.

- Select a reporting month.
- Move to the previous or next month.
- View each member's present count, absent count, total sessions, and attendance percentage for that month.
- Identify members whose attendance is below the configured threshold.
- Download or share the selected month's attendance report as a PDF.

Monthly figures are for the selected month and are distinct from the individual yearly summary.

### 7. WhatsApp attendance alerts
Administrators can configure low-attendance alerts.

- Turn WhatsApp attendance alerts on or off in Settings.
- Set the attendance-percentage threshold.
- Identify members below the configured threshold in the monthly report.
- Open WhatsApp with a message prepared for the selected member.

**Sending behaviour:** RollCall prepares the alert and opens WhatsApp for the administrator to review and send. It does not silently or automatically send WhatsApp messages. The administrator must confirm and send the message in WhatsApp.

The message can include the member's name, selected month, attendance percentage, present count, absent count, session count, and a reminder to attend regularly.

### 8. Individual yearly attendance PDF
Download or share a yearly attendance record for an individual member.

The report can include:
- Member name and selected year.
- Total present sessions and absences.
- Total recorded sessions.
- Overall attendance percentage.
- Month-by-month present and absent counts.
- Monthly attendance percentages.

### 9. Monthly fee tracking
Track each member's fee payments month by month.

For each member and month, the administrator can record:
- Payment status: **Paid**, **Unpaid**, or **Pending**.
- Amount received.
- Payment date.
- Saved monthly payment history.

Each member card has two organised sections:
- **Payment** – make a payment or view payment history.
- **Data** – download the member's yearly attendance PDF or share it.

### 10. Payment history and PDF reports
- View a member's saved monthly payment history.
- Review payment status, amount, and payment date.
- Download the member's payment history as a PDF.
- Share the PDF using Android's share menu.
- Generate a consolidated PDF for all members' fee records for a selected month.
- Review Paid, Unpaid, Pending, and Not recorded statuses in the monthly group fee report.

### 11. Downloading and sharing PDFs
Where a PDF report is available, RollCall provides download and/or share actions.

- Save PDFs to the phone using Android's file-saving interface.
- Share PDFs through compatible apps such as WhatsApp, Gmail, or Google Drive.
- Share individual yearly attendance reports.
- Share monthly attendance reports.
- Share member payment history and consolidated monthly fee reports.

The apps available in Android's share menu depend on what is installed on the device.

### 12. Settings and appearance
- Switch between **Light Mode** and **Dark Mode**.
- Configure the WhatsApp attendance-alert switch and threshold.
- Open report-related options.
- View and manage Editor access.
- Sign out of the account.

### 13. Navigation and device support
- Bottom navigation for Home, Groups, Attendance, and Members.
- Back navigation to return to the previously visited section.
- Android system Back-button support.
- Layout adjustments for different screen sizes and Android system navigation areas.

The exact appearance can vary by Android version, device manufacturer, screen size, and system navigation mode.

---

## 🔐 Data, accounts, and permissions

RollCall uses **Firebase Authentication** for account sign-in and **Cloud Firestore** for application data.

- Sign in with your own account.
- Group access is controlled through Owner, Editor, and Viewer roles.
- Do not share your password or private account credentials.
- Share invitation codes only with people who should have access to the group.
- Group owners should review Editor access periodically.
- Keep attendance and payment information accurate and review PDFs before sharing them.

**Personal and student information:** Group names, member details, attendance records, and fee-payment information may be sensitive. Share access and exported reports only with authorised people.

## ❓ Frequently asked questions

### Can I use the same account on the website and Android app?
Yes. RollCall is designed to use the same account and Firebase backend on both versions.

### Does upgrading a Viewer to Editor create a duplicate group?
No. An existing Viewer can use the Editor invitation code while signed in to the same account. The existing membership is upgraded instead of adding the group again.

### Can a Viewer delete a group?
No. Leaving a group and deleting a group are different actions. Group deletion is reserved for the group owner.

### Does RollCall send WhatsApp alerts automatically?
No. It prepares the message and opens WhatsApp. The administrator reviews and sends it.

### Can I download one student's yearly attendance?
Yes. Use the individual member's yearly PDF option and select the required year.

### Can I prepare a fee report for the whole group?
Yes. Select the relevant month and use the consolidated monthly fee PDF option.

### Does publishing the APK on GitHub publish the source code?
No. This repository is intended to distribute the APK through GitHub Releases. The APK is downloadable, but the project source code is not included here.

---

## 🔄 Updates

New Android versions can be published under the repository's **Releases** section.

To update:
1. Open [Latest RollCall Release](../../releases/latest).
2. Download the latest APK.
3. Install it on your Android device.

Install updates from the same official distribution source. Keep the app-signing key secure so future releases can update the installed app.

## ⚠️ Notes
- An internet connection is required for Firebase-backed sign-in and cloud data operations.
- Features and screens may vary slightly between app versions.
- WhatsApp alerts require WhatsApp or a compatible handler to be available on the device.
- PDF sharing depends on Android's installed apps and permissions.
- This repository distributes the Android APK; it is not the source-code repository.

---

**RollCall**  
*Your attendance workspace, on the go.*

Web: https://myrollcall.netlify.app/  
Android downloads: [GitHub Releases](../../releases/latest)
