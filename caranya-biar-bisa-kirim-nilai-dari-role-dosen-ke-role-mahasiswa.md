Bagaimana cara dosen memberikan nilai ke mahasiswa, dan nilai nya di tampilkan di mahasiswa yang bersangkutan?

Berikut adalah langkah-langkah teknis yang perlu diikuti untuk sistem penilaian dokumen akhir dan proposal oleh dosen, serta bagaimana nilai tersebut ditampilkan kepada mahasiswa menggunakan Laravel.

### 1. **Dosen Memberikan Nilai ke Mahasiswa**

#### **Route:**

* **Route `dosen.nilai-dokumen-akhir.store`** digunakan untuk menyimpan nilai dokumen akhir mahasiswa oleh dosen.
* **Route `dosen.nilai-proposal.store`** digunakan untuk menyimpan nilai proposal mahasiswa oleh dosen.

#### **Langkah-Langkah Penilaian:**

1. **Halaman Input Nilai (Create)**

   * Dosen mengakses halaman untuk menambahkan nilai pada dokumen akhir atau proposal yang sudah direview.
   * Pada halaman ini, dosen memilih dokumen akhir atau proposal yang ingin dinilai.
   * Dosen mengisi grade dan keterangan untuk nilai tersebut.
   * Nilai disimpan pada database melalui metode `store()` di controller.

2. **Validasi**

   * Sebelum menyimpan, sistem memvalidasi apakah dokumen atau proposal sudah memiliki nilai sebelumnya. Jika sudah, dosen tidak bisa menambah nilai lagi.

3. **Penyimpanan Nilai**

   * Nilai disimpan di tabel `nilais`, dengan relasi ke `dokumen_akhir` atau `proposal`, dan mengaitkan dengan dosen yang memberikan nilai.

4. **Notifikasi kepada Mahasiswa**

   * Setelah nilai berhasil disimpan, sistem mengirimkan notifikasi kepada mahasiswa yang bersangkutan melalui `NotifyHelper::send()`.
   * Mahasiswa akan diberitahukan bahwa nilai dokumen akhir atau proposal mereka sudah ditambahkan dan bisa dilihat pada halaman nilai mereka.

#### **Kode Controller:**

* **`NilaiDokumenAkhirController::store()`** - untuk menyimpan nilai dokumen akhir
* **`NilaiProposalController::store()`** - untuk menyimpan nilai proposal

```php
public function store(Request $request)
{
    $request->validate([
        'dokumen_akhir_id' => 'required|exists:dokumen_akhirs,id',
        'grade' => 'required|string',
        'keterangan' => 'nullable|string',
    ]);

    $dokumenAkhir = DokumenAkhir::findOrFail($request->dokumen_akhir_id);

    // Validasi status dokumen
    if ($dokumenAkhir->status == 'pending') {
        return redirect()->back()->withErrors(['dokumen_akhir_id' => 'Dokumen akhir ini masih pending, harap review terlebih dahulu.'])->withInput();
    }

    // Cek apakah dokumen sudah memiliki nilai
    if (Nilai::where('dokumen_akhir_id', $request->dokumen_akhir_id)->exists()) {
        return redirect()->back()->withErrors(['dokumen_akhir_id' => 'Dokumen akhir ini sudah memiliki nilai.'])->withInput();
    }

    // Menyimpan nilai
    Nilai::create([
        'dokumen_akhir_id' => $request->dokumen_akhir_id,
        'dosen_id' => Auth::id(),
        'grade' => $request->grade,
        'keterangan' => $request->keterangan,
    ]);

    // Kirim notifikasi ke mahasiswa
    NotifyHelper::send(
        $dokumenAkhir->mahasiswa_id,
        'Nilai Dokumen Akhir',
        'Dosen telah memberikan nilai untuk dokumen akhir Anda.',
        route('mahasiswa.nilai.index')
    );

    return redirect()->route('dosen.nilai-dokumen-akhir.index')->with('success', 'Nilai dokumen akhir berhasil ditambahkan.');
}
```

### 2. **Menampilkan Nilai untuk Mahasiswa**

#### **Route:**

* **Route `mahasiswa.nilai.index`** digunakan untuk menampilkan daftar nilai yang diterima oleh mahasiswa.

#### **Langkah-Langkah Menampilkan Nilai:**

