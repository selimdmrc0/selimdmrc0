<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1B2A,100:1F4E79&height=170&section=header&text=Selim%20Demirci&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Makine%20%C3%96%C4%9Frenmesi%20%C2%B7%20Backend&descSize=17&descAlignY=58" width="100%" alt="Selim Demirci" />

<a href="https://github.com/selimdmrc0">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=4A90D9&center=true&vCenter=true&width=560&lines=ML+modellerini+u%C3%A7tan+uca+%C3%BCr%C3%BCne+d%C3%B6n%C3%BC%C5%9Ft%C3%BCr%C3%BCyorum;XGBoost+%2B+SHAP+%2B+FastAPI+%2B+NestJS;Klinik+karar+destek+sistemi+geli%C5%9Ftiriyorum;%C5%9Eubat+2027+i%C3%A7in+uzun+d%C3%B6nem+staj+ar%C4%B1yorum" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/selimdemirci"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:aselimdmrc@gmail.com"><img src="https://img.shields.io/badge/E--posta-1F4E79?style=for-the-badge&logo=gmail&logoColor=white" alt="E-posta" /></a>
<img src="https://img.shields.io/badge/Konum-Malatya%20%2F%20Hatay-334155?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Konum" />

</div>

---

### 👋 Merhaba, ben Selim

İnönü Üniversitesi'nde **Bilgisayar Mühendisliği 4. sınıf** öğrencisiyim. Makine öğrenmesi modellerini veri hazırlamadan API servisine kadar **uçtan uca** geliştirmeyi seviyorum. Bir modelin doğruluğu kadar, *neden* o kararı verdiğini açıklayabilmesine de önem veriyorum.

- 🔭 Şu an **AKY-KDS** üzerinde çalışıyorum: laboratuvar sonuçlarından uzmanlık yönlendirmesi öneren, hekim onaylı bir klinik karar destek sistemi
- 🏆 **OKUR** projemizle İnüfest Proje Yarışması'nda **3.** olduk
- 🛰️ TUA Astra Hackathon'da kozmik veriler için sinyal temizleme hattı geliştirdim
- 🌱 Şu sıralar model kalibrasyonu, açıklanabilir yapay zekâ ve backend mimarisi üzerine çalışıyorum

> [!NOTE]
> **15 Şubat – 13 Haziran 2027** tarihleri arasında **tam zamanlı uzun dönem staj** arıyorum (okulun resmî programı, sigorta okul tarafından karşılanıyor). Ankara, İstanbul ve Malatya öncelikli; uzaktan veya hibrit çalışmaya da uygunum. **ML / veri bilimi** ve **backend** pozisyonlarıyla ilgileniyorum.

---

### 🚀 Öne Çıkan Proje

<table>
<tr>
<td>

#### 🩺 [AKY-KDS – Akıllı Klinik Yönlendirme ve Karar Destek Sistemi](https://github.com/selimdmrc0/aky-kds)

Laboratuvar sonuçlarındaki anormal değerleri vurgulayan, **en olası 3 uzmanlık bölümünü** kalibre edilmiş güven skoru ve SHAP gerekçesiyle öneren, son kararı **hekim onayına** sunan sistem. Tek başıma geliştiriyorum.

| Top-3 doğruluk | Makro AUROC | ECE (kalibrasyon) | Veri |
|:---:|:---:|:---:|:---:|
| **%91,8** | **0,785** | **0,031** | 13.743 hasta · 7 sınıf (NHANES) |

```mermaid
flowchart LR
    A[🧪 Tahlil sonuçları] --> B[FastAPI<br/>model servisi]
    B --> C[XGBoost<br/>+ kalibrasyon]
    C --> D[SHAP<br/>Türkçe gerekçe]
    D --> E[NestJS + Prisma<br/>backend]
    E --> F[👩‍⚕️ Hekim paneli]
    F -->|onay| G[📩 Hasta bildirimi]
```

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1F4E79?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

</td>
</tr>
</table>

### 🧩 Diğer Projeler

| Proje | Ne yaptık? | Teknolojiler |
|---|---|---|
| 📝 **OKUR**<br/><sub>İnüfest 🥉 3.lük · 4 kişilik ekip</sub> | El yazısı sınav yanıtlarını görüntü işleme ile tespit edip Gemini ile puanlayan değerlendirme platformu; ~100 kâğıtta test edildi | TypeScript, PostgreSQL, OpenCV, YOLO, Gemini API, Docker |
| 🛰️ **Avicenna**<br/><sub>TUA Astra Hackathon · 4 kişilik ekip</sub> | Radyasyon kaynaklı gürültü ve sıçramalar içeren ham uzay verilerini temizleyen sinyal işleme hattı | Python, NumPy, Pandas |

---

### 🛠️ Kullandığım Teknolojiler

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,java,sklearn,opencv&perline=6" alt="Diller ve ML" />
  <br/>
  <img src="https://skillicons.dev/icons?i=nestjs,fastapi,react,postgres,prisma,docker,git&perline=7" alt="Backend ve araçlar" />
</p>

<div align="center">

**Dil & ML:** Python · TypeScript · JavaScript · Java · XGBoost · Scikit-learn · SHAP · Pandas · NumPy · OpenCV · YOLO
<br/>
**Backend & Araçlar:** NestJS · FastAPI · Prisma · React · PostgreSQL · Docker · Git

</div>

---

<div align="center">

💬 Staj, proje ya da sadece sohbet için: **[LinkedIn](https://www.linkedin.com/in/selimdemirci)** · **[aselimdmrc@gmail.com](mailto:aselimdmrc@gmail.com)**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F4E79,100:0D1B2A&height=100&section=footer" width="100%" alt="" />

</div>
