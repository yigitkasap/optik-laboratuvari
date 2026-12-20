<h1 align="center">Optik Laboratuvarı · Çalışma sitesi</h1>

<p align="center">
  <b>Aynalardan interferometreye: optik deneylerini bölüm bölüm öğren, 3B masada kendin kur.</b><br>
  Akdeniz Üniversitesi Fizik · optik laboratuvarı (Deney 5–8) ve optik dersi (FİZ213) için çalışma notları.
</p>

<p align="center">
  <a href="https://yigitkasap.github.io/optik-laboratuvari/"><img alt="Canlı site" src="https://img.shields.io/badge/canl%C4%B1%20site-a%C3%A7-1b7d44?style=for-the-badge"></a>
</p>
<p align="center">
  <img alt="Astro: 7" src="https://img.shields.io/badge/Astro-7-1d2733?style=flat-square&logo=astro&logoColor=white">
  <img alt="Three.js: 0.187" src="https://img.shields.io/badge/Three.js-0.187-1d2733?style=flat-square&logo=threedotjs&logoColor=white">
  <img alt="Vitest: test" src="https://img.shields.io/badge/Vitest-test-1d2733?style=flat-square&logo=vitest&logoColor=white">
  <img alt="dil: Türkçe" src="https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e-c0392b?style=flat-square">
  <img alt="içerik lisansı: CC BY-SA 4.0" src="https://img.shields.io/badge/i%C3%A7erik%20lisans%C4%B1-CC%20BY--SA%204.0-1d2733?style=flat-square">
</p>

<p align="center">
  <a href="https://yigitkasap.github.io/optik-laboratuvari/"><b>Lab dersleri</b></a> ·
  <a href="https://yigitkasap.github.io/optik-laboratuvari/optik/"><b>Optik dersleri</b></a> ·
  <a href="https://yigitkasap.github.io/optik-laboratuvari/laboratuvar/"><b>Laboratuvarı gez (3B)</b></a>
</p>

<p align="center"><img alt="Ana sayfa: Aynadan interferometreye, Deney 5 ders listesi" src="readme/ana.jpg" width="100%"></p>

## Neden?

Laboratuvar finaline hazırlanırken her deneyin ne ölçtüğünü, düzeneğin nasıl kurulduğunu ve sayıların
nereden geldiğini tek yerde görmek için yapıldı. Dersler deney videolarındaki adımları ve ölçümleri temel
alır; her bölüm bir çizim ve hesapla anlatılır, sonunda kendini denediğin sorular vardır.

## Neler var?

<table>
  <tr>
    <td width="50%" valign="top">
      <img alt="Deney 5 3B sahnesi: optik ray, ışık kaynağı, ayna ve ekran; sağda ayar paneli" src="readme/lab5.jpg"><br>
      <b>Deney 5 · Aynalar (3B)</b><br>
      Cismi ray üzerinde kaydır, görüntünün yerini ve büyütmesini gör. Işın diyagramı katmanı açılıp kapanır, değerler grafiğe işlenir.
    </td>
    <td width="50%" valign="top">
      <img alt="Deney 8 3B sahnesi: Michelson interferometresi ve saçak deseni" src="readme/lab8.jpg"><br>
      <b>Deney 8 · Michelson ve Fabry-Perot (3B)</b><br>
      Mikrometreyi çevir, saçakları say, dalga boyunu hesapla. Michelson ve Fabry-Perot düzenekleri, karanlık oda seçeneği.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img alt="Deney 6 3B sahnesi: projektör, büyüteç, teleskop ve mikroskop" src="readme/lab6.jpg"><br>
      <b>Deney 6 · Optik aletler (3B)</b><br>
      Projektör, büyüteç, teleskop ve mikroskobu 75 ve 150 mm merceklerle kur; ara görüntüyü ve gözü takip et.
    </td>
    <td width="50%" valign="top">
      <img alt="Optik dersleri: ışıktan dalga optiğine, ünite listesi" src="readme/optik.jpg"><br>
      <b>Optik dersleri (FİZ213)</b><br>
      Optik dersinin konuları sıra sıra: kırılma, yansıma, prizmalar, mercekler, girişim. Her ünitede çözümlü örnek ve sorular.
    </td>
  </tr>
</table>

Her deneyin dersleri tek bir **PDF** olarak da indirilebilir (dersler, sorular ve cevap anahtarı).

## Önemli not

- **Kişisel çalışma notudur, hocanın onayından geçmemiştir.** Resmî föy ve hocanın anlatımı her zaman önceliklidir.
- Değerler ders videolarından ve deney föyünden okundu; videoda okunamayan ya da temsili seçilen değerler sayfada ayrıca belirtilir.

## Bu depo

Bu depoda sitenin **derlenmiş** dosyaları var; GitHub Pages buradan yayımlar. Kaynak kod ayrı bir depoda tutuluyor.

- `deney/`: laboratuvar dersleri (Deney 5, 6, 7-A, 7-B, 8)
- `optik/`, `ders/`: optik dersi üniteleri
- `laboratuvar/`: 3B deney sahneleri (three.js)
- `indir/`, `pdf/`: PDF'ler
- `readme/`: bu dosyadaki görseller

Yapım: Astro, three.js; fizik hesapları saf işlevler olarak yazıldı ve Vitest ile test edildi. Sorun ya da öneri için [Issues](../../issues).

## English

Turkish study site for the optics teaching lab (experiments 5–8: mirrors, optical instruments, polarization and
polarimetry, Michelson and Fabry-Perot interferometers) and the FİZ213 optics course at Akdeniz University:
step-by-step lessons with self-check questions, interactive 3D lab benches and downloadable PDFs. Personal study notes,
not reviewed by the instructor.

## Lisans

**İçerik: [CC BY-SA 4.0](LICENSE).** Dersler, metinler, sorular, çizimler, şemalar ve ekran görüntüleri
Creative Commons Atıf-AynıLisanslaPaylaş 4.0 lisansıyla paylaşılır:

- **Serbestsin:** kopyalayabilir, dağıtabilir, değiştirebilir, üzerine yenisini yapabilirsin; ticari kullanım dahil.
- **Atıf zorunlu:** kaynağı belirtmeli, değişiklik yaptıysan bunu söylemelisin. Atıf: *Mehmet Yiğit Kasap, Optik Laboratuvarı çalışma sitesi, https://yigitkasap.github.io/optik-laboratuvari/*.
- **Aynı lisansla paylaşma zorunlu:** türettiğin içeriği de CC BY-SA 4.0 ile herkese açık paylaşmak zorundasın.

**Yazılım kodu: © 2026 Mehmet Yiğit Kasap, tüm hakları saklıdır.** Bu depodaki derlenmiş kod (HTML yapısı, JavaScript, CSS)
CC BY-SA kapsamında değildir; izinsiz kopyalanamaz ve yeniden kullanılamaz.

Üçüncü taraf kütüphaneler ve yazı tipleri kendi lisanslarındadır: [NOTICE.md](NOTICE.md).
