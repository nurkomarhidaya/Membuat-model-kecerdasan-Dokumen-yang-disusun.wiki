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




