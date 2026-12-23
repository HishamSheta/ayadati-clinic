<p align="center">
  <img src="docs/banner.svg" alt="Ayadati: today's patient queue with waiting, called and completed cases" width="100%">
</p>

<p align="center">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-Windows%20%7C%20Android-02569B?style=flat-square&logo=flutter&logoColor=white">
  <img alt="Dart" src="https://img.shields.io/badge/Dart-3-0175C2?style=flat-square&logo=dart&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/Drift-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-R2-F38020?style=flat-square&logo=cloudflare&logoColor=white">
  <img alt="Google Drive" src="https://img.shields.io/badge/Google%20Drive-backup-4285F4?style=flat-square&logo=googledrive&logoColor=white">
  <img alt="Version" src="https://img.shields.io/badge/version-2.9.4-1E4B7A?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.ar.md">العربية</a></p>

<p align="center"><a href="#-highlights">Highlights</a> · <a href="#-features">Features</a> · <a href="#-built-with">Built with</a></p>

---

**Ayadati** (عيادتي, "my clinic") runs the working day of a clinic or radiology center. The assistant at reception registers patients, takes payment and manages the queue; the doctor in the exam room sees the patients reception calls in, ends each exam, issues the report and follows the day's income. Both screens show the same day, live, on the clinic's own network, with no internet required.

Used every day by more than five radiology centers and independent doctors. Arabic interface, for Windows, with Android support.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/stats-en-dark.svg">
    <img src="docs/visuals/stats-en-light.svg" alt="Key numbers" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/network-en-dark.svg">
    <img src="docs/visuals/network-en-light.svg" alt="Reception and doctor on the same day" width="100%">
  </picture>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/target-dark.svg"><img src="docs/visuals/icons/target-light.svg" width="22" height="22" alt=""></picture> Highlights

<table>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n1-dark.svg"><img src="docs/visuals/icons/n1-light.svg" width="24" height="24" alt=""></picture><br>
<b>One live queue on two desks</b><br>
What reception registers appears on the doctor's screen at once, and what the doctor finishes disappears from reception's queue.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n2-dark.svg"><img src="docs/visuals/icons/n2-light.svg" width="24" height="24" alt=""></picture><br>
<b>Money you can trust</b><br>
Every case keeps the price it was charged, discounts are controlled by the doctor, and the financial report adds up to the cash in the drawer.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n3-dark.svg"><img src="docs/visuals/icons/n3-light.svg" width="24" height="24" alt=""></picture><br>
<b>Reports in one click</b><br>
The patient's report opens in Word from the doctor's own template, with the name, referring doctor and date already filled in.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n4-dark.svg"><img src="docs/visuals/icons/n4-light.svg" width="24" height="24" alt=""></picture><br>
<b>Nothing is lost</b><br>
Daily encrypted backups on the PC, on Google Drive, and on Cloudflare R2 and Backblaze B2, plus a snapshot before anything is deleted.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n5-dark.svg"><img src="docs/visuals/icons/n5-light.svg" width="24" height="24" alt=""></picture><br>
<b>Several clinics, one doctor</b><br>
A doctor who works in more than one place keeps each clinic's patients, prices and income separate.
</td>
</tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/journey-en-dark.svg">
    <img src="docs/visuals/journey-en-light.svg" alt="A patient's visit" width="100%">
  </picture>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/grid-dark.svg"><img src="docs/visuals/icons/grid-light.svg" width="22" height="22" alt=""></picture> Features

<table>
<tr><td width="33%"><a href="#reception-and-the-patient-queue">Reception and the patient queue</a></td><td width="33%"><a href="#the-doctors-screen">The doctor's screen</a></td><td width="33%"><a href="#emergencies">Emergencies</a></td></tr>
<tr><td width="33%"><a href="#messaging-and-quick-alerts">Messaging and quick alerts</a></td><td width="33%"><a href="#prices-discounts-and-income">Prices, discounts and income</a></td><td width="33%"><a href="#reports-and-statistics">Reports and statistics</a></td></tr>
<tr><td width="33%"><a href="#patient-reports-from-word">Patient reports from Word</a></td><td width="33%"><a href="#thermal-label-printing">Thermal label printing</a></td><td width="33%"><a href="#patient-history">Patient history</a></td></tr>
<tr><td width="33%"><a href="#more-than-one-clinic">More than one clinic</a></td><td width="33%"><a href="#the-doctor-controls-what-reception-sees">The doctor controls what reception sees</a></td><td width="33%"><a href="#backup-and-restore">Backup and restore</a></td></tr>
<tr><td width="33%"><a href="#licensing">Licensing</a></td><td width="33%"><a href="#reliable-on-real-clinic-pcs">Reliable on real clinic PCs</a></td></tr>
</table>


