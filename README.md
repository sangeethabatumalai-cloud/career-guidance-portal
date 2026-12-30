<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portal Penerokaan Kerjaya | Dewasa 50–60 Tahun</title>
<style>
:root{--purple:#563b78;--lav:#eee7f7;--gold:#e7bd65;--ink:#30283a;--muted:#6b6372;--white:#fff}
*{box-sizing:border-box}
body{margin:0;font-family:Arial,Helvetica,sans-serif;line-height:1.65;color:var(--ink);background:#faf8fc}
header{background:linear-gradient(135deg,#563b78,#8066a0);color:white;padding:48px 20px;text-align:center}
header h1{font-size:clamp(1.8rem,4vw,2.8rem);margin:0 auto 12px;max-width:850px}
header p{max-width:760px;margin:auto}
nav{position:sticky;top:0;background:white;padding:10px;text-align:center;box-shadow:0 2px 8px #0001;z-index:5}
nav a{display:inline-block;color:var(--purple);text-decoration:none;font-weight:bold;padding:7px 10px;font-size:.92rem}
main{max-width:1050px;margin:25px auto;padding:0 16px}
section{background:white;border-radius:16px;padding:25px;margin:20px 0;box-shadow:0 4px 18px #3420440c}
h2{color:var(--purple);margin-top:0}
h3{color:#674c86}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:15px}
.tile{background:#f4eff9;border-left:5px solid var(--gold);padding:16px;border-radius:10px}
button{background:var(--purple);color:white;border:0;border-radius:9px;padding:11px 16px;font-weight:bold;cursor:pointer}
button:hover{filter:brightness(1.12)}
button.secondary{background:#e9e1f2;color:var(--purple)}
.question{padding:13px 0;border-bottom:1px solid #eee}
.question label{display:block;font-weight:600;margin-bottom:7px}
select{padding:9px;border:1px solid #cfc5d8;border-radius:8px;max-width:100%}
.result{background:#f4eff9;border-radius:12px;padding:18px;margin-top:18px;display:none}
.small{font-size:.9rem;color:var(--muted)}
.resource a{color:#563b78;font-weight:bold}
textarea{width:100%;min-height:100px;padding:12px;border:1px solid #cfc5d8;border-radius:9px;font:inherit}
footer{text-align:center;padding:28px;color:var(--muted)}
</style>
</head>
<body>
<header>
<h1>Portal Penerokaan Kerjaya</h1>
<p><strong>Dewasa berumur 50 hingga 60 tahun</strong><br>Terus berkembang, kekal relevan dan merancang masa depan dengan yakin.</p>
</header>
<nav>
<a href="#tentang">Pengenalan</a><a href="#peluang">Peluang</a><a href="#inventori">Inventori Minat</a><a href="#strategi">Strategi</a><a href="#masa-depan">Persediaan Masa Depan</a>
</nav>
<main>
<section id="tentang">
<h2>Selamat datang!</h2>
<p>Peringkat umur 50 hingga 60 tahun merupakan fasa yang sesuai untuk menilai semula pengalaman, kemahiran dan hala tuju kerjaya. Pengalaman kerja yang dikumpulkan selama bertahun-tahun ialah aset yang boleh dimanfaatkan untuk terus menyumbang, meneroka peluang baharu atau membuat persediaan ke arah persaraan.</p>
<div class="grid">
<div class="tile"><h3>Kenali potensi diri</h3><p>Kenal pasti minat, kekuatan, nilai dan pengalaman yang dimiliki.</p></div>
<div class="tile"><h3>Kekal relevan</h3><p>Terus belajar dan menyesuaikan diri dengan perubahan dunia pekerjaan.</p></div>
<div class="tile"><h3>Rancang masa depan</h3><p>Seimbangkan kerjaya, keluarga, kesihatan dan persediaan persaraan.</p></div>
</div>
</section>
<section id="peluang">
<h2>Peluang dan laluan kerjaya</h2>
<div class="grid">
<div class="tile"><h3>1. Terus berkembang dalam pekerjaan</h3><p>Mengukuhkan kepakaran, mengambil peranan mentor atau berkongsi pengalaman dengan pekerja lebih muda.</p></div>
<div class="tile"><h3>2. Meneroka bidang baharu</h3><p>Menggunakan kemahiran sedia ada dalam bidang yang berbeza melalui latihan atau pembelajaran tambahan.</p></div>
<div class="tile"><h3>3. Kerja fleksibel atau kendiri</h3><p>Mempertimbangkan kerja sambilan, perundingan, perniagaan kecil atau pekerjaan berasaskan kemahiran.</p></div>
<div class="tile"><h3>4. Peralihan ke persaraan</h3><p>Merancang aktiviti, sumbangan komuniti dan rutin bermakna selepas tamat kerjaya sepenuh masa.</p></div>
</div>
</section>
<section id="inventori">
<h2>Aktiviti penerokaan minat kerjaya</h2>
<p>Nilai sejauh mana anda berminat melakukan setiap aktiviti. Tiada jawapan betul atau salah. Pilih berdasarkan minat anda, bukan semata-mata pekerjaan sekarang.</p>
<p class="small">Skala: 1 = Tidak berminat · 2 = Kurang berminat · 3 = Sederhana · 4 = Berminat · 5 = Sangat berminat</p>
<div id="questions"></div>
<button onclick="calculate()">Lihat ringkasan minat saya</button>
<div class="result" id="result" aria-live="polite"></div>
<p class="small"><strong>Perhatian:</strong> Aktiviti ini ialah penerokaan kendiri ringkas yang diinspirasikan oleh kategori minat RIASEC. Ia bukan ujian psikometrik rasmi, bukan alat diagnosis dan tidak menentukan kelayakan seseorang untuk sesuatu pekerjaan. Gunakan hasil sebagai bahan refleksi dan bincangkan pilihan dengan kaunselor kerjaya jika perlu.</p>
</section>
<section id="strategi">
<h2>Enam strategi mengurus perkembangan kerjaya</h2>
<div class="grid">
<div class="tile"><h3>Kenali kekuatan</h3><p>Senaraikan pengalaman, kemahiran, pencapaian dan perkara yang masih ingin dipelajari.</p></div>
<div class="tile"><h3>Tingkatkan kemahiran</h3><p>Terokai latihan berkaitan teknologi, komunikasi, pengurusan atau bidang pekerjaan.</p></div>
<div class="tile"><h3>Urus masa</h3><p>Tetapkan keutamaan agar tanggungjawab kerja, keluarga dan masa peribadi lebih seimbang.</p></div>
<div class="tile"><h3>Jaga kesejahteraan</h3><p>Berikan perhatian kepada rehat, kesihatan, sokongan sosial dan pengurusan tekanan.</p></div>
<div class="tile"><h3>Bina jaringan</h3><p>Berhubung dengan rakan sekerja, komuniti profesional, mentor dan pusat kerjaya.</p></div>
<div class="tile"><h3>Rancang langkah seterusnya</h3><p>Tetapkan matlamat kerjaya yang realistik untuk beberapa tahun akan datang.</p></div>
</div>
</section>
<section id="masa-depan">
<h2>Persediaan masa depan dan persaraan</h2>
<ul>
<li>Semak simpanan, komitmen kewangan dan keperluan perbelanjaan masa depan.</li>
<li>Dapatkan maklumat persaraan daripada sumber rasmi dan pihak yang berkelayakan.</li>
<li>Fikirkan aktiviti yang ingin diteruskan selepas bersara seperti sukarelawan, hobi atau perniagaan kecil.</li>
<li>Kekalkan hubungan sosial dan rutin yang memberi makna kepada kehidupan.</li>
<li>Rancang peralihan secara berperingkat mengikut keadaan dan kemampuan sendiri.</li>
</ul>
<h3>Sumber pekerjaan dan latihan di Malaysia</h3>
<ul class="resource">
<li><a href="https://www.myfuturejobs.gov.my/" target="_blank" rel="noopener">MYFutureJobs</a> – portal peluang pekerjaan dan perkhidmatan kerjaya.</li>
<li><a href="https://www.jobstreet.com.my/" target="_blank" rel="noopener">JobStreet Malaysia</a> – carian peluang pekerjaan.</li>
<li><a href="https://elatih.hrdcorp.gov.my/" target="_blank" rel="noopener">HRD Corp e-LATiH</a> – platform pembelajaran dan peningkatan kemahiran.</li>
</ul>
</section>
<section>
<h2>Refleksi kendiri</h2>
<p>Luangkan sedikit masa untuk melengkapkan refleksi berikut. Jawapan ini tidak dihantar ke mana-mana pelayan.</p>
<label for="reflection"><strong>Apakah satu langkah kecil yang boleh saya ambil untuk perkembangan kerjaya atau persediaan masa depan?</strong></label>
<textarea id="reflection" placeholder="Contoh: Saya akan mencari satu kursus kemahiran digital yang sesuai dengan keperluan saya."></textarea>
<br><br><button class="secondary" onclick="copyReflection()">Salin refleksi</button>
<span id="copyStatus" class="small" aria-live="polite"></span>
</section>
</main>
<footer>“Pengalaman ialah kekuatan. Pembelajaran ialah peluang untuk terus berkembang.”<br><span class="small">Portal Penerokaan Kerjaya | Dewasa 50–60 Tahun</span></footer>
<script>
const items=[
["Saya suka membaiki, memasang atau mengendalikan peralatan.","Realistik"],
["Saya berminat melakukan kerja praktikal yang menghasilkan sesuatu.","Realistik"],
["Saya suka menyelesaikan masalah teknikal.","Realistik"],
["Saya berminat melakukan aktiviti di luar pejabat atau di lapangan.","Realistik"],
["Saya suka mencari maklumat sebelum membuat keputusan.","Investigatif"],
["Saya berminat menganalisis masalah dan mencari penyelesaian.","Investigatif"],
["Saya suka mempelajari perkara atau teknologi baharu.","Investigatif"],
["Saya berminat membuat perancangan berdasarkan maklumat.","Investigatif"],
["Saya suka menghasilkan idea atau bahan kreatif.","Artistik"],
["Saya berminat menulis, mereka bentuk atau menghasilkan karya.","Artistik"],
["Saya suka mencari cara baharu untuk melakukan sesuatu.","Artistik"],
["Saya gemar aktiviti yang memberi ruang kepada kreativiti.","Artistik"],
["Saya suka membantu, membimbing atau mengajar orang lain.","Sosial"],
["Saya berminat menyokong orang yang memerlukan bantuan.","Sosial"],
["Saya selesa bekerjasama dalam kumpulan.","Sosial"],
["Saya suka berkongsi pengalaman dan pengetahuan.","Sosial"],
["Saya suka mengetuai projek atau menyelaras aktiviti.","Keusahawanan"],
["Saya berminat berniaga atau mempromosikan sesuatu produk/perkhidmatan.","Keusahawanan"],
["Saya suka mempengaruhi dan meyakinkan orang secara positif.","Keusahawanan"],
["Saya berminat membuat keputusan dan mencapai sasaran.","Keusahawanan"],
["Saya suka menyusun dokumen dan maklumat dengan teratur.","Konvensional"],
["Saya teliti mengurus rekod, jadual atau butiran kerja.","Konvensional"],
["Saya suka mengikuti prosedur dan memastikan tugasan lengkap.","Konvensional"],
["Saya berminat mengurus data, akaun atau urusan pentadbiran.","Konvensional"]
];
const descriptions={
"Realistik":"Kerja praktikal, teknikal, penyelenggaraan, operasi atau penghasilan produk.",
"Investigatif":"Kerja analisis, penyelidikan, penyelesaian masalah, pemeriksaan atau perancangan.",
"Artistik":"Kerja kreatif seperti penulisan, reka bentuk, kandungan, seni atau penghasilan idea.",
"Sosial":"Kerja membimbing, mengajar, menjaga, memberi khidmat atau menyokong masyarakat.",
"Keusahawanan":"Kerja perniagaan, jualan, pengurusan, kepimpinan atau penyelarasan projek.",
"Konvensional":"Kerja pentadbiran, rekod, kewangan, dokumentasi atau pengurusan maklumat."
};
const careers={
"Realistik":"Pembantu teknikal, penyelia operasi, kerja penyelenggaraan atau pengusaha produk.",
"Investigatif":"Pembantu penyelidikan, pemeriksa kualiti, penyelaras data atau sokongan teknikal.",
"Artistik":"Penulis kandungan, pengusaha kraftangan, pencipta bahan kreatif atau pembuat produk.",
"Sosial":"Mentor, fasilitator komuniti, tutor, pembimbing atau petugas khidmat pelanggan.",
"Keusahawanan":"Usahawan kecil, penyelaras projek, wakil jualan atau pengurus operasi.",
"Konvensional":"Pembantu pentadbiran, pengurus rekod, pembantu akaun atau penyelaras pejabat."
};
const host=document.getElementById("questions");
items.forEach((it,i)=>{
 const d=document.createElement("div");d.className="question";
 d.innerHTML=`<label for="q${i}">${i+1}. ${it[0]}</label><select id="q${i}"><option value="">Pilih tahap minat</option><option value="1">1 – Tidak berminat</option><option value="2">2 – Kurang berminat</option><option value="3">3 – Sederhana</option><option value="4">4 – Berminat</option><option value="5">5 – Sangat berminat</option></select>`;
 host.appendChild(d);
});
function calculate(){
 const scores={Realistik:0,Investigatif:0,Artistik:0,Sosial:0,Keusahawanan:0,Konvensional:0};
 const counts={...scores};let missing=0;
 items.forEach((it,i)=>{const v=document.getElementById("q"+i).value;if(!v){missing++;return;}scores[it[1]]+=Number(v);counts[it[1]]++;});
 const box=document.getElementById("result");
 if(missing){box.style.display="block";box.innerHTML=`Sila jawab semua ${items.length} pernyataan terlebih dahulu. Masih ada ${missing} soalan belum dijawab.`;return;}
 const ranked=Object.keys(scores).map(k=>({name:k,avg:scores[k]/counts[k]})).sort((a,b)=>b.avg-a.avg);
 box.style.display="block";
 box.innerHTML="<h3>Tiga bidang minat utama anda</h3>"+ranked.slice(0,3).map((x,i)=>`<p><strong>${i+1}. ${x.name}</strong> — skor purata ${x.avg.toFixed(1)}/5<br>${descriptions[x.name]}<br><em>Contoh bidang untuk diterokai: ${careers[x.name]}</em></p>`).join("")+
 "<p><strong>Langkah seterusnya:</strong> Bandingkan hasil ini dengan pengalaman, kemahiran, kelayakan, keadaan kesihatan, tanggungjawab keluarga dan peluang pekerjaan sebenar. Cadangan ini bukan jaminan pekerjaan.</p>";
 box.scrollIntoView({behavior:"smooth",block:"nearest"});
}
function copyReflection(){
 const t=document.getElementById("reflection");
 if(!t.value.trim()){document.getElementById("copyStatus").textContent=" Sila tulis refleksi dahulu.";return;}
 if(navigator.clipboard&&window.isSecureContext){navigator.clipboard.writeText(t.value).then(()=>document.getElementById("copyStatus").textContent=" Refleksi telah disalin.");}
 else{t.select();document.execCommand("copy");document.getElementById("copyStatus").textContent=" Refleksi telah disalin.";}
}
</script>
</body>
</html>
