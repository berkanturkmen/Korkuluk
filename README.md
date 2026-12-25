# Korkuluk

![Korkuluk, açık ve koyu görünüm](ekran/kapak.png)

Müşterilerinizin sitelerini her gün denetleyen, sorunluları size gösteren WISECP modülü. SSL’e, yönlendirmeye ve sitenin açılıp açılmadığına bakar.

## Ne Yapar?

<table>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-1.png" width="100%" alt="Sorunlu siteler">
            <h3>SSL’i Kontrol Eder</h3>
            <p>Biten, bitmek üzere olan veya yanlış ada verilmiş SSL’i söyler.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-2.png" width="100%" alt="Başka sunucuya giden site">
            <h3>Yönlendirmeye Bakar</h3>
            <p>Alan adı sizin sunucunuzdan ayrıldıysa fark edersiniz.</p>
        </td>
    </tr>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-3.png" width="100%" alt="Bütün siteler">
            <h3>Listeyi Kendisi Çıkarır</h3>
            <p>Siteleri tek tek eklemezsiniz, WISECP’deki hizmetlerden alır.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-4.png" width="100%" alt="Haber ayarı">
            <h3>Hemen Haber Verir</h3>
            <p>Site bozulunca ve düzelince e-posta veya Telegram mesajı alırsınız.</p>
        </td>
    </tr>
</table>

Görüntülerdeki kişiler ve kayıtlar uydurmadır.

## Kurulum

1. Sağdaki **Releases** (sürümler) bölümünden `Korkuluk-0.2.0.zip` dosyasını indirin.
2. WISECP’de **Araçlar → Eklentiler** sayfasını açın, **Yeni Eklenti Yükle** ile bu dosyayı seçin.
3. Modülü etkinleştirin. Sol menüde **Domatesli** başlığının altında açılır.
4. WISECP’de **Ayarlar → Otomasyon** sayfasını açın ve zamanlanmış görevlerin çalıştığını denetleyin. Modül bilgilerini bu görevlerle yeniler.

## Güncelleme

Yeni sürüm çıkınca modülün ekranında yazar. Yeni dosyayı aynı yerden, **Yeni Eklenti Yükle** ile yükleyin. Kayıtlarınız ve ayarlarınız yerinde kalır.

## Başlarken

1. Siteleriniz birden fazla sunucudaysa diğer IP adreslerini **Ayarlar**’a yazın.
2. SSL bitmeden kaç gün önce uyarılacağınızı seçin. Başlangıçta 14 gündür.
3. **Sorun Çıkınca Haber Ver**’i açın ve **Deneme Haberi Gönder**’e basın. Telegram için botunuzu WISECP’nin **Bildirim Ayarları**’ndan bağlayın.
4. **Sorunlar** listesine bakın. İlgilenmediğiniz siteyi gizleyebilirsiniz.

## Güvenlik

- Müşterilerinize hiçbir şey göndermez, yalnızca size haber verir.
- Siteye bir ziyaretçi gibi bakar, hiçbir şeyi değiştirmez.
- Ayrıntılar: [Gizlilik](PRIVACY.md)

Sorular için: merhaba@domatesli.com

WISECP, sahibinin tescilli markasıdır. Korkuluk bağımsız bir üründür, WISECP ile bağlantılı değildir.
