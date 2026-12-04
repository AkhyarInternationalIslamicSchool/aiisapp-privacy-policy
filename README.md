# AIIS App Mobile

## Ringkasan Audit Data Safety

**Status audit:** berdasarkan source code yang tersedia pada 4 Desember 2026. Ini panduan pengisian, bukan pengganti pemeriksaan konfigurasi server produksi, SDK yang ikut dibundel, dan perjanjian dengan penyedia layanan.

### Arsitektur yang ditemukan

- Nama aplikasi: **AIIS App**, versi `1.10.0`; Android application ID: `com.anonymous.siswaapp`.
- Aplikasi dibuat dengan Expo/React Native. Autentikasi menggunakan akun sekolah dan API backend PHP; alur login memakai email/username dan password.
- Aplikasi menangani data profil, peran sekolah, data siswa/anak terkait, aktivitas sekolah, komentar/chat antar pengguna, reaksi, dan foto yang diunggah.
- Komentar/chat pada aplikasi ini adalah komunikasi sekolah antar pengguna, **bukan** percakapan dengan AI Agent atau LLM.
- Tidak ditemukan SDK atau endpoint OpenAI, Gemini, Anthropic, Groq, maupun layanan generative-AI lain dalam kode mobile/backend yang diperiksa. Karena itu tidak ada dasar untuk menyebut penyedia model, menjanjikan zero data retention, atau menyatakan bahwa prompt tidak dipakai untuk pelatihan. Bagian tersebut tidak berlaku untuk versi yang diaudit.
- Token sesi, sebagian data profil/preferensi, dan token notifikasi disimpan lokal menggunakan AsyncStorage. Konten aktivitas, komentar/chat, profil, dan foto dikirim ke backend; tidak ditemukan bukti bahwa riwayat chat disimpan hanya lokal.
- Token push Expo dan ID perangkat aplikasi disinkronkan ke backend. Fitur notifikasi menggunakan layanan Expo Push; verifikasi rantai pemrosesan dan kontrak layanan tetap diperlukan.
- Aplikasi meminta internet dan notifikasi. Manifest Android juga mendeklarasikan akses penyimpanan, mikrofon, system alert window, dan vibrasi. Kode yang diperiksa menggunakan galeri untuk memilih foto; penggunaan mikrofon dan system alert window belum teridentifikasi. Verifikasi permission final dari APK release dan hapus permission yang tidak diperlukan.
- Tidak ditemukan integrasi iklan atau analytics dalam dependency dan kode yang diperiksa. Pastikan pemeriksaan final juga mencakup SDK native/transitif.

### Jawaban Data Safety yang disarankan

| Pertanyaan / jenis data | Jawaban panduan | Dasar dan tindakan |
| --- | --- | --- |
| Apakah aplikasi mengumpulkan data pengguna? | **Yes** | Akun dan data sekolah dikirim ke API backend. |
| Personal info and account credentials | **Yes** | Nama, email/username, user/account ID, password credential, nomor telepon bila tersedia, peran, serta identitas/relasi siswa seperti NIS, kelas, dan informasi wali. Centang subjenis yang sesuai di formulir (termasuk User IDs and Other personal info where applicable) berdasarkan field yang benar-benar dikumpulkan di deployment. |
| Messages / konten pengguna | **Yes** | Aktivitas, komentar, chat sekolah, dan reaksi dikirim ke backend. |
| Photos and videos | **Yes** | Foto profil dan foto aktivitas dapat dipilih dari galeri lalu diunggah. |
| Device or other IDs | **Yes** | Token push Expo dan ID perangkat aplikasi dikirim untuk notifikasi. |
| App activity, diagnostics, financial info, precise location, contacts, calendar, health data | **No, berdasarkan kode yang diperiksa** | Pastikan tidak ada SDK atau fitur produksi lain yang mengumpulkan kategori ini. |
| Audio | **Belum dapat dijawab dengan aman** | Manifest mendeklarasikan `RECORD_AUDIO`, tetapi alur rekam/pemrosesan suara tidak ditemukan. Periksa permission APK final dan kode lengkap sebelum memilih No. |
| Apakah data dibagikan? | **Perlu klasifikasi berdasarkan penerima/kontrak** | Data tersedia ke pengguna sekolah yang berwenang; token push dikirim ke backend dan layanan Expo. Terapkan definisi Google Play untuk “sharing” dan status service provider pada konfigurasi/kontrak aktual. Jangan menebak. |
| Apakah data dienkripsi saat transit? | **Jangan pilih Yes sebelum verifikasi produksi** | URL default mobile di source menggunakan HTTP (`10.0.2.2`). `EXPO_PUBLIC_API_BASE_URL` dapat menggantinya. Pastikan URL release memakai HTTPS dan TLS valid untuk semua endpoint/upload sebelum mengklaim enkripsi transit. |
| Apakah pengguna dapat meminta penghapusan data? | **Permintaan manual tersedia; alur Google Play belum memadai** | Kode menampilkan kontak admin sekolah via WhatsApp dan endpoint hapus user hanya untuk admin. Tidak ditemukan penghapusan akun mandiri atau URL web publik untuk penghapusan. Tambahkan alur dalam aplikasi dan halaman web penghapusan sebelum menyatakan persyaratan account-deletion Google Play terpenuhi. |
| Iklan / analytics | **No, berdasarkan kode yang diperiksa** | Tidak ditemukan integrasi terkait; cek kembali dependency dan APK final. |
| AI prompts / model training | **Not applicable untuk build yang diperiksa** | Tidak ada integrasi AI. Jika fitur AI ditambahkan, audit ulang provider, jenis prompt, retensi, penggunaan untuk training, dan pengungkapan sebelum rilis. |

