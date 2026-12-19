# Technofray

[Technofray projeleri](https://www.technofray.space/projects) · [Kişisel projeler](https://github.com/furkanyrtsvr/My-Projects)

Bir aracı doğrudan açmak için son sütunu, örnek kullanım ve kaynaklar için proje adını seç.

| Proje | Amaç | Bağlantı |
| --- | --- | --- |
| [Cihaz Analiz](./01-cihaz-analiz/) | Klavye, fare ve ekran gibi birimlerin işlevlerini kontrol et. | [Uygulamayı aç](https://www.technofray.space/cihaz-analiz/) |
| [Wirevo](./02-wirevo/) | Devre kur, C/C++ kodunu derle ve simülasyonda çalıştır. | [Uygulamayı aç](https://www.technofray.space/wirevo/) |
| [Komponent Radarı](./03-komponent-radari/) | Elektronik parçaların fiyatını ve kargo dahil sepet tutarını karşılaştır. | [Uygulamayı aç](https://www.technofray.space/komponent_radari) |
| [Dosya Araçları](./04-dosya-araclari/) | PDF sayfalarını düzenle, görselleri dönüştür ve medya araçlarına eriş. | [Uygulamayı aç](https://www.technofray.space/pdf-araclari/) |

## Kaynakları bilgisayara alma

Herkese açık kaynak depoları her proje klasörünün **src** dizinine Git alt modülü olarak bağlanır. Kodları da indirmek için aşağıdaki komutu kullan.

~~~bash
git clone --recurse-submodules https://github.com/furkanyrtsvr/Technofray.git
~~~

Ana depoyu önceden indirdiysen depo dizininde `git submodule update --init --recursive` komutunu çalıştır. Her alt modül belirli bir commit'e bağlıdır. En son değişiklikler için ilgili projenin kaynak bağlantısını izle.
