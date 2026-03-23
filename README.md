# ECO-Turn v9.0  
## Intelligent Multi-Slot Airport Operations Digital Twin

**ECO-Turn v9.0**, AOCC perspektifinde tasarlanmış, üç standı eşzamanlı yöneten ve operasyonel karar kalitesini artıran bir **Intelligent Multi-Slot Decision Support System (DSS)** prototipidir.  
Platform, turnaround yönetimini yalnızca görselleştirmez; aynı zamanda süreç gecikmelerini, darboğazları ve kaynak kullanımını analitik olarak değerlendirir.

---

## Multi-Slot Operational Dashboard

Sistem artık **Stand 201, 202 ve 203** üzerinde aynı anda (concurrent) operasyon yürütür. Her stand bağımsız bir operasyon hücresi gibi çalışır ve kendi uçuşuna ait canlı durum bilgisini üretir.

| Dashboard Bileşeni | Operasyonel İçerik | Yönetimsel Değer |
|---|---|---|
| Stand-based Live Panels | Queue No, route, task progress, slot status | Slot bazlı anlık durum farkındalığı |
| Concurrent Operation Engine | Fuel, Catering, Baggage, Boarding süreçlerinin eşzamanlı yürütülmesi | Peak-hour performans testi ve kaynak dengesinin görünürlüğü |
| Slot-level KPI Cards | Efficiency Score + Bottleneck çıktısı | Hızlı corrective action ve önceliklendirme desteği |

---

## Passenger Intelligence (VIP & Transit)

Her uçuş için simülasyon başlangıcında dinamik bir **Pax Profile** üretilir ve operasyon modeline doğrudan etki eder:

| Yolcu Segmenti | Modelleme Kuralı | Operasyonel Etki |
|---|---|---|
| VIP Pax | Uçuş bazında rastgele ama mantıklı profil üretimi | VIP varsa Boarding süresi **%10 hızlanır** (priority flow) |
| VIP Transfer Risk | Rastgele risk senaryosu | VIP aracı gecikirse Boarding süresine **+2 dk** eklenir |
| Transit Pax | Uçuş bazlı transit yoğunluğu simülasyonu | Transit > 20 ise Baggage Loading süresine **+3 dk Transfer Bagaj** etkisi eklenir |

Bu yaklaşım, yolcu kompozisyonunun turnaround üzerindeki etkisini nicel bir çerçevede görünür kılar.

---

## Decision Support System (DSS) Mantığı

ECO-Turn v9.0, klasik bir animasyon/simülasyon ekranı değil; operasyonel karar süreçlerini destekleyen bir analitik motordur.

| DSS Katmanı | Açıklama | Çıktı |
|---|---|---|
| Bottleneck Detection | Süreci yavaşlatan ana operasyon adımının otomatik tespiti | Müdahale önceliği |
| Efficiency Score Engine | Planlanan vs gerçekleşen performansın skorlanması | Slot bazlı verimlilik puanı |
| Delay Intelligence | IATA delay pattern ve risk olaylarının izlenmesi | Root-cause görünürlüğü |
| Alert-driven Logging | Kritik durumlarda karar destek uyarıları üretimi | Operasyon ekibine hızlı aksiyon sinyali |

---

## Aviation Intelligence: IATA + METAR Integration

Sistem, havacılık operasyon zeka katmanını IATA ve meteorolojik etkilerle modellemektedir.

| Entegrasyon Alanı | Teknik Yorum | Operasyonel Sonuç |
|---|---|---|
| IATA Delay Codes (18/41/61/71) | Delay event'lerin standart kodlarla işlenmesi | Uluslararası uyumlu incident analizi |
| METAR-driven Conditions | Hava koşullarına bağlı duration scaling / safety margin | Daha gerçekçi turnaround tahmini |
| Event Correlation | Yolcu profili + kaynak yükü + delay sinyallerinin birlikte okunması | Proaktif planlama ve risk azaltımı |

---

## Modern Tech Stack

| Katman | Teknoloji | Not |
|---|---|---|
| UI & Interaction | **Vanilla JavaScript** | Lightweight, dependency-free yapı |
| Process Control | **Async/Timer-based concurrent flow** | Çoklu slot süreçlerinin eşzamanlı yönetimi |
| Data & Visualization | Native DOM rendering + operational log stream | Gerçek zamanlı durum takibi |
| UX | Responsive dashboard layout | Desktop ve mobil uyumlu görünüm |

---

## Çalıştırma (Zero-Config)

Kurulum gerekmez.  
**Tarayıcıda `index.html` dosyasını açmanız yeterlidir.**

> Browser-based mimari sayesinde proje, ek kurulum veya harici bağımlılık olmadan doğrudan operasyonel mantığın deneyimlenmesini sağlar.

---

> Pegasus yer hizmetleri tecrübesi sırasında gözlemlenen operasyonel engeller, bu projede yalnızca analiz edilmemiş; ölçülebilir ve uygulanabilir bir çözüme dönüştürülmüştür. ECO-Turn v9.0, sahadaki karar baskısını analitik disiplinle birleştiren bir **solution-oriented engineering approach** temsil eder.