### Reception and the patient queue

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/register-en-dark.svg">
    <img src="docs/visuals/register-en-light.svg" alt="Registering a new patient" width="100%">
  </picture>
</p>


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/queue-en-dark.svg">
    <img src="docs/visuals/queue-en-light.svg" alt="The patient queue" width="100%">
  </picture>
</p>


- **Fast registration:** name, age, sex, phone or address, service and referring doctor, in one form that works from the keyboard.
- **Searchable service list** that shows each service with its price.
- **Referring doctors remembered:** names autocomplete from previous cases, so the same doctor is never spelled three ways.
- **Automatic queue numbers** for each clinic and each day, never duplicated.
- **Swipe to call:** reception swipes a patient's card to call them in; the doctor swipes to mark the exam done.
- **Clear case states:** waiting, called, done, emergency and cancelled. A cancelled booking can be restored.
- **Edit any case** with a full record of who changed what and when.
- **Unfinished cases carry over** to the next day with new numbers, identical on both screens.
- **Patient detail sheet** with everything about the visit in one place.

### The doctor's screen

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/doctor-en-dark.svg">
    <img src="docs/visuals/doctor-en-light.svg" alt="The doctor's patient list" width="100%">
  </picture>
</p>


- The day's queue at a glance, with an emergencies-only filter.
- Each card shows the queue number, name, age, sex, service, price and referring doctor. Each item can be shown or hidden.
- Set or change a case's price, set an emergency's cost, or apply a discount.
- **Generate the patient's report** and **print a label** from the card.
- **Sound and desktop notifications** when a patient is called in and when an exam is completed.

### Emergencies

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/emergency-en-dark.svg">
    <img src="docs/visuals/emergency-en-light.svg" alt="Sending an emergency to the doctor" width="100%">
  </picture>
</p>


- A dedicated emergency screen at reception for critical cases.
- The doctor gets an emergency alert immediately, and the case goes to the front of the queue.
- An emergency can be charged or free.
- A list of today's emergencies for quick review.

### Messaging and quick alerts

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/alert-en-dark.svg">
    <img src="docs/visuals/alert-en-light.svg" alt="A quick alert reaches reception" width="100%">
  </picture>
</p>


- **Built-in chat** between doctor and assistant for each clinic, with read receipts.
- Edit a message after sending, or clear the conversation on both devices.
- **Quick alerts:** the doctor saves short messages such as "prepare the room" and sends one with a swipe, several in a row if needed.

### Prices, discounts and income

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/finance-en-dark.svg">
    <img src="docs/visuals/finance-en-light.svg" alt="The day's income by service" width="100%">
  </picture>
</p>


- **Services and prices** set once by the doctor and shared with reception automatically.
- **Custom price** for a patient when the standard price doesn't apply.
- **Discounts** as a percentage or a fixed amount, with a limit that stops mistakes.
- **The doctor decides** whether the assistant can give discounts at all.
- **Original and final price side by side** on discounted cases, with the original struck through.
- **Past income never changes:** renaming, repricing or deleting a service later leaves old cases and reports exactly as they were.
- **Hide prices** from the doctor's screen, the assistant's screen, or both.

### Reports and statistics

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/summary-en-dark.svg">
    <img src="docs/visuals/summary-en-light.svg" alt="Today's summary" width="100%">
  </picture>
</p>


- **Any period:** today, a month, a year or all time, for one clinic or all of them.
- **Daily summary:** total cases, completed, waiting, cancelled and emergencies.
- **Financial report:** income per service, custom-priced cases, emergency income, and discounts subtracted from the total.
- **Charts:** cases per service with their share of the total, discounts per service, and discounts per day.
- **PDF export** of a full report with a preview, ready to print or send.

### Patient reports from Word

- Use the doctor's **own Word templates**, from a folder they choose.
- The new report opens in Word with the **patient's name, referring doctor and date filled in**, and is saved in the reports folder.
- **Arabic names written in English letters** when the report is in English.
- A clear message when the report file is already open elsewhere.
- Reopen any patient's report later from the history.

