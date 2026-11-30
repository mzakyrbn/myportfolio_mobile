# myportofolio_mobile

how to run: flutter run --dart-define=API_BASE_URL=https://muhammad-zaky53-myportofolio.pws.cs.ui.ac.id

tugas 7: tidak ada jawaban

tugas 8:
1. Navigation.push menambah halaman destinasi keatas navigation stack, sedangkan Navigator.pushReplacement mengganti navigasi yang paling atas dengan halaman destinasi, sehingga navigation stack tetap memiliki total isi yang sama. Navigator.pop mengambil halaman teratas dan menghapusnya dari navigation stack.
2. susunan scaffold, appbar, drawer menjaga konsistensi karena struktur utama widget selalu menggunakan format yang sama untuk semua halaman dan karena untuk setiap lapisan widget, attribut dan konfigurasi yang dimiliki oleh setiap halaman sama.
3. widget pengatur jarak dan widget penggulir digunakan untuk mengatur supaya jika terdapat konten yang melebihi besar screen menjadi scrollable konten supaya pengguna tetap dapat melihat kontennya secara utuh dalam format yang lain.
4. peran GlobalKey<FormState> digunakan untuk menyimpan key untuk mengakses suatu state dari sebuah widget, lalu validator() dan validate() adalah sebuah bagian dari state untuk FormState yang akan mengvalidasi isi field, atau state field. Contoh jika validator di-define untuk menolak field yang empty adalah sebuah empty field, untuk string contohnya adalah "".

tugas 9:
1. @JsonSerializable(fieldRename: FieldRename.snake) dan @JsonKey(includeToJson: false) digunakan agar pengiriman data dari flutter ke django backend tidak memasukkan key atau id suatu objek karena semua pembuatan id atau key diserahkan kepada DRF backend dan tidak pada flutter
2. future harus diinisialisasi ke dalam initState() karena future hanya perlu dipanggil sekali untuk state saat itu, jika diletakkan di build(), future dapat dipanggil secara berkali-kali sehingga data selalu terload ketika rebuilding. apiclient mengembalikan api_exception untuk membuat konten halaman yang informatif terhadap user 
3. token authentication digunakan oleh flutter karena flutter merupakan bagian frontend dari app tersebut sehingga token digunakan untuk memastikan bahwa request ke backend hanya berasal dari halaman yang resmi. sedangkan session authentication digunakan oleh DRF backend karena yang memegang kendali terhadap data adalah backend sehingga session authentication dapat dilakukan dengan sederhana
4. build menjalankan sebuah workflow yang sudah dibuat oleh seseorang pada sebuah repo di github dengan beberapa setup untuk memastikan workflow very_good berjalan dengan benar. lalu build apk menyiapkan depedency untuk membuat apk file seperti menyediakan environtment yang tepat, menginstall depedencies, menajalankan build runner, dan lainnya. hal ini juga menjadi sebab kenapa file hasil build runner tidak push ke remote repo karena workflow pada main.yaml akan mengeksekusi build runner untuk mereka sendiri.

ai disclosure: use ai to validating my answer and asking for some info about the topic without asking the direct answer