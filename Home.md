Welcome to the Membuat-model-kecerdasan-Dokumen-yang-disusun wiki!

Jika Anda telah membuat dan melatih model kustom di Azure AI Document Intelligence, Anda dapat menggabungkannya menjadi satu model komposit dan menerbitkannya sebagai satu layanan. Model komposit membantu ketika ada beberapa versi formulir yang digunakan atau saat pengguna merasa kesulitan untuk melacak model yang benar untuk setiap formulir. Mereka juga dapat membantu ketika Anda ingin pelanggan mengunggah berbagai jenis dokumen ke satu lokasi untuk analisis dan Anda tidak tahu jenis mana yang diunggah.

Anda bekerja untuk perusahaan yang melakukan jajak pendapat untuk perusahaan swasta dan partai politik. Peserta mengirimkan tanggapan mereka sebagai formulir kertas atau sebagai PDF online. Untuk setiap jajak pendapat yang Anda lakukan, responden dapat melengkapi hingga tiga jenis formulir yang berbeda, tetapi Anda ingin menganalisisnya dengan satu layanan. Anda ingin membuat layanan AI yang dapat mengenali ketiga jenis formulir ini dan menerapkan analisis yang berbeda untuk masing-masing. Ketiga jenis formulir masing-masing memiliki serangkaian bidang berbeda yang ingin Anda ekstrak.

Di sini, Anda akan mempelajari cara menggunakan model komposit untuk menangani beberapa jenis formulir dan menganalisisnya dengan model kustom yang berbeda dalam satu layanan.

# Tujuan pembelajaran

Di akhir modul ini, Anda akan dapat:
* Jelaskan masalah bisnis yang akan Anda gunakan untuk memecahkan model yang disusun.
* Buat model yang disusun yang dapat menganalisis formulir dalam berbagai format.

# Memahami model yang disusun

Model yang disusun di Azure AI Document Intelligence memungkinkan pengguna mengirimkan formulir ketika mereka tidak tahu model mana yang terbaik untuk digunakan.

Di perusahaan jajak pendapat Anda, Anda sering mengubah versi formulir yang Anda gunakan untuk mengumpulkan data dari responden. Saat pengguna mengirimkan formulir ini untuk dianalisis, terkadang mereka memilih model kustom yang salah. Anda ingin menemukan cara bagi mereka untuk mengirimkan formulir tanpa harus menentukan versi model.

Di sini, Anda akan mempelajari bagaimana model yang disusun dapat membantu mengirim formulir ke model kustom yang benar secara otomatis.

## Apa itu model yang disusun?

Saat Anda memiliki formulir dengan format yang tidak biasa atau unik, Anda dapat membuat dan melatih model kustom Anda sendiri di Azure AI Document Intelligence. Model kustom dapat menyediakan ekstraksi kolom untuk data yang unik untuk formulir Anda dan menghasilkan data yang ditargetkan ke aplikasi bisnis unik Anda.

Anda dapat membuat model kustom dari dua jenis:

* Model templat kustom. Gunakan model templat kustom saat formulir Anda memiliki templat visual yang konsisten. Pemformatan dan tata letak harus konsisten di semua contoh formulir yang telah diisi.
* Model saraf kustom. Gunakan model saraf kustom saat formulir Anda kurang konsisten, semi-terstruktur, atau tidak terstruktur.

Anda dapat membuat ratusan model kustom dalam satu sumber daya Azure AI Document Intelligence. Saat Anda mengirim formulir untuk dianalisis, Anda harus menentukan identitas model yang ingin Anda gunakan dalam permintaan:

C#
```
// Create an Azure AI Document Intelligence client
string endpoint = "<endpoint>";
string apiKey = "<apiKey>";
var credential = new AzureKeyCredential(apiKey);
var client = new DocumentAnalysisClient(new Uri(endpoint), credential);

// Specify the model to use
string modelId = "<modelId>";

// Specify the file to analyze
Uri fileUri = new Uri("<fileUri>");

// Call the model
AnalyzeDocumentOperation operation = await client.StartAnalyzeDocumentFromUriAsync(modelId, fileUri);
```