1. **Halaman Nilai Mahasiswa**

   * Mahasiswa mengakses halaman untuk melihat nilai yang diberikan oleh dosen.
   * Nilai untuk dokumen akhir dan proposal ditampilkan dalam tabel, dengan informasi seperti judul dokumen atau proposal, grade, dan keterangan.

2. **Relasi antara Nilai dan Mahasiswa**

   * Di controller `NilaiMahasiswaController`, data nilai diambil berdasarkan relasi antara mahasiswa dan nilai (baik untuk dokumen akhir maupun proposal).
   * Nilai yang tampil hanya yang relevan dengan mahasiswa yang sedang login (menggunakan `Auth::id()` untuk mendapatkan ID mahasiswa yang sedang login).

3. **Detail Nilai**

   * Mahasiswa bisa melihat detail lebih lanjut mengenai nilai yang diberikan dengan mengklik link "Detail" pada setiap baris nilai.

#### **Kode Controller:**

* **`NilaiMahasiswaController::index()`** - untuk menampilkan daftar nilai yang diterima mahasiswa
* **`NilaiMahasiswaController::show()`** - untuk menampilkan detail nilai

```php
public function index()
{
    $nilaiProposal = Nilai::with('proposal')
        ->whereHas('proposal', function ($q) {
            $q->where('mahasiswa_id', Auth::id());
        })
        ->get();

    $nilaiDokumenAkhir = Nilai::with('dokumenAkhir')
        ->whereHas('dokumenAkhir', function ($q) {
            $q->where('mahasiswa_id', Auth::id());
        })
        ->get();

    return view('mahasiswa.nilai.index', compact('nilaiProposal', 'nilaiDokumenAkhir'));
}
```

#### **Tampilan View untuk Mahasiswa:**

* Menampilkan tabel nilai proposal dan dokumen akhir, dengan masing-masing memiliki kolom untuk judul, nilai, dan keterangan.

```html
<div class="p-6 bg-white rounded-lg shadow-md mb-6">
    <h2 class="text-lg font-semibold text-gray-800 mb-4">Nilai Proposal</h2>
    <table class="table-auto w-full border border-gray-200 rounded-lg min-w-[600px]">
        <thead class="bg-green-100 text-gray-700">
            <tr>
                <th class="px-4 py-2 border text-left">Judul Proposal</th>
                <th class="px-4 py-2 border text-center">Nilai</th>
                <th class="px-4 py-2 border text-left">Keterangan</th>
                <th class="px-4 py-2 border text-center">Aksi</th>
            </tr>
        </thead>
        <tbody class="bg-white divide-y divide-gray-200">
            @foreach ($nilaiProposal as $n)
                <tr class="hover:bg-gray-50">
                    <td class="px-4 py-3">{{ $n->proposal->judul ?? '-' }}</td>
                    <td class="px-4 py-3 text-center font-semibold text-green-700">{{ $n->grade }}</td>
                    <td class="px-4 py-3 text-sm text-gray-500">{{ $n->keterangan ?? '-' }}</td>
                    <td class="px-4 py-3 text-center">
                        <a href="{{ route('mahasiswa.nilai.show', $n->id) }}"
                            class="text-blue-600 hover:text-blue-900 underline">Detail</a>
                    </td>
                </tr>
            @endforeach
        </tbody>
    </table>
</div>
```

### 3. **Notifikasi Mahasiswa**

Setelah dosen memberikan nilai, mahasiswa akan menerima notifikasi melalui `NotifyHelper`. Mahasiswa akan menerima pemberitahuan bahwa nilai mereka telah diupdate dan bisa melihatnya di halaman nilai mereka.

### **Penjelasan Ringkas Alur:**

1. **Dosen:**

   * Masuk ke halaman penilaian.
   * Pilih dokumen akhir/proposal yang ingin dinilai.
   * Masukkan nilai dan keterangan, kemudian simpan.
   * Sistem mengirimkan notifikasi kepada mahasiswa.

2. **Mahasiswa:**

   * Mahasiswa melihat daftar nilai mereka pada halaman yang tersedia.
   * Mahasiswa bisa melihat detail nilai dan keterangan terkait.

Dengan langkah-langkah ini, dosen dapat memberikan nilai pada mahasiswa, dan mahasiswa dapat melihatnya melalui sistem yang terintegrasi di Laravel.