### Hal yang harus dibereskan sebelum publikasi

1. Isi email dukungan resmi pada kebijakan di bawah. Aplikasi saat ini menunjukkan nama pengembang **DicTech Interactive**, sedangkan brief menyebut **AIIS DEV**. Tetapkan operator/legal entity yang benar dan gunakan nama yang konsisten di Play Console, listing, aplikasi, serta kebijakan.
2. Verifikasi endpoint produksi menggunakan HTTPS. Jangan menerbitkan pernyataan enkripsi transit sebelum itu teruji.
3. Tetapkan dan dokumentasikan jadwal retensi backend, backup, foto, aktivitas, komentar/chat, serta proses penghapusan. Source code tidak menetapkan batas retensi menyeluruh.
4. Buat mekanisme penghapusan akun/data yang bisa diakses pengguna dan URL web publik untuk diajukan pada Google Play Console. Kebijakan di bawah menyediakan instruksi kontak, tetapi tidak menggantikan persyaratan alur dan tautan penghapusan Google Play.
5. Pastikan permission `RECORD_AUDIO` dan `SYSTEM_ALERT_WINDOW` benar-benar dibutuhkan, lalu cocokkan deklarasi Data Safety dengan APK release.
6. Konfirmasi dengan sekolah siapa yang bertindak sebagai pengendali data, siapa penyedia hosting/backend, lokasi pemrosesan, dan apakah ketentuan anak di wilayah distribusi telah dipenuhi.

## Privacy Policy

> **Publication checklist:** Replace `[OFFICIAL SUPPORT EMAIL]`; confirm whether the operator is AIIS DEV or DicTech Interactive; verify the production HTTPS statement and retention schedule; and publish a working account/data-deletion web page. The current app does not provide self-service account deletion, so this document alone does not satisfy Google Play's account-deletion requirements.

# Privacy Policy for AIIS App

**Effective date: December 4, 2026**

This Privacy Policy explains how **AIIS DEV** (the “Operator”; the operator name must be confirmed before publication) handles information when you use **AIIS App** (the “App”). The App supports school-related accounts, activities, communications, and notifications.

## 1. Information We Handle

Depending on your role and the features enabled by your school, the App may handle:

- **Account and profile information:** name, email address or username, password credentials, role, phone number, profile photo, and account/session identifiers.
- **School and student information:** teacher or staff identifiers, class and school details, student identifiers such as NIS, student names, parent/guardian details, and parent-child links supplied by the school or account holder.
- **User-generated content:** school activity descriptions, comments, in-app chat messages, reactions, and images attached to activities or profiles.
- **Device and notification information:** an app/device identifier and Expo push notification token, used to register the device and deliver notifications.
- **Information stored on your device:** session tokens and selected profile, account, and notification-preference data may be stored locally to keep the App working.

The App does not require precise location, contacts, financial information, or health information for the features identified in the reviewed source code. Do not submit sensitive personal information in messages or activity content unless your school specifically requires it and has an appropriate lawful basis.

## 2. How We Use Information

We use information to authenticate users; provide school accounts and role-based access; display and manage school activities, student/parent relationships, comments and chat; store uploaded profile and activity images; send relevant notifications; maintain account security; and respond to support or deletion requests.

## 3. School Communications and Service Providers

School activities and communications are processed by the App's backend and may be visible to the school personnel, parents, or other users authorized for the relevant class, activity, or account. The App also sends notification tokens to its backend and uses Expo Push services to support notifications. The Operator should identify its production hosting, storage, and notification providers and disclose any additional providers used by the released build.

We do not sell personal information. Whether a particular provider is a “service provider” or a recipient with whom data is “shared” depends on the actual service arrangement and applicable law.

## 4. AI Features and Automated Responses

The version of AIIS App reviewed for this Policy does **not** contain an identified AI Agent, large language model, or generative-AI API integration. Its chat and comments are school communications between users, not AI-generated conversations. The App therefore does not send prompts, voice recordings, or images to an AI model provider, and no AI model-training or zero-retention claim applies to this version.

If an AI feature is introduced, the Operator must update this Policy before enabling it to identify the AI provider, the prompt data sent, transmission protections, provider retention, and whether prompts may be used for model training. AI-generated answers, if introduced, may be inaccurate or incomplete and must not replace professional advice. Users should not submit passwords, PINs, confidential medical or financial information, or other sensitive data to an AI prompt.

## 5. Storage, Security, and Retention

Account, school, activity, comment/chat, and uploaded-image data are sent to and processed by the App backend. Some session and preference data is stored locally on the device. The reviewed source code does not establish a complete retention period for backend records, uploaded files, or backups. The Operator and participating school must define and follow a retention schedule; information should be retained only as long as needed for the purposes described here and applicable school or legal requirements.

We use reasonable safeguards appropriate to the information handled. The App's source has a development default API address using HTTP, while a production address can be configured separately. The Operator must confirm that every production API and image-upload connection uses valid HTTPS/TLS before claiming that information is encrypted in transit. No method of transmission or storage can be guaranteed completely secure.

## 6. Account and Data Deletion Requests

The App currently provides contact with the school administrator through WhatsApp at **+62 821-1099-2502**. To request deletion of an account or personal information, contact the school administrator and include the account email/username and the school name. Do not send your password. The administrator may need to verify your authority, particularly for information about a student.

The reviewed App does not provide a self-service account deletion flow. Account deletion in the backend is available to an administrator, not directly to an ordinary user. A request will be handled by the school/Operator under the applicable retention and legal requirements; some records may need to be retained where required by law or for legitimate school records. The Operator must publish a dedicated web page for account/data deletion and provide an in-App deletion request route before claiming full Google Play account-deletion compliance. The processing time and deletion of backups must be confirmed and stated by the Operator before publication.

For privacy questions, contact: **[OFFICIAL SUPPORT EMAIL]**. Replace this placeholder with a monitored address before publishing. The in-App support channel is the school administrator WhatsApp number above.

## 7. Children's Privacy

AIIS App is a school-support application intended for accounts authorized by a school, parents/guardians, teachers, and school administrators. It is not designed to invite children under 13 to create an account independently. Schools and parents may provide student information, including information about children, to support school activities and parent communication. The school or parent/guardian is responsible for ensuring that the information is provided with the required authority and notices.

If the App is made available for direct use by children under 13, or if applicable local law sets a different age threshold, the Operator must review the applicable child-privacy requirements and update this Policy and its consent practices before that use.

## 8. Your Choices and Rights

You may ask the school administrator to correct or delete information associated with your account, subject to school recordkeeping and legal requirements. You can manage notification permission through your device settings. Logging out removes authentication data stored by the App from the device; it does not by itself delete information already held by the backend.

## 9. Changes to This Policy

We may update this Policy when the App, its providers, or applicable requirements change. The revised date will be shown at the top of this document. Material changes should also be communicated through the App or another appropriate school channel.

## 10. Contact

Privacy contact: **[OFFICIAL SUPPORT EMAIL]**

School support: **WhatsApp +62 821-1099-2502**

Operator: **AIIS DEV (confirm legal/operator name before publication)**