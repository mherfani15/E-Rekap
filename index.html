<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rekap Kegiatan</title>
    <style>
        /* CSS untuk Styling */
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f4f7f8;
        }
        .container {
            max-width: 800px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        h2 {
            color: #333;
            text-align: center;
            border-bottom: 2px solid #007bff;
            padding-bottom: 10px;
        }
        form {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 20px;
            padding: 15px;
            border: 1px solid #ddd;
            border-radius: 4px;
        }
        input[type="text"], input[type="date"], input[type="time"] {
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            flex-grow: 1; /* Biar input memanjang */
        }
        button {
            padding: 10px 15px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        button:hover {
            background-color: #0056b3;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 10px;
            text-align: left;
        }
        th {
            background-color: #e9ecef;
            color: #333;
        }
        .btn-hapus {
            background-color: #dc3545;
        }
        .btn-hapus:hover {
            background-color: #c82333;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>🗓️ Rekap Kegiatan Sub Kegiatan Kualitas Keluarga</h2>

    <form id="formKegiatan">
        <input type="text" id="inputKegiatan" placeholder="Nama Kegiatan" required>
        <input type="date" id="inputTanggal" required>
        <input type="time" id="inputWaktu" required>
        <button type="submit">Tambah Kegiatan</button>
    </form>

    <hr>

    <h3>Daftar Kegiatan</h3>
    <table>
        <thead>
            <tr>
                <th>No.</th>
                <th>Kegiatan</th>
                <th>Tanggal</th>
                <th>Waktu</th>
                <th>Aksi</th>
            </tr>
        </thead>
        <tbody id="tabelBody">
            </tbody>
    </table>
</div>

<script>
    // JavaScript untuk Logika Aplikasi
    const form = document.getElementById('formKegiatan');
    const inputKegiatan = document.getElementById('inputKegiatan');
    const inputTanggal = document.getElementById('inputTanggal');
    const inputWaktu = document.getElementById('inputWaktu');
    const tabelBody = document.getElementById('tabelBody');

    // 1. Fungsi untuk mendapatkan jadwal dari Local Storage
    function getJadwal() {
        // Ambil data dari localStorage, jika tidak ada, kembalikan array kosong
        const jadwalString = localStorage.getItem('jadwalKegiatan');
        return jadwalString ? JSON.parse(jadwalString) : [];
    }

    // 2. Fungsi untuk menyimpan jadwal ke Local Storage
    function saveJadwal(jadwal) {
        localStorage.setItem('jadwalKegiatan', JSON.stringify(jadwal));
    }

    // 3. Fungsi untuk menambahkan kegiatan baru
    form.addEventListener('submit', function(e) {
        e.preventDefault(); // Mencegah form submit biasa (reload halaman)
        
        const kegiatanBaru = {
            kegiatan: inputKegiatan.value,
            tanggal: inputTanggal.value,
            waktu: inputWaktu.value
        };

        const jadwal = getJadwal();
        jadwal.push(kegiatanBaru);
        saveJadwal(jadwal);
        
        // Reset form dan render ulang tabel
        form.reset();
        renderTabel();
    });

    // 4. Fungsi untuk menghapus kegiatan
    function hapusKegiatan(index) {
        let jadwal = getJadwal();
        
        // Konfirmasi sebelum menghapus
        if (confirm(`Yakin ingin menghapus kegiatan: "${jadwal[index].kegiatan}"?`)) {
            jadwal.splice(index, 1); // Hapus 1 elemen pada posisi 'index'
            saveJadwal(jadwal);
            renderTabel();
        }
    }

    // 5. Fungsi untuk menampilkan data ke dalam tabel
    function renderTabel() {
        const jadwal = getJadwal();
        tabelBody.innerHTML = ''; // Kosongkan isi tabel

        if (jadwal.length === 0) {
            tabelBody.innerHTML = '<tr><td colspan="5" style="text-align:center;">Belum ada kegiatan terjadwal.</td></tr>';
            return;
        }

        jadwal.forEach((item, index) => {
            const row = tabelBody.insertRow();
            
            // Kolom Nomor
            row.insertCell().textContent = index + 1;
            // Kolom Kegiatan
            row.insertCell().textContent = item.kegiatan;
            // Kolom Tanggal
            row.insertCell().textContent = item.tanggal;
            // Kolom Waktu
            row.insertCell().textContent = item.waktu;
            
            // Kolom Aksi (Tombol Hapus)
            const aksiCell = row.insertCell();
            const tombolHapus = document.createElement('button');
            tombolHapus.textContent = 'Hapus';
            tombolHapus.classList.add('btn-hapus');
            // Menambahkan event listener untuk tombol hapus
            tombolHapus.onclick = () => hapusKegiatan(index);
            aksiCell.appendChild(tombolHapus);
        });
    }

    // Panggil renderTabel saat halaman pertama kali dimuat
    document.addEventListener('DOMContentLoaded', renderTabel);

</script>

</body>
</html>
