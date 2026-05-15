**🩸 RAKTA-VAHINI**

Filtered Blood Donor Network

*Smart • Private • Life-Saving*

**STANDARD OPERATING PROCEDURE**

Android Application Development \| Kotlin + Firebase \| Version 1.0

**1. Document Overview**

This Standard Operating Procedure (SOP) is a complete, step-by-step
guide for building the Rakta-Vahini Android application from scratch. It
covers every phase --- from setting up Android Studio to deploying on
Firebase --- so any developer can follow along without needing prior
experience with the project.

**Quick Reference --- Project Identity**

  -----------------------------------------------------------------------
  **App Name**                        Rakta-Vahini (रक्त-वाहिनी --- Bearer
                                      of Blood)
  ----------------------------------- -----------------------------------
  **Domain**                          Healthcare / Social Impact

  **Language**                        Kotlin

  **IDE**                             Android Studio (Hedgehog or later)

  **Min SDK**                         API 24 (Android 7.0 Nougat)

  **Target SDK**                      API 34 (Android 14)

  **Backend**                         Firebase (Auth + Firestore + FCM)

  **Local DB**                        Room / SQLite
  -----------------------------------------------------------------------

**2. Problem Statement**

In rural India, when a patient urgently needs blood, the default
response is to send mass-forward messages on WhatsApp to hundreds of
contacts. This wastes critical minutes and exposes donor privacy.
Rakta-Vahini eliminates this chaos.

**Pain Points & Impact**

  -----------------------------------------------------------------------
  **Pain Point**                      **Impact**
  ----------------------------------- -----------------------------------
  **No blood-group filter**           Irrelevant contacts waste precious
                                      time

  **No eligibility check**            Recently donated individuals
                                      contacted unsafely

  **Public WhatsApp lists**           Donor privacy completely
                                      compromised

  **No donation tracking**            Volunteers lose motivation without
                                      recognition

  **Unstructured reach-out**          Critical minutes lost in
                                      life-threatening situations
  -----------------------------------------------------------------------

**3. Technology Stack**

  -----------------------------------------------------------------------
  **Technology**          **Version**             **Purpose**
  ----------------------- ----------------------- -----------------------
  **Android Studio**      Hedgehog (2023.1.1) or  Primary IDE for
                          later                   building the app

  **Kotlin**              1.9.x                   Official Android
                                                  language --- modern,
                                                  concise, safe

  **Firebase Auth**       Latest via BOM 32.7.0   Email/Password login
                                                  for donors and hospital
                                                  staff

  **Firestore**           Latest via BOM          Cloud NoSQL database
                                                  --- real-time donor
                                                  sync

  **FCM**                 Latest via BOM          Push notifications
                                                  (Thank-You messages)

  **Room**                2.6.1                   Local SQLite cache ---
                                                  works offline in rural
                                                  areas

  **Google Stitch**       Web tool                UI/UX screen design
                                                  before coding

  **Navigation**          2.7.6                   Fragment-to-fragment
                                                  navigation with safe
                                                  args

  **FusedLocation**       21.2.0                  GPS coordinates for
                                                  geo-radius filtering

  **Material Design**     1.11.0                  Red-themed UI
                                                  components
  -----------------------------------------------------------------------

**4. Android Studio --- Project Setup**

**Step 1 --- Install Android Studio**

> 1\. Download Android Studio from developer.android.com/studio
>
> 2\. Install with default settings (includes Android SDK and Emulator)
>
> 3\. On first launch, run the Setup Wizard --- accept all SDK licenses
>
> 4\. Install SDK Platform 34 (Android 14) via SDK Manager

**Step 2 --- Create a New Project**

> 1\. Click File → New → New Project
>
> 2\. Select template: \"Empty Views Activity\" (NOT Jetpack Compose)
>
> 3\. Fill in project details as shown below:
>
> Name : Rakta-Vahini
>
> Package name : com.raktavahini.app
>
> Language : Kotlin
>
> Min SDK : API 24 (Android 7.0)
>
> Build system : Gradle (Kotlin DSL)
>
> 4\. Click Finish and wait for Gradle sync to complete

**Step 3 --- Configure build.gradle (Project Level)**

> Open build.gradle.kts at the project root and add the Google Services
> plugin:
>
> plugins {
>
> id(\"com.android.application\") version \"8.2.0\" apply false
>
> id(\"org.jetbrains.kotlin.android\") version \"1.9.0\" apply false
>
> id(\"com.google.gms.google-services\") version \"4.4.0\" apply false
>
> }

**Step 4 --- Configure build.gradle (App Level)**

> Open app/build.gradle.kts and replace dependencies block:
>
> plugins {
>
> id(\"com.android.application\")
>
> id(\"org.jetbrains.kotlin.android\")
>
> id(\"com.google.gms.google-services\") // Firebase
>
> id(\"kotlin-kapt\") // Room annotation processor
>
> }
>
> android {
>
> compileSdk = 34
>
> defaultConfig {
>
> minSdk = 24
>
> targetSdk = 34
>
> }
>
> buildFeatures { viewBinding = true }
>
> }
>
> dependencies {
>
> // Firebase (BOM manages all versions)
>
> implementation(platform(\"com.google.firebase:firebase-bom:32.7.0\"))
>
> implementation(\"com.google.firebase:firebase-auth-ktx\")
>
> implementation(\"com.google.firebase:firebase-firestore-ktx\")
>
> implementation(\"com.google.firebase:firebase-messaging-ktx\")
>
> // Room (local cache)
>
> implementation(\"androidx.room:room-runtime:2.6.1\")
>
> kapt(\"androidx.room:room-compiler:2.6.1\")
>
> implementation(\"androidx.room:room-ktx:2.6.1\")
>
> // ViewModel + LiveData
>
> implementation(\"androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0\")
>
> implementation(\"androidx.lifecycle:lifecycle-livedata-ktx:2.7.0\")
>
> // Navigation
>
> implementation(\"androidx.navigation:navigation-fragment-ktx:2.7.6\")
>
> implementation(\"androidx.navigation:navigation-ui-ktx:2.7.6\")
>
> // Location + Material + Coroutines
>
> implementation(\"com.google.android.gms:play-services-location:21.2.0\")
>
> implementation(\"com.google.android.material:material:1.11.0\")
>
> implementation(\"org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3\")
>
> }

**5. Firebase --- Setup & Configuration**

**Step 1 --- Create Firebase Project**

> 1\. Go to console.firebase.google.com and sign in with Google
>
> 2\. Click \"Add Project\" → Name it Rakta-Vahini → Continue
>
> 3\. Disable Google Analytics (not required) → Create Project

**Step 2 --- Register Android App**

> 1\. Click the Android icon (\</\>) on the Firebase dashboard
>
> 2\. Enter package name: com.raktavahini.app
>
> 3\. Download google-services.json
>
> 4\. Place the file inside: app/ folder in Android Studio
>
> 5\. Sync Gradle --- Android Studio will detect the file automatically

**Step 3 --- Enable Authentication**

> 1\. In Firebase Console → Authentication → Get Started
>
> 2\. Sign-in Method tab → Enable \"Email/Password\" → Save

**Step 4 --- Create Firestore Database**

> 1\. Firebase Console → Firestore Database → Create Database
>
> 2\. Select \"Start in Test Mode\" (open rules --- for development
> only)
>
> 3\. Location: asia-south1 (Mumbai --- closest to India) → Enable

**Firestore Data Structure**

> firestore/
>
> └── donors/ ← Collection
>
> └── {userId}/ ← Document (auto ID)
>
> ├── name : String
>
> ├── bloodGroup : String (e.g. \'B+\')
>
> ├── phone : String (stored, never shown in UI)
>
> ├── city : String
>
> ├── latitude : Number
>
> ├── longitude : Number
>
> ├── lastDonationDate: Timestamp
>
> ├── isEligible : Boolean
>
> └── donationLog/ ← Sub-collection
>
> └── {logId}/
>
> ├── donationDate : Timestamp
>
> └── locationNote : String

**Step 5 --- Enable Cloud Messaging (FCM)**

> 1\. Firebase Console → Project Settings → Cloud Messaging
>
> 2\. FCM is enabled by default --- no extra action needed
>
> 3\. The app will request POST_NOTIFICATIONS permission at runtime
> (Android 13+)

**6. Project Folder Structure**

Create these packages inside app/src/main/java/com/raktavahini/app/

> com.raktavahini.app/
>
> │
>
> ├── data/
>
> │ ├── db/
>
> │ │ ├── DonorDatabase.kt ← Room database class
>
> │ │ ├── DonorDao.kt ← Queries for donors table
>
> │ │ └── DonationLogDao.kt ← Queries for donation_log table
>
> │ ├── model/
>
> │ │ ├── DonorEntity.kt ← Room local model
>
> │ │ ├── DonationLogEntity.kt ← Room local log model
>
> │ │ └── Donor.kt ← Firestore cloud model
>
> │ └── repository/
>
> │ └── DonorRepository.kt ← Single source of truth
>
> │
>
> ├── ui/
>
> │ ├── auth/
>
> │ │ ├── LoginFragment.kt
>
> │ │ └── AuthViewModel.kt
>
> │ ├── home/
>
> │ │ ├── HomeFragment.kt
>
> │ │ └── HomeViewModel.kt
>
> │ ├── register/
>
> │ │ ├── RegisterFragment.kt
>
> │ │ └── RegisterViewModel.kt
>
> │ ├── search/
>
> │ │ ├── SearchFragment.kt
>
> │ │ ├── SearchViewModel.kt
>
> │ │ └── DonorAdapter.kt
>
> │ ├── profile/
>
> │ │ ├── ProfileFragment.kt
>
> │ │ └── ProfileViewModel.kt
>
> │ └── history/
>
> │ ├── HistoryFragment.kt
>
> │ └── HistoryAdapter.kt
>
> │
>
> ├── utils/
>
> │ ├── EligibilityHelper.kt ← 90-day rule logic
>
> │ ├── LocationHelper.kt ← GPS + Haversine formula
>
> │ └── NotificationHelper.kt ← FCM Thank-You notification
>
> │
>
> ├── MainActivity.kt
>
> └── RaktaVahiniApp.kt ← Application class
>
> res/
>
> ├── layout/ (XML for each screen)
>
> ├── drawable/ (ic_blood_drop.xml, ic_location.xml)
>
> ├── values/ (colors.xml, strings.xml, themes.xml)
>
> └── navigation/nav_graph.xml

**7. MVVM Architecture**

Rakta-Vahini follows the MVVM (Model-View-ViewModel) pattern --- the
industry standard for Android. Each layer has one clear responsibility
and never directly accesses another layer it shouldn\'t.

  -----------------------------------------------------------------------
  **Layer**               **File(s)**             **Responsibility**
  ----------------------- ----------------------- -----------------------
  **UI**                  Fragments / Adapters    Display data, capture
                                                  user input, observe
                                                  LiveData

  **ViewModel**           DonorViewModel.kt       Business logic,
                                                  eligibility filter,
                                                  expose LiveData

  **Repository**          DonorRepository.kt      Single source of truth
                                                  --- coordinates Room &
                                                  Firestore

  **Room DB**             DonorDao.kt /           Local SQLite storage
                          Database.kt             --- works without
                                                  internet

  **Firestore**           Cloud collection:       Cloud sync --- share
                          donors                  donors across all
                                                  devices
  -----------------------------------------------------------------------

**8. Database Schema**

**Table 1: donors (Room local + mirrors Firestore)**

  ------------------------------------------------------------------------
  **Column**               **Type**                **Notes**
  ------------------------ ----------------------- -----------------------
  **id**                   INTEGER                 PRIMARY KEY
                                                   AUTOINCREMENT

  **name**                 TEXT                    NOT NULL

  **blood_group**          TEXT                    e.g. \'B+\', \'O-\'

  **phone**                TEXT                    Stored locally ---
                                                   NEVER displayed in UI

  **latitude**             REAL                    GPS coordinate at
                                                   registration

  **longitude**            REAL                    GPS coordinate at
                                                   registration

  **last_donation_date**   TEXT                    ISO-8601 date string

  **is_eligible**          INTEGER                 0 = Not Ready, 1 =
                                                   Ready to Donate
  ------------------------------------------------------------------------

**Table 2: donation_log**

  -----------------------------------------------------------------------
  **Column**              **Type**                **Notes**
  ----------------------- ----------------------- -----------------------
  **log_id**              INTEGER                 PRIMARY KEY
                                                  AUTOINCREMENT

  **donor_id**            INTEGER                 FOREIGN KEY →
                                                  donors(id)

  **donation_date**       TEXT                    ISO-8601 date

  **location_note**       TEXT                    Hospital or centre name
                                                  (optional)
  -----------------------------------------------------------------------

**9. Core Logic --- Key Code Snippets**

**9.1 Eligibility Check (90-Day Rule)**

> File: utils/EligibilityHelper.kt
>
> fun isEligible(lastDonationDate: Long): Boolean {
>
> val daysSince = ChronoUnit.DAYS.between(
>
> Instant.ofEpochMilli(lastDonationDate)
>
> .atZone(ZoneId.systemDefault()).toLocalDate(),
>
> LocalDate.now()
>
> )
>
> return daysSince \> 90 // Must be MORE than 90 days
>
> }

**9.2 Geo-Radius Filter --- Haversine Formula**

> File: utils/LocationHelper.kt
>
> fun haversineKm(lat1: Double, lon1: Double,
>
> lat2: Double, lon2: Double): Double {
>
> val R = 6371.0
>
> val dLat = Math.toRadians(lat2 - lat1)
>
> val dLon = Math.toRadians(lon2 - lon1)
>
> val a = sin(dLat/2).pow(2) +
>
> cos(Math.toRadians(lat1)) \*
>
> cos(Math.toRadians(lat2)) \*
>
> sin(dLon/2).pow(2)
>
> return R \* 2 \* asin(sqrt(a)) // Distance in km
>
> }

**9.3 Privacy-Safe Call Intent**

> File: ui/search/SearchFragment.kt
>
> fun callDonor(phoneNumber: String, context: Context) {
>
> val callIntent = Intent(Intent.ACTION_DIAL).apply {
>
> data = Uri.parse(\"tel:\\\$phoneNumber\")
>
> }
>
> context.startActivity(callIntent)
>
> // Number appears ONLY on system dialler --- never in app UI
>
> }

**9.4 Thank-You FCM Notification**

> File: utils/NotificationHelper.kt
>
> fun sendThankYouNotification(context: Context, donorName: String) {
>
> val notification = NotificationCompat.Builder(context, CHANNEL_ID)
>
> .setSmallIcon(R.drawable.ic_blood_drop)
>
> .setContentTitle(\"Thank You, \\\$donorName!\")
>
> .setContentText(\"You may have saved a life today.\")
>
> .setPriority(NotificationCompat.PRIORITY_HIGH)
>
> .build()
>
> NotificationManagerCompat.from(context).notify(1, notification)
>
> }

**9.5 Room DAO Query --- Eligible Donors**

> File: data/db/DonorDao.kt
>
> \@Query(\"\"\"
>
> SELECT \* FROM donors
>
> WHERE blood_group = :group
>
> AND is_eligible = 1
>
> AND (julianday(\'now\') - julianday(last_donation_date)) \> 90
>
> \"\"\")
>
> fun getEligibleDonors(group: String): LiveData\<List\<DonorEntity\>\>

**10. User Flows**

**Flow A --- Donor Registration**

> 1\. Open app → tap Register as Donor
>
> 2\. Enter: Name, Blood Group, City / PIN Code, Last Donation Date
>
> 3\. Toggle \'I am Eligible\' to mark availability
>
> 4\. Tap Register → data saved to Room DB and Firestore
>
> 5\. Firebase Auth creates account using Email + Password

**Flow B --- Emergency Blood Search**

> 1\. Tap Find Blood on the home screen
>
> 2\. Select required Blood Group from dropdown
>
> 3\. Set Search Radius (10 km or 20 km)
>
> 4\. App queries Firestore: matching group + last donation \> 90 days +
> eligible toggle ON
>
> 5\. Results show donor cards --- Name, approximate distance (phone
> number NEVER shown)
>
> 6\. Tap Call Donor → Android ACTION_DIAL intent opens system dialler

**Flow C --- Log a Donation**

> 1\. Donor opens My Profile
>
> 2\. Tap \'I Donated Today\'
>
> 3\. App records today\'s date, updates Last Donation Date, resets
> eligibility toggle to OFF
>
> 4\. Thank-You push notification fires: \'Thank you \[Name\]! You may
> have saved a life today.\'
>
> 5\. Donation entry added to personal Donation History timeline

**11. UI Design Guidelines (Google Stitch → Android Studio)**

**Colour Palette**

  -----------------------------------------------------------------------
  **Role**          **Hex**           **Name**          **Used For**
  ----------------- ----------------- ----------------- -----------------
  **Primary**       #8B0000           Deep Red          Main backgrounds,
                                                        headers

  **Accent**        #C0392B           Red               Buttons,
                                                        highlights

  **Alert**         #E74C3C           Bright Red        Error states,
                                                        critical labels

  **Background**    #FADBD8           Light Pink        Card backgrounds,
                                                        input fields

  **Text**          #2C3E50           Dark Navy         All body text,
                                                        labels
  -----------------------------------------------------------------------

**Screen Design Rules**

  -----------------------------------------------------------------------
  **Screen**                          **Design Rule**
  ----------------------------------- -----------------------------------
  **Home / Splash**                   Deep red background, white
                                      typography, 3 large buttons

  **Donor Registration**              Clean card layout, input validation
                                      on every field

  **Emergency Search**                Eligible donors show green badge;
                                      ineligible are hidden

  **Donor Card**                      Name + distance visible --- phone
                                      number NEVER in layout

  **My Profile**                      Editable in-place; toggle state
                                      stored in DB immediately

  **Donation History**                Blood-drop icon per entry, sorted
                                      newest-first
  -----------------------------------------------------------------------

**12. Android Permissions & Manifest**

Add these permissions to AndroidManifest.xml inside the \<manifest\>
tag:

> \<uses-permission android:name=\"android.permission.INTERNET\" /\>
>
> \<uses-permission android:name=\"android.permission.CALL_PHONE\" /\>
>
> \<uses-permission
> android:name=\"android.permission.ACCESS_FINE_LOCATION\" /\>
>
> \<uses-permission
> android:name=\"android.permission.ACCESS_COARSE_LOCATION\" /\>
>
> \<uses-permission
> android:name=\"android.permission.POST_NOTIFICATIONS\" /\>
>
> \<uses-permission android:name=\"android.permission.VIBRATE\" /\>

**Runtime Permission Notes**

-   CALL_PHONE --- Android 12+ (API 32+) requires runtime permission.
    > Use ActivityResultContracts.RequestPermission()

-   POST_NOTIFICATIONS --- Android 13+ (API 33+) requires runtime
    > permission. Request at app launch.

-   ACCESS_FINE_LOCATION --- Always requires runtime permission. Request
    > before opening the search screen.

**13. 6-Week Development Milestones**

  -----------------------------------------------------------------------
  **Week**                **Milestone**           **Deliverable**
  ----------------------- ----------------------- -----------------------
  **Week 1**              **Project Setup & DB    Android Studio project
                          Design**                created. Firebase
                                                  connected.
                                                  google-services.json
                                                  placed. Room entities
                                                  (DonorEntity,
                                                  DonationLogEntity) and
                                                  DAOs written. Basic
                                                  navigation graph with
                                                  all fragment
                                                  destinations set up.

  **Week 2**              **Donor Registration &  Registration form
                          Profile**               complete with all input
                                                  fields. Firebase Auth
                                                  email/password login
                                                  working. Profile screen
                                                  shows donor details and
                                                  eligibility toggle.
                                                  Toggle state persisted
                                                  to both Room and
                                                  Firestore.

  **Week 3**              **Eligibility Engine &  90-day filter logic
                          Search**                coded in
                                                  EligibilityHelper.kt.
                                                  Search screen queries
                                                  Firestore with blood
                                                  group filter. Haversine
                                                  formula implemented in
                                                  LocationHelper.kt.
                                                  Geo-radius filter
                                                  (10/20 km) tested with
                                                  dummy data.

  **Week 4**              **Privacy Call Intent & Call button uses
                          Notifications**         ACTION_DIAL intent ---
                                                  phone number never
                                                  appears in app UI. FCM
                                                  Thank-You notification
                                                  fires when donor logs a
                                                  donation. Notification
                                                  channel created for
                                                  Android 8+.

  **Week 5**              **UI Polish & Testing** Material Design red
                                                  theme applied
                                                  consistently across all
                                                  screens. Edge cases
                                                  tested: no donors in
                                                  range, expired
                                                  eligibility, first-time
                                                  login. RecyclerView
                                                  adapters optimised.
                                                  Donation history sorted
                                                  newest-first.

  **Week 6**              **Demo & Submission**   APK built using Build →
                                                  Generate Signed APK.
                                                  Project report written.
                                                  Live demo performed
                                                  with real test donor
                                                  data inserted into
                                                  Firestore. All 7
                                                  evaluation criteria
                                                  verified.
  -----------------------------------------------------------------------

**14. Evaluation Rubric (100 Marks)**

  -----------------------------------------------------------------------
  **\#**            **Criterion**     **Marks**         **How to Verify**
  ----------------- ----------------- ----------------- -----------------
  **1**             **Ineligible      20                Create donor with
                    donors hidden (\<                   recent date ---
                    90 days since                       confirm they do
                    donation)**                         NOT appear in
                                                        search

  **2**             **Thank-You       15                Tap \'I Donated
                    notification                        Today\' ---
                    fires after                         notification
                    logging                             appears in system
                    donation**                          tray

  **3**             **Phone number    15                Inspect all donor
                    never shown in                      card layouts ---
                    any UI screen**                     number must be
                                                        absent from XML

  **4**             **Professional    15                Peer review:
                    red-themed UI**                     consistent colour
                                                        scheme, clear
                                                        typography

  **5**             **Geo-radius      15                Insert donors at
                    filter returns                      different coords
                    only nearby                         --- verify 10/20
                    donors**                            km filter
                                                        accuracy

  **6**             **Donation        10                Log multiple
                    history log is                      donations ---
                    accurate and                        verify
                    sorted**                            newest-first
                                                        order

  **7**             **MVVM            10                Code review:
                    architecture with                   ViewModel +
                    Room database**                     Repository + DAO
                                                        pattern present
  -----------------------------------------------------------------------

**15. Common Issues & Troubleshooting**

+-----------------------------------------------------------------------+
| **Issue: Gradle sync fails after adding Firebase**                    |
|                                                                       |
| Fix: Ensure google-services.json is in the app/ folder (not project   |
| root). Run File → Sync Project with Gradle Files.                     |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Issue: Room build error: cannot find symbol**                       |
|                                                                       |
| Fix: Confirm id(\"kotlin-kapt\") plugin is in app build.gradle and    |
| kapt(\"androidx.room:room-compiler:2.6.1\") is in dependencies.       |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Issue: Firestore rules blocking reads/writes**                      |
|                                                                       |
| Fix: During development, set rules to allow read, write: if true; --- |
| before production, restrict to authenticated users.                   |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Issue: Location permission denied crash**                           |
|                                                                       |
| Fix: Always check ActivityCompat.checkSelfPermission() before calling |
| fusedLocationClient.lastLocation.                                     |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Issue: Notification not appearing on Android 13+**                  |
|                                                                       |
| Fix: Request POST_NOTIFICATIONS permission at runtime using           |
| ActivityResultContracts.RequestPermission() on app launch.            |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Issue: Phone number visible in logs**                               |
|                                                                       |
| Fix: Never log the phone field. Use Log.d(\"TAG\", \"Calling          |
| donor\...\") without including the number.                            |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Issue: Haversine returns wrong distances**                          |
|                                                                       |
| Fix: Ensure latitude/longitude are stored in degrees (not radians).   |
| GPS coordinates from FusedLocationProvider are in degrees by default. |
+=======================================================================+
+-----------------------------------------------------------------------+

**16. Social Impact & Project Goals**

+-----------------------------------------------------------------------+
| **Medical Efficiency**                                                |
|                                                                       |
| Every minute matters in a blood emergency. Rakta-Vahini reduces       |
| search time from hours to seconds by surfacing only eligible, nearby, |
| matching donors.                                                      |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Data Privacy**                                                      |
|                                                                       |
| Moving from WhatsApp broadcast lists to a managed local+cloud         |
| database protects donor identities while still enabling urgent        |
| contact through secure Android Intents.                               |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Volunteerism & Recognition**                                        |
|                                                                       |
| Digital donation tracking combined with Thank-You notifications gives |
| donors tangible recognition --- encouraging repeat donations and      |
| building a culture of voluntary blood donation.                       |
+=======================================================================+
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **Rural Reach**                                                       |
|                                                                       |
| The app works with minimal internet (local Room DB). A future         |
| cloud-sync version can extend the network across districts and states |
| in India.                                                             |
+=======================================================================+
+-----------------------------------------------------------------------+

**Rakta-Vahini --- Because Every Second Counts**

Android App Development \| Kotlin + Firebase \| GenAI Healthcare Track
\| © 2025