### Thermal label printing

- **Patient labels on a thermal printer** (XP-233 and similar).
- **Silent printing:** pick the printer once, then labels print without any dialog.
- A preview of the label before printing.

### Patient history

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/history-en-dark.svg">
    <img src="docs/visuals/history-en-light.svg" alt="The patient history" width="100%">
  </picture>
</p>


- Every past visit, grouped **by day or by month**, with daily totals.
- **Search by name or case number**, and filter by clinic.
- Each visit shows the service, the price paid, the visit and exam times, and whether it was done, cancelled or missed.
- On the doctor's screen, a visit that has a report shows an **Open report** button that opens it straight from the history.

### More than one clinic

- Add each clinic with its **location, working days and a password** for its assistant.
- The app picks today's clinic from the working days, or the doctor chooses.
- The assistant signs in to a clinic with its password and receives its data from the doctor with one button.
- Patients, messages, income and history are **kept separate per clinic**.

### The doctor controls what reception sees

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/controls-en-dark.svg">
    <img src="docs/visuals/controls-en-light.svg" alt="The doctor decides what reception sees" width="100%">
  </picture>
</p>


- Which report sections and periods the assistant can open
- Whether costs appear in the history and on patient cards
- Whether discounts and discount statistics are available
- Whether referring doctors are shown

Each PC also has its own display options: **font size** from small to largest, and whether the window opens when the PC starts.

### Backup and restore

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/backup-en-dark.svg">
    <img src="docs/visuals/backup-en-light.svg" alt="Backup layers" width="100%">
  </picture>
</p>


- **Automatic backup every day**, on the PC and in the cloud: Google Drive, Cloudflare R2 and Backblaze B2.
- **Encrypted backups**, saved to a folder you choose and to a second location.
- **Google Drive backup** stored privately inside the app's space, not mixed with the doctor's files.
- **Safety snapshot before deleting** a service or a clinic.
- **Restore** the latest backup, any backup file, a cloud backup, or the copy taken before a cleanup, with a summary of what came back.
- **Export and share** the data by Telegram, Google Drive or as a file.
- **Clean up old data** to free space, with a backup taken first.
- **Safe shutdown:** one button backs everything up and turns the PC off.

**Cloud backup:**

- **Copies at more than one provider**, so the clinic's data survives a lost PC or a failed service.
- **Keeps working through power and internet cuts**, and a copy only counts once it has been checked.
- **A clear status:** "Last successful cloud backup: X ago", turning red after 24 hours without one.
- **Restore on a new PC** from the same restore button.

### Licensing

- **Each PC is activated on its own**, from a simple activation screen.
- **License panel** showing the expiry date and the days remaining, and a renewal screen when it ends.

### Reliable on real clinic PCs

- Starts reliably even when a printer driver or a setting is broken, and shows a clear message instead of a blank window.
- Runs in the system tray and never opens twice.
- **Shows the connection status** between doctor and assistant at all times.
- **One-click diagnostics file** for technical support, with patient data left out.
- Built-in app log and a settings check that shows where data and backups are saved.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/quality-en-dark.svg">
    <img src="docs/visuals/quality-en-light.svg" alt="Ayadati in numbers" width="100%">
  </picture>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/layers-dark.svg"><img src="docs/visuals/icons/layers-light.svg" width="22" height="22" alt=""></picture> Built with

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=flutter,dart,sqlite,cloudflare,windows&theme=dark">
    <img src="https://skillicons.dev/icons?i=flutter,dart,sqlite,cloudflare,windows&theme=light" alt="flutter, dart, sqlite, cloudflare, windows" height="48">
  </picture>
</p>


| Area | Technology |
|---|---|
| App | Flutter, Dart 3, Riverpod |
| Data | SQLite (Drift) on each PC, synced over the local network with WebSockets |
| Documents | PDF reports, Word (DOCX) templates, thermal printing |
| Cloud | Google Drive, Cloudflare R2 and Backblaze B2 for backups |
| Windows | System tray, notifications, Inno Setup installer |

351 commits between April and December 2026, more than 300 automated tests, and a full check before every release.

> [!NOTE]
> Ayadati is a commercial product, so its source code is private. Screenshots and a demo are available on request.

---

<p align="center"><sub>Designed and built by <a href="https://github.com/HishamSheta">Hisham Sheta</a> · April – December 2026 · <a href="LICENSE">All rights reserved</a></sub></p>