Jika Anda memiliki banyak model khusus, mungkin sulit untuk melacaknya dan menentukan model yang tepat dalam permintaan. Anda mungkin juga telah menggunakan banyak bentuk yang sedikit berbeda untuk mengumpulkan data.

Misalnya, misalkan Anda telah mengikuti survei mingguan terhadap pemilih selama setahun terakhir. Pada saat itu, Anda telah merevisi formulir dua kali dengan tata letak baru dan Anda telah melatih model templat kustom terpisah untuk setiap versi. Formulir baru tidak selalu didistribusikan ke semua surveyor Anda dengan cepat, sehingga ada campuran versi formulir di setiap survei mingguan.

Dalam situasi seperti ini, model yang disusun dapat membantu. Model yang disusun terdiri dari beberapa model kustom. Saat Anda mengirimkan formulir untuk analisis, Azure AI Document Intelligence mengkategorikannya dan memilih model kustom terbaik untuk digunakan untuk analisis. Kategorisasi ini berarti Anda tidak perlu melacak sendiri model kustom yang benar dan menentukannya dalam permintaan.

## Menggunakan model yang Tersusun

Setelah Anda membuat satu set model khusus, Anda harus merakitnya menjadi model yang disusun. Anda dapat melakukannya di Antarmuka Pengguna Grafis (GUI) dengan menggunakan Azure AI Document Intelligence Studio, atau dengan menggunakan metode dalam kode kustom.StartCreateComposedModelAsync()

Kirimkan formulir untuk analisis dengan cara yang sama seperti yang Anda lakukan untuk model kustom masing-masing. Ingatlah untuk menentukan ID model dari model yang disusun.

Dalam hasil dari model yang disusun, Anda dapat menentukan model kustom mana yang telah digunakan untuk analisis dengan memeriksa bidang.docType

Jumlah model kustom yang dapat Anda buat dalam sumber daya Azure AI Document Intelligence bergantung pada jenis formulir kustom yang Anda gunakan dan tingkat Anda:

