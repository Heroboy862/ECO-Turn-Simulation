# ECO-Turn v7.0  
## Airport Operations Digital Twin for Turnaround Excellence

**ECO-Turn**, dar gövdeli (LCC) uçak operasyonları için geliştirilmiş, AOCC bakış açısıyla çalışan bir **Digital Twin tabanlı Decision Support System (DSS)** prototipidir.  
Amaç; turnaround süreçlerinde gecikmeyi azaltmak, kaynak kullanımını optimize etmek ve operasyonel karar kalitesini artırmaktır.

---

## Yönetimsel Vizyon (Managerial Vision)

Bu platform, sahadaki operasyonu yalnızca izleyen bir dashboard değil; **planlama, önceliklendirme ve müdahale** yeteneği sunan bir yönetim aracıdır.  
Model, kriz anlarında (AOG, weather disruption, resource conflict) karar vericilere senaryo-temelli öngörü sağlayarak OTP performansını güçlendirir.

| Yönetimsel Hedef | Karar Mekanizması | Beklenen Etki |
|---|---|---|
| Turnaround sürelerini stabilize etmek | Critical Path + Parallel Ops Control | Daha öngörülebilir operasyon akışı |
| Kaynak darboğazını azaltmak | Dynamic staff allocation & priority logic | Daha dengeli iş gücü kullanımı |
| Gecikme kök nedenini görünür kılmak | IATA Delay Coding + KPI paneli | Daha hızlı corrective action |
| Emniyet ve uyum seviyesini artırmak | Safety Logic & rule-based blocks | Risk azaltımı ve standardizasyon |

---

## IE & İş Analitiği Çerçevesi

ECO-Turn, Endüstri Mühendisliği prensiplerini operasyonel analitikle birleştirir:

| IE Prensibi | Uygulama | Analitik Çıktı |
|---|---|---|
| **Critical Path Analysis (CPA)** | Bağımlı task zincirlerinin sıralanması | Hedef süre sapmalarının erken tespiti |
| **Bottleneck Analysis** | En yavaşlatıcı adımın otomatik tespiti | Müdahale önceliği ve darboğaz azaltımı |
| **KPI Dashboard (Efficiency Score)** | Planlanan vs gerçekleşen karşılaştırması | Performans skoru, gecikme maliyeti, trend görünürlüğü |
| **Resource Optimization** | Teknik/saha/temizlik ekiplerinin dinamik tahsisi | Utilization dengesi ve verim artışı |

---

## Havacılık Zekası (Aviation Intelligence)

Sistem, IATA standartlarını operasyonel modelin merkezine koyar ve METAR etkisini algoritmik seviyede işler.

### IATA Delay Codes Entegrasyonu

| IATA Code | Kategori | Operasyonel Anlam |
|---|---|---|
| **18** | Turnaround | Süreç bütününde turnaround kaynaklı gecikme |
| **41** | Fueling | Yakıt ikmali kaynaklı yavaşlama / gecikme |
| **61** | Ground Handling | Personel/ekipman darboğazı |
| **71** | Weather | METAR kaynaklı operasyonel kısıt |

### METAR Etkisi ve Süreç Mantığı
- Rüzgar ve hava koşulu etkisi, turnaround süresine **dynamic safety margin** olarak yansıtılır.
- Olumsuz hava şartlarında algoritma operasyon süresini yeniden ölçeklendirir ve risk görünürlüğünü artırır.
- Bu sayede planlanan operasyon, yalnızca statik bir takvim değil; koşullara uyarlanabilir bir **decision model** haline gelir.

---

## Süreç Optimizasyonu Mimarisi

| Modül | Fonksiyon | İş Değeri |
|---|---|---|
| Multi-Stand Orchestration | Eşzamanlı stand yönetimi | Pik saat çakışmalarını yönetme |
| Priority & Pre-emption Logic | VIP/Transit/Normal önceliklendirme | Kritik uçuşların korunması |
| Safety Logic | Kritik adım kuralları (örn. fuel tamamlanmadan pushback blokajı) | Emniyet uyumu ve hata önleme |
| Terminal-style Event Log | [SYSTEM] tabanlı olay akışı | İzlenebilirlik ve denetlenebilirlik |

---

## Yeşil Operasyonlar (Green Operations)

ECO-Turn, çevresel etkiyi karar metriklerine dahil eder:

| Sürdürülebilirlik Alanı | Yaklaşım | Ölçüm |
|---|---|---|
| APU -> GPU geçiş etkisi | Enerji kullanım farkının modellenmesi | CO2 tasarrufu (kg) |
| Operasyonel gecikme azaltımı | Daha kısa turnaround döngüsü | Yakıt/enerji verimliliği katkısı |
| Süreç disiplininin artırılması | Standartlaştırılmış iş akışı | Dolaylı emisyon azaltımı |

---

## Çalıştırma (Zero-Config)

Kurulum gerekmez.  
**Tarayıcıda `index.html` dosyasını açmanız yeterlidir.**

> Proje, platform bağımsız (browser-based) bir simülasyon olarak tasarlanmıştır; Docker veya ek kütüphane bağımlılığı olmadan operasyonel mantığı doğrudan deneyimleme imkanı sunar.

---

## Motivation Note

Bu çalışma, Pegasus yer hizmetleri tecrübesi sırasında gözlemlenen operasyonel engelleri yalnızca raporlamak yerine, ölçülebilir ve uygulanabilir bir çözüme dönüştürme iradesiyle geliştirilmiştir. ECO-Turn, sahadaki gerçek karar baskısını analitik disiplinle birleştiren bir **solution-oriented engineering approach** temsil eder.
