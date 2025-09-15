# 🎣 Sistem Pencatatan Aktivitas Memancing

## 📌 Deskripsi
Program ini adalah aplikasi sederhana berbasis Java untuk mencatat aktivitas memancing. Struktur program ini dibagi ke dalam tiga package utama, yaitu model, service, dan main.

<img width="306" height="181" alt="image" src="https://github.com/user-attachments/assets/76e2043a-fe2b-41e9-a096-bbe6539a3457" />

- **`main`** → berisi class entry point (`MainApp`) untuk menampilkan menu.  
- **`model`** → berisi struktur data (`Aktivitas`) dengan atribut dan constructor.  
- **`service`** → berisi logika CRUD (`AktivitasService`) menggunakan `ArrayList`.

Saat program pertama kali dijalankan, eksekusi dimulai dari class MainApp yang ada di package main. Program langsung menampilkan menu utama kepada user. Menu ini ditampilkan secara berulang dengan perulangan sehingga user bisa memilih lebih dari satu operasi sampai akhirnya memilih keluar.
Fitur yang tersedia:
- Tambah data aktivitas memancing
- Lihat daftar aktivitas
- Ubah data aktivitas
- Hapus data aktivitas
- Cari aktivitas berdasarkan lokasi atau hasil tangkapan
- Keluar dari program
<img width="328" height="114" alt="image" src="https://github.com/user-attachments/assets/d7cf76c7-655f-40e2-b108-62da096e3619" />

Jika user memilih untuk menambah aktivitas, program akan meminta input data seperti id, lokasi memancing, tanggal, dan hasil tangkapan. Data tersebut digunakan untuk membuat objek baru dari class Aktivitas yang ada di package model, lalu disimpan ke dalam ArrayList melalui method di AktivitasService.

<img width="404" height="83" alt="image" src="https://github.com/user-attachments/assets/5784cf54-9c76-45de-9ea7-184316f5a250" />

Apabila user memilih untuk menampilkan aktivitas, program akan memanggil method yang menampilkan seluruh data yang ada di dalam ArrayList. Data ditampilkan menggunakan perulangan agar seluruh aktivitas bisa terlihat.
<img width="585" height="59" alt="image" src="https://github.com/user-attachments/assets/8af0cd9f-e153-4d8e-8f90-3a402d20d77f" />

Jika user memilih untuk mengubah data, program akan meminta ID aktivitas yang ingin diubah. Setelah data ditemukan, user diminta memasukkan data baru, lalu perubahan disimpan kembali ke dalam ArrayList.
<img width="585" height="131" alt="image" src="https://github.com/user-attachments/assets/52fccde5-d96a-4ea2-9283-caeb387d9065" />

Hasilnya akan seperti dibawah ini.

<img width="582" height="54" alt="image" src="https://github.com/user-attachments/assets/917a602c-ba28-49f5-a353-8ead6a30d7f8" />

Untuk menghapus data, alurnya mirip dengan mengubah, yaitu program meminta ID aktivitas, kemudian data dengan ID tersebut dihapus dari ArrayList.

<img width="572" height="86" alt="image" src="https://github.com/user-attachments/assets/90499273-16ab-484b-a510-20d8c7ef71d6" />

Program juga menyediakan fitur pencarian. User diminta memasukkan kata kunci, lalu sistem akan menampilkan aktivitas yang cocok berdasarkan lokasi atau hasil tangkapan.
Sebelum itu, buat dahulu data baru karena data sebelumnya dihapus.
<img width="563" height="79" alt="image" src="https://github.com/user-attachments/assets/958ae7f3-fdc2-458e-beee-ac82a39dfb79" />

Lalu, setelah memasukkan kata kunci, misalnya disini memasukkan kata kunci ikan yang didapat maka sistem akan menampilkan aktivitas berdasarkan hasil tangkapan.

<img width="622" height="61" alt="image" src="https://github.com/user-attachments/assets/90576be3-f4da-425d-9428-06b4732589f5" />

 Setiap selesai melakukan sebuah operasi, program akan kembali lagi ke menu utama, dan proses ini terus berulang sampai user memilih menu keluar. Saat memilih keluar, program akan berhenti dan eksekusi selesai

<img width="291" height="55" alt="image" src="https://github.com/user-attachments/assets/0d5e5a26-48b0-4be0-a178-75e92d4fc5d6" />