![image](https://github.com/user-attachments/assets/94152588-e009-4447-af55-dd099cf027d5)

Jumlah maksimum model kustom yang dapat ditambahkan ke satu model yang disusun adalah 100.

## Kompatibilitas model kustom

Ada beberapa batasan pada model yang dapat ditambahkan ke model yang sama:

* Model template kustom dapat disusun dengan model template kustom lainnya di seluruh versi API 3.0 dan 2.1.
* Model saraf kustom dapat disusun dengan model saraf kustom lainnya.
* Model saraf kustom tidak dapat disusun dengan model templat kustom

Pelajari lebih lanjut
* [Model kustom yang disusun](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-composed-models)
* [Contoh kode - Komposisi model](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/formrecognizer/Azure.AI.FormRecognizer/samples/Sample_ModelCompose.md)

# Merakit model yang disusun

Anda dapat membuat model yang disusun dengan merakit model kustom di Azure AI Document Intelligence atau dalam kode Anda sendiri.

Di perusahaan jajak pendapat Anda, Anda ingin membuat model yang disusun yang akan mengkategorikan dan menganalisis dengan benar semua versi formulir jajak pendapat politik utama Anda. Anda perlu tahu cara menyusun model.

Di sini, Anda akan mempelajari cara membuat model yang disusun.

# Membuat model yang disusun di Document Intelligence Studio

Sebelum mulai membuat model yang disusun, Anda memerlukan:

* Sumber daya Azure AI Document Intelligence di langganan Azure Anda.
* Sekumpulan model kustom, dilatih dan diberi label, yang ingin Anda tambahkan ke model yang disusun.

Jika Anda lebih suka menggunakan Antarmuka Pengguna Grafis (GUI), Anda dapat membuat model yang disusun di Azure AI Document Intelligence Studio:

1. Di [Azure AI Document Intelligence Studio](https://formrecognizer.appliedai.azure.com/studio), di halaman beranda, pilih Model kustom.
2. Di bawah Proyek Saya, pilih salah satu model kustom, lalu di navigasi kiri, pilih Model.
3. Dalam daftar Model, pilih semua model yang ingin Anda sertakan dalam model yang baru disusun, lalu pilih Tulis

![image](https://github.com/user-attachments/assets/081b6a8e-e48b-4890-a325-2954264274ec)

4. Dalam dialog Tulis model baru, masukkan ID Model dan Deskripsi untuk model yang disusun, lalu pilih Tulis.

# Membuat model yang disusun dalam kode

Jika Anda menggunakan salah satu Azure AI Document Intelligence SDK untuk membuat model yang disusun dengan mengeksekusi kode, Anda harus mulai dengan membuat instans objek, dan menghubungkannya ke Azure AI Document Intelligence dengan titik akhir dan kunci API-nya:DocumentModelAdministrationClient

C#

```
string endpoint = "<endpoint>";
string apiKey = "<apiKey>";
var credential = new AzureKeyCredential(apiKey);
var client = new DocumentModelAdministrationClient(new Uri(endpoint), credential);
```

Untuk membuat model yang disusun, kumpulkan ID model dari semua model kustom dalam , lalu teruskan daftar tersebut ke metode:ListStartCreateComposedModelAsync()

C#
```
List<string> modelIds = new List<string>()
{
    firstCustomModel.ModelId,
    secondCustomModel.ModelId,
    thirdCustomModel.ModelId,
};

BuildModelOperation operation = await client.StartCreateComposedModelAsync(modelIds, modelDescription: "Composed model example");
Response<DocumentModel> operationResponse = await operation.WaitForCompletionAsync();
```

Setelah model yang disusun dibuat, Anda dapat mengirim formulir ke formulir untuk dianalisis menggunakan kode yang sama yang akan Anda gunakan untuk mengirim formulir ke model kustom lainnya. Ingatlah untuk menentukan ID model model yang disusun dalam panggilan Anda.

Dalam hasilnya, gunakan properti untuk menentukan model kustom konstituen yang digunakan untuk menganalisis setiap dokumen.docType

## Pelajari lebih lanjut
* [Menyusun model kustom](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-composed-models)


# Latihan: Membuat model yang disusun

Dalam latihan ini, Anda akan membuat dan melatih dua model kustom yang menganalisis formulir pajak yang berbeda. Kemudian, Anda akan membuat model yang disusun yang mencakup kedua model kustom ini. Anda akan menguji model dengan mengirimkan formulir dan Anda akan memeriksa apakah model tersebut mengenali jenis dokumen dan bidang berlabel dengan benar.

## Jalankan Cloud Shell

Untuk memulai latihan, mari sambungkan ke Cloud Shell, yang akan Anda gunakan untuk menjalankan skrip penyiapan:

1. Di [portal Microsoft Azure](https://portal.azure.com/learn.docs.microsoft.com), pilih tombol [>_] (Cloud Shell) di bagian atas halaman di sebelah kanan kotak pencarian. Ini akan membuka panel Cloud Shell di bagian bawah portal.

![image](https://github.com/user-attachments/assets/96c92856-ab3c-4876-965f-bca513a1faae)

2. Pertama kali membuka Cloud Shell, Anda mungkin diminta untuk memilih jenis shell yang ingin Anda gunakan (Bash atau PowerShell). Pilih Bash. Jika Anda tidak melihat opsi ini, lewati langkahnya.
3. Jika Anda diminta untuk membuat penyimpanan untuk Cloud Shell, pastikan langganan Anda ditentukan dan pilih Buat penyimpanan. Kemudian tunggu satu menit atau lebih hingga penyimpanan dibuat.
4. Pastikan jenis shell yang ditunjukkan di kiri atas panel Cloud Shell dialihkan ke Bash. Jika PowerShell, beralih ke Bash dengan menggunakan menu drop-down.
5. Tunggu Bash dimulai.

## Menyiapkan sumber daya

Kita akan menggunakan skrip untuk membuat sumber daya Azure AI Document Intelligence, akun penyimpanan dengan formulir sampel, dan grup sumber daya:

1. Di Cloud Shell, untuk mengkloning repositori kode, masukkan perintah ini:

Bash
```
rm -r doc-intelligence -f
git clone https://github.com/MicrosoftLearning/mslearn-ai-document-intelligence doc-intelligence
```

Jika Anda baru-baru ini menggunakan perintah ini di lab lain untuk mengkloning repositori doc-intelligence, Anda dapat melewati langkah ini.

2. Ubah direktori 03-composed-model lalu jalankan skrip penyiapan:

Bash
```
cd doc-intelligence/Labfiles/03-composed-model/
bash setup.sh
```

## Membuat model kustom 1040 Formulir

Untuk membuat model yang disusun, pertama-tama kita harus membuat dua atau lebih model kustom. Untuk membuat model kustom pertama:

1. Di tab browser baru, mulai [Azure AI Document Intelligence Studio](https://formrecognizer.appliedai.azure.com/studio).
2. Gulir ke bawah, lalu di bawah Model kustom, pilih Model kustom.
3. Jika Anda diminta untuk masuk ke akun Anda, gunakan kredensial Azure Anda.
4. Jika Anda ditanya sumber daya Azure AI Document Intelligence mana yang akan digunakan, pilih langganan dan nama sumber daya yang Anda gunakan saat membuat sumber daya Azure AI Document Intelligence.
5. Di bawah Proyek Saya, pilih + Buat proyek.
6. Di kotak teks Nama proyek, ketik 1040 Formulir, lalu pilih Lanjutkan.
7. Pada halaman Mengonfigurasi sumber daya layanan, dalam daftar drop-down Langganan, pilih langganan Azure Anda.
8. Dalam daftar drop-down Grup sumber daya, pilih DocumentIntelligenceResources.
9. Dalam daftar drop-down Azure AI Document Intelligence atau Azure AI Service Resource, pilih DocumentIntelligence
10. Dalam daftar drop-down versi API, pastikan 2022-06-30-preview dipilih, lalu pilih Lanjutkan.

![image](https://github.com/user-attachments/assets/0a6e8a06-136b-45f8-ae9f-99a7e07625f0)

11. Pada halaman Mengonfigurasi sumber data pelatihan, dalam daftar drop-down Langganan, pilih langganan Azure Anda.
12. Dalam daftar drop-down Grup sumber daya, pilih DocumentIntelligenceResources.
13. Dalam daftar drop-down Akun penyimpanan, pilih satu-satunya akun penyimpanan yang tercantum.
14. Dalam daftar drop-down kontainer blob, pilih 1040examples, lalu pilih Lanjutkan.

![image](https://github.com/user-attachments/assets/41c6ad27-b398-47a9-a6b5-e3eb1337037c)

15. Di halaman Tinjau dan buat, pilih Buat proyek.

## Beri label model kustom 1040 Forms

Sekarang, mari kita beri label bidang dalam contoh formulir:

1. Di halaman Data label, di kanan atas halaman, pilih +, lalu pilih Bidang.

![image](https://github.com/user-attachments/assets/6a679b9a-842f-4a45-9f4d-56eab3aee831)

2. Ketik FirstName lalu tekan .Enter
3. Dalam dokumen, pilih John, lalu pilih FirstName.

![image](https://github.com/user-attachments/assets/434bb4be-fa96-4fe3-a5d0-6a1672ccb89d)

4. Di kanan atas halaman, pilih +, lalu pilih Bidang.
5. Ketik LastName lalu tekan .Enter
6. Dalam dokumen, pilih Doe, lalu pilih LastName.
7. Di kanan atas halaman, pilih +, lalu pilih Bidang.
8. Ketik Kota lalu tekan .Enter
9. Dalam dokumen, pilih Los Angeles lalu pilih Kota.
10. Di kanan atas halaman, pilih +, lalu pilih Bidang.
11. Ketik State lalu tekan .Enter
12. Dalam dokumen, pilih CA lalu pilih Status.
13. Ulangi proses pelabelan untuk formulir yang tersisa dalam daftar di sebelah kiri. Beri label empat bidang yang sama: Nama Depan, Nama Belakang, Kota, dan Negara Bagian.

> Untuk tujuan latihan ini, kami hanya menggunakan lima contoh formulir dan hanya memberi label empat bidang. Dalam model dunia nyata, Anda harus menggunakan sampel sebanyak mungkin untuk memaksimalkan akurasi dan keyakinan prediksi Anda. Anda juga harus memberi label pada semua bidang yang tersedia dalam formulir, bukan hanya empat bidang.

## Melatih model kustom 1040 Formulir

Sekarang setelah formulir sampel diberi label, kita dapat melatih model kustom pertama:

1. Di Azure AI Document Intelligence Studio, pilih Latih.
2. Dalam dialog Melatih model baru, di kotak teks ID Model, ketik 1040FormsModel.
3. Dalam daftar drop-down Mode build, pilih Templat, lalu pilih Latih.
4. Dalam dialog Pelatihan sedang berlangsung, pilih Buka Model.


## Membuat model kustom Formulir 1099

Sekarang, Anda harus membuat model kedua, yang akan Anda latih pada contoh formulir pajak 1099:

1. Di Azure AI Document Intelligence Studio, pilih Model kustom.
2. Di bawah Proyek Saya, pilih + Buat proyek.
3. Di kotak teks Nama proyek, ketik 1099 Formulir, lalu pilih Lanjutkan.
4. Pada halaman Mengonfigurasi sumber daya layanan, dalam daftar drop-down Langganan, pilih langganan Azure Anda.
5. Dalam daftar drop-down Grup sumber daya, pilih DocumentIntelligenceResources.
6. Dalam daftar drop-down Azure AI Document Intelligence atau Azure AI Service Resource, pilih DocumentIntelligence
7. Dalam daftar drop-down versi API, pastikan 2022-06-30-preview dipilih, lalu pilih Lanjutkan.

![image](https://github.com/user-attachments/assets/b20aacae-e746-4aed-ba46-e59c63739886)

8. Pada halaman Mengonfigurasi sumber data pelatihan, dalam daftar drop-down Langganan, pilih langganan Azure Anda.
9. Dalam daftar drop-down Grup sumber daya, pilih DocumentIntelligenceResources.
10. Dalam daftar drop-down Akun penyimpanan, pilih satu-satunya akun penyimpanan yang tercantum.
11. Dalam daftar drop-down kontainer blob, pilih 1099examples, lalu pilih Lanjutkan.
12. Di halaman Tinjau dan buat, pilih Buat proyek.

## Beri label model kustom 1099 Forms

Sekarang, beri label contoh formulir dengan beberapa bidang:

1. Di halaman Data label, di kanan atas halaman, pilih +, lalu pilih Bidang.
2. Ketik FirstName lalu tekan .Enter
3. Dalam dokumen, pilih John, lalu pilih FirstName.
4. Di kanan atas halaman, pilih +, lalu pilih Bidang.
5. Ketik LastName lalu tekan .Enter
6. Dalam dokumen, pilih Doe, lalu pilih LastName.
7. Di kanan atas halaman, pilih +, lalu pilih Bidang.
8. Ketik Kota lalu tekan .Enter
9. Dalam dokumen, pilih New Haven lalu pilih Kota.
10. Di kanan atas halaman, pilih +, lalu pilih Bidang.
11. Ketik State lalu tekan .Enter
12. Dalam dokumen, pilih CT lalu pilih Status.
13. Ulangi proses pelabelan untuk formulir yang tersisa dalam daftar di sebelah kiri. Beri label empat bidang yang sama: Nama Depan, Nama Belakang, Kota, dan Negara Bagian.

## Melatih model kustom 1099 Formulir

Anda sekarang dapat melatih model kustom kedua:

1. Di Azure AI Document Intelligence Studio, pilih Latih.
2. Dalam dialog Melatih model baru, di kotak teks ID Model, ketik 1099FormsModel.
3. Dalam daftar drop-down Mode build, pilih Templat, lalu pilih Latih.
4. Dalam dialog Pelatihan sedang berlangsung, pilih Buka Model.
5. Proses pelatihan bisa memakan waktu beberapa menit. Segarkan browser sesekali hingga kedua model menampilkan status berhasil.

## Membuat dan merakit model yang disusun

Dua model khusus, yang menganalisis formulir pajak 1040 dan 1099, sekarang selesai. Anda dapat melanjutkan untuk membuat model yang disusun:

1. Di halaman Model Kecerdasan Dokumen Azure AI, pilih 1040FormsModel dan 1099FormsModel.
2. Di bagian atas daftar model, pilih Tulis.

![image](https://github.com/user-attachments/assets/9ad71b9c-3998-47e0-9ae7-f3dcb03b551b)

3. Dalam dialog Tulis model baru, di kotak teks ID Model, ketik TaxFormsModel lalu pilih Tulis. Azure AI Document Intelligence membuat model yang disusun dan menampilkannya dalam daftar model kustom:

## Gunakan model yang disusun

Sekarang setelah model yang disusun selesai, mari kita uji dengan contoh formulir:

1. Di [portal Microsoft Azure](https://portal.azure.com/learn.docs.microsoft.com), pilih Semua sumber daya, lalu pilih akun penyimpanan formsrecstorage<xxxxx>, di mana <xxxxx> adalah angka acak.
2. Di bawah Penyimpanan data, pilih Kontainer, lalu pilih TestDoc.
3. Di sebelah kanan f1040_7.pdf, pilih ... lalu pilih Unduh.
4. Simpan dokumen PDF ke komputer lokal Anda dan catat lokasi yang disimpan.
5. Di Azure AI Document Intelligence Studio, pilih TaxFormsModel, lalu pilih Uji.
6. Pilih + Tambahkan, lalu telusuri ke lokasi tempat Anda menyimpan dokumen PDF.
7. Pilih f1040_7.pdf, lalu pilih Buka.
8. Pilih Analisis. Azure AI Document Intelligence menganalisis formulir dengan menggunakan model yang disusun.

![image](https://github.com/user-attachments/assets/d037f898-3e35-4dca-880f-631190e1630b)

9. Dokumen yang Anda analisis adalah contoh formulir pajak 1040. Periksa properti DocType untuk melihat apakah model kustom yang benar telah digunakan. Periksa juga nilai FirstName, LastName, City, dan State yang diidentifikasi oleh model.

## Bersihkan sumber daya latihan

Sekarang setelah Anda melihat cara kerja model yang disusun, mari kita hapus sumber daya yang Anda buat di langganan Azure Anda.

1. Di [portal Microsoft Azure](https://portal.azure.com/learn.docs.microsoft.com), pilih Grup sumber daya.
2. Dalam daftar grup sumber daya, pilih DocumentIntelligenceResources, lalu pilih Hapus grup sumber daya.
3. Dalam kotak teks KETIK NAMA GRUP SUMBER DAYA, ketik DocumentIntelligenceResources lalu pilih Hapus untuk menghapus sumber daya Document Intelligence dan akun penyimpanan.

## Pelajari lebih lanjut
* [Menyusun model kustom](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-composed-models)
* [Bangun himpunan data pelatihan Anda untuk model kustom](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/how-to-guides/build-custom-model-v3)

![image](https://github.com/user-attachments/assets/2aa6008b-495e-4bed-8886-beccf2b05f1d)

## Ringkasan

Jika Anda telah membuat beberapa model kustom di Azure AI Document Intelligence, mungkin sulit untuk menentukan model terbaik untuk digunakan saat Anda mengirimkan formulir atau dokumen untuk dianalisis. Azure AI Document Intelligence dapat membantu dalam hal ini jika Anda membuat model yang disusun dari dua atau beberapa model kustom. Saat Anda mengirimkan formulir ke model yang disusun, Forms Analyzer secara otomatis mengklasifikasikannya dan menentukan model kustom terbaik untuk digunakan untuk analisis.

Sekarang setelah Anda menyelesaikan modul ini, Anda dapat:

* Jelaskan masalah bisnis yang akan Anda gunakan untuk memecahkan model yang disusun.
* Buat model yang disusun yang dapat menganalisis formulir dalam berbagai format.

## Pelajari lebih lanjut

* [Model kustom yang disusun](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-composed-models)
* [Bangun himpunan data pelatihan Anda untuk model kustom](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/how-to-guides/build-a-custom-model)

