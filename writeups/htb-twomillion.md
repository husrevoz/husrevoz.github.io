---
layout: default
title: HTB - TwoMillion
---

<div class="writeup-header">
  <span class="section-index">HACK THE BOX / RETIRED MACHINE</span>
  <h1>TwoMillion<span style="color: var(--accent)">.</span></h1>
  <p>API Enumeration · Mass Assignment · Command Injection · OverlayFS · Privilege Escalation</p>
</div>

<div class="machine-info">
  <div class="info-item">
    <span>PLATFORM</span>
    <strong>Hack The Box</strong>
  </div>
  <div class="info-item">
    <span>OS</span>
    <strong>Linux</strong>
  </div>
  <div class="info-item">
    <span>DIFFICULTY</span>
    <strong class="accent-text">EASY</strong>
  </div>
  <div class="info-item">
    <span>TARGET IP</span>
    <strong>10.129.229.174</strong>
  </div>
</div>

<div class="writeup-content" markdown="1">

TwoMillion, Hack The Box üzerinde Linux tabanlı Easy seviyesinde bir makinedir. Makinenin çözümünde web uygulaması üzerinde gerçekleştirilen keşif çalışmaları, API güvenlik kontrollerindeki eksiklikler ve Linux çekirdeğindeki yerel yetki yükseltme zafiyeti ön plana çıkmaktadır.

Bu çözümde öncelikle davet kodu mekanizması incelenerek web uygulamasına kayıt olunmuş, ardından API uç noktaları analiz edilerek Mass Assignment ve Command Injection zafiyetleri keşfedilmiştir. Elde edilen bilgilerle SSH erişimi sağlanmış ve son aşamada OverlayFS kaynaklı CVE-2023-0386 kullanılarak yetki yükseltme gerçekleştirilmiştir.

---

## 01 / Keşif ve Ağ Taraması

Bir sızma testinde ilk aşama, hedef sistemin dışarıya açık servislerini ve saldırı yüzeyini belirlemektir. Bu nedenle OpenVPN bağlantısı kurulduktan sonra hedef IP üzerinde Nmap ile kapsamlı port taraması gerçekleştirildi.

```bash
nmap -sC -sV -p- --min-rate 5000 -oN nmap_initial.txt 10.129.229.174
```

Kullanılan parametreler:

- `-sC`: Nmap'in varsayılan NSE betiklerini çalıştırır.
- `-sV`: Açık portlarda çalışan servislerin sürümlerini tespit etmeye çalışır.
- `-p-`: 1-65535 arasındaki tüm TCP portlarını tarar.
- `--min-rate 5000`: Tarama sırasında saniyede en az 5000 paket gönderilmesini hedefler.
- `-oN`: Tarama sonuçlarını normal metin formatında dosyaya kaydeder.

Tarama sonucunda iki açık TCP portu tespit edildi:

| Port | Servis | Açıklama |
| :--- | :--- | :--- |
| 22/tcp | SSH | Uzak sistem bağlantısı |
| 80/tcp | HTTP | Web uygulaması |

İlk aşamada 80 numaralı port üzerinden web uygulaması incelenmeye başlandı.

### 1.1 / Alan Adının Yapılandırılması

Web uygulamasına erişim sırasında makinenin `2million.htb` alan adını kullandığı görüldü.

Hedef alan adının yerel sistemden çözümlenebilmesi için `/etc/hosts` dosyasına hedef IP eklendi:

```bash
sudo nano /etc/hosts
```

Dosyanın sonuna aşağıdaki kayıt eklendi:

```text
10.129.229.174    2million.htb
```

Ardından tarayıcı üzerinden aşağıdaki adrese erişildi:

```text
http://2million.htb
```

Web uygulamasının Hack The Box temasını kullanan bir platform olduğu görüldü. Uygulamanın bazı bölümlerine erişim için kullanıcı hesabı gerektiğinden öncelikle kayıt mekanizmasının incelenmesine karar verildi.

---

## 02 / Web Uygulaması ve Invite Code Analizi

Uygulamanın kayıt sayfasında hesap oluşturabilmek için bir davet kodu (Invite Code) istendiği görüldü.

Davet kodunun nasıl üretildiğini anlamak için tarayıcı geliştirici araçları açılarak sayfanın JavaScript dosyaları incelendi.

Bu aşamada özellikle aşağıdaki dosya dikkat çekti:

```text
/js/inviteapi.min.js
```

JavaScript dosyalarının incelenmesi, istemci tarafında kullanılan API uç noktalarının ve uygulamanın çalışma mantığının anlaşılmasına yardımcı olabilir.

Dosya içerisinde davet kodu oluşturma işlemiyle ilişkili API çağrıları bulundu.

### 2.1 / Invite API Uç Noktasının İncelenmesi

İlk olarak davet kodu oluşturma yöntemini öğrenmek için aşağıdaki endpoint'e istek gönderildi:

```http
POST /api/v1/invite/how/to/generate
```

Sunucudan dönen yanıt incelendiğinde davet kodu oluşturma işlemiyle ilgili talimatların bulunduğu görüldü.

Ancak talimatların doğrudan okunabilir olmadığı fark edildi. Yapılan incelemede verinin ROT13 yöntemiyle kodlandığı anlaşıldı.

ROT13, İngilizce alfabedeki harfleri 13 karakter kaydırarak dönüştüren basit bir yerine koyma şifreleme yöntemidir. Güvenli bir şifreleme yöntemi değildir; yalnızca metni farklı bir biçimde gösterir.

Örnek:

```text
Hello -> Uryyb
```

Elde edilen talimatlar ROT13 yöntemiyle çözümlendi ve davet kodunun nasıl üretileceği öğrenildi.

### 2.2 / Davet Kodunun Oluşturulması

Talimatlar doğrultusunda davet kodu üretmek için aşağıdaki API endpoint'i kullanıldı:

```http
POST /api/v1/invite/generate
```

İstek sonucunda sunucu tarafından bir davet kodu üretildi.

Dönen verinin Base64 formatında kodlandığı görüldü. Base64, ikili verilerin metin olarak taşınabilmesini sağlayan bir kodlama yöntemidir. Şifreleme değildir ve uygun araçlarla kolaylıkla çözümlenebilir.

Linux üzerinde kodu çözmek için:

```bash
echo "BASE64_CODE" | base64 -d
```

Bu işlem sonucunda kayıt sırasında kullanılabilecek davet kodu elde edildi.

Davet kodu doğrulandıktan sonra kullanıcı kayıt işlemi tamamlandı ve oluşturulan hesapla uygulamaya giriş yapıldı.

Bu aşamada önemli olan nokta, istemci tarafındaki JavaScript dosyalarının incelenmesiyle uygulamanın normal kullanıcı arayüzünde doğrudan gösterilmeyen API işlevlerinin keşfedilebilmesidir.

---

## 03 / API Enumeration ve Yetkilendirme Analizi

Uygulamaya giriş yapıldıktan sonra yalnızca web arayüzündeki özelliklerle yetinilmedi. Uygulamanın arka planda kullandığı API uç noktaları araştırılmaya başlandı.

API Enumeration, uygulamanın sunduğu endpoint'lerin, HTTP metotlarının, parametrelerinin ve kullanıcı yetkilerinin sistematik biçimde incelenmesidir.

Bu aşamada tarayıcı geliştirici araçları ve HTTP isteklerini incelemek için Burp Suite kullanılabilir.

İnceleme sırasında aşağıdaki API uç noktaları dikkat çekti:

| Endpoint | İşlev |
| :--- | :--- |
| `/api/v1` | API bilgileri |
| `/api/v1/user/auth` | Kullanıcı oturum bilgileri |
| `/api/v1/user/vpn/generate` | Kullanıcı VPN yapılandırması |
| `/api/v1/user/vpn/regenerate` | VPN yapılandırmasını yenileme |
| `/api/v1/user/vpn/download` | VPN yapılandırmasını indirme |
| `/api/v1/admin/auth` | Yönetici yetkisi kontrolü |
| `/api/v1/admin/settings/update` | Yönetici ayarlarını güncelleme |
| `/api/v1/admin/vpn/generate` | Yönetici VPN işlemi |

Endpoint'lerin incelenmesi sırasında özellikle kullanıcı oturumunu kontrol eden endpoint üzerinde duruldu:

```http
GET /api/v1/user/auth
```

Sunucudan dönen yanıtta kullanıcının giriş yaptığı ancak yönetici yetkisine sahip olmadığı görüldü:

```json
{
  "loggedin": true,
  "username": "ali",
  "is_admin": 0
}
```

Burada `is_admin` alanı kullanıcının yönetici yetkisini gösteren bir değer olarak dikkat çekti.

Yönetici yetkisini kontrol eden diğer endpoint ise şu şekildeydi:

```http
GET /api/v1/admin/auth
```

Bu endpoint üzerinden mevcut hesabın yönetici yetkisine sahip olup olmadığı kontrol edildi.

Yapılan incelemede yönetici ayarlarını değiştirmek için kullanılan endpoint'in erişim ve veri doğrulama mekanizması araştırılmaya başlandı.

---

## 04 / Mass Assignment ve Broken Access Control

İnceleme sırasında aşağıdaki endpoint bulundu:

```http
PUT /api/v1/admin/settings/update
```

Endpoint'in kullanıcı ayarlarını güncellemek için kullanıldığı anlaşıldı.

Burada dikkat çeken nokta, uygulamanın istemciden gelen verileri nasıl işlediğiydi. Kullanıcıların yalnızca değiştirmeye yetkili oldukları alanların güncellenmesi gerekirken, sunucunun gönderilen alanları yeterince kısıtlamadığı görüldü.

Bu durum **Mass Assignment** zafiyetine işaret etmektedir.

### 4.1 / Mass Assignment Nedir?

Mass Assignment, uygulamanın kullanıcıdan aldığı parametreleri yeterli filtreleme ve yetkilendirme kontrolü olmadan doğrudan bir veri nesnesine aktarması sonucunda oluşur.

Örneğin normal bir kullanıcı profilini güncellerken şu alanları değiştirebilir:

```json
{
  "username": "ali",
  "email": "ali@example.com"
}
```

Ancak uygulama `is_admin` gibi kritik alanları da aynı mekanizmayla güncellemeye izin veriyorsa kullanıcı kendi yetkilerini değiştirebilir.

Bu makinede de benzer bir durum tespit edildi.

### 4.2 / Yetki Alanının Manipüle Edilmesi

Kendi hesabı üzerinden gönderilen güncelleme isteği incelendi ve istek gövdesine aşağıdaki alan eklendi:

```json
{
  "email": "YOUR_EMAIL",
  "is_admin": 1
}
```

İstek gönderildikten sonra sunucunun yanıtında kullanıcının yönetici yetkisinin değiştiği görüldü.

Tekrar aşağıdaki endpoint kontrol edildi:

```http
GET /api/v1/user/auth
```

Yanıtta `is_admin` değerinin `1` olduğu doğrulandı.

Böylece normal kullanıcı hesabı üzerinden yönetici yetkisi elde edilmiş oldu.

Bu zafiyet aynı zamanda **Broken Access Control** kapsamındadır. Çünkü uygulama, kullanıcının gerçekleştirmemesi gereken ayrıcalıklı bir işlemi gerçekleştirmesine izin vermiştir.

Buradaki önemli ayrıntı, yalnızca arayüzde yönetici seçeneklerinin görünmesi değil, sunucunun gerçekten yönetici yetkisini kullanıcı girdisi üzerinden değiştirmesidir.

---

## 05 / Command Injection ve Remote Code Execution

Yönetici yetkisi elde edildikten sonra yönetici API uç noktaları tekrar incelendi.

Özellikle aşağıdaki endpoint dikkat çekti:

```http
POST /api/v1/admin/vpn/generate
```

Endpoint'in VPN yapılandırması üretmek için kullanıldığı anlaşıldı.

Ancak istek içerisinde gönderilen `username` parametresinin sunucu tarafında nasıl işlendiği araştırıldığında, kullanıcı girdisinin sistem komutuna dahil edildiği fark edildi.

Bu durum komut enjeksiyonu açısından test edildi.

### 5.1 / Command Injection Nedir?

Command Injection, bir web uygulamasının kullanıcıdan aldığı verileri uygun şekilde doğrulamadan işletim sistemi komutlarına eklemesi sonucunda ortaya çıkar.

Örneğin uygulama arka planda aşağıdaki gibi bir komut çalıştırıyor olsun:

```bash
some_command USER_INPUT
```

Eğer `USER_INPUT` güvenli şekilde işlenmiyorsa saldırgan özel karakterler aracılığıyla komutun davranışını değiştirebilir.

Linux üzerinde `;` karakteri iki komutun art arda çalıştırılmasını sağlar.

Bu nedenle kullanıcı girdisinin komut içerisinde nasıl kullanıldığını test etmek için basit bir komut enjeksiyonu denemesi gerçekleştirildi.

### 5.2 / Komut Çalıştırmanın Doğrulanması

Aşağıdaki JSON verisi endpoint'e gönderildi:

```json
{
  "username": "ali;id;"
}
```

Sunucudan gelen yanıtta aşağıdaki çıktı elde edildi:

```text
uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

Bu çıktı, hedef sistemde `id` komutunun gerçekten çalıştırıldığını gösterdi.

Sonuçta komutların `www-data` kullanıcısının yetkileriyle çalıştırıldığı doğrulandı.

Çalışma dizinini ve mevcut kullanıcıyı kontrol etmek için şu komutlar da kullanıldı:

```bash
pwd
whoami
```

Çıktılar, komutların web uygulamasının bulunduğu dizinde ve `www-data` yetkileriyle çalıştırıldığını gösterdi.

Böylece web uygulaması üzerinde **Remote Code Execution (RCE)** elde edilmiş oldu.

Ancak bu aşamada elde edilen erişim doğrudan root yetkisi değildi. Komutlar düşük yetkili web sunucusu kullanıcısı üzerinden çalıştırılıyordu.

Bu ayrım, sonraki aşamalarda yetki yükseltme zincirini anlamak açısından önemlidir.

---

## 06 / Hassas Bilgi Keşfi ve SSH Erişimi

Command Injection üzerinden komut çalıştırılabildiği doğrulandıktan sonra hedef sistemdeki uygulama dosyaları incelendi.

Web uygulamalarında yapılandırma dosyaları genellikle veritabanı bağlantı bilgileri, API anahtarları ve diğer hassas bilgileri içerebilir.

Bu nedenle uygulamanın bulunduğu dizin araştırıldı.

Özellikle `.env` dosyası dikkat çekti.

Aşağıdaki komutla dosya içeriği incelendi:

```bash
cat /var/www/html/.env
```

Dosyada veritabanı bağlantı bilgileri bulundu:

```text
DB_HOST=127.0.0.1
DB_DATABASE=htb_prod
DB_USERNAME=admin
DB_PASSWORD=REDACTED
```

Güvenlik nedeniyle gerçek parola yayımlanmamıştır.

### 6.1 / Credential Reuse

Yapılandırma dosyasında bulunan kimlik bilgileri, farklı servislerde aynı parolanın kullanılıp kullanılmadığını araştırmak için değerlendirildi.

Bu durum **Credential Reuse (Kimlik Bilgisi Tekrarı)** olarak adlandırılır.

Bir kullanıcının aynı parolayı birden fazla serviste kullanması, tek bir serviste ortaya çıkan bilgi sızıntısının diğer servislere erişim sağlamasına neden olabilir.

Elde edilen bilgiler SSH servisinde test edildi.

```bash
ssh admin@10.129.229.174
```

Kimlik bilgilerinin geçerli olduğu doğrulandı ve `admin` kullanıcısı olarak SSH bağlantısı sağlandı.

Böylece web uygulamasında elde edilen düşük yetkili komut çalıştırma erişiminden, sistem üzerinde doğrudan SSH oturumuna geçilmiş oldu.

---

## 07 / Sistem İncelemesi ve Kernel Enumeration

SSH erişimi sağlandıktan sonra sistemin işletim sistemi ve çekirdek bilgileri incelendi.

Linux sistemlerde yerel yetki yükseltme zafiyetlerini araştırırken kernel sürümü önemli bir başlangıç noktasıdır.

Aşağıdaki komut çalıştırıldı:

```bash
uname -a
```

Hedef sistemden elde edilen çıktı:

```text
Linux 2million 5.15.70-051570-generic
#202209231339 SMP Fri Sep 23 13:45:37 UTC 2022
x86_64 x86_64 x86_64 GNU/Linux
```

Çekirdek sürümünün eski olması nedeniyle bilinen Linux kernel zafiyetleri araştırıldı.

Bu inceleme sırasında OverlayFS ile ilişkili **CVE-2023-0386** zafiyeti dikkat çekti.

---

## 08 / Yetki Yükseltme — CVE-2023-0386

CVE-2023-0386, Linux çekirdeğinde OverlayFS dosya sistemiyle ilişkili bir yetki yükseltme zafiyetidir.

Bu zafiyet, OverlayFS'in dosya sistemi katmanları arasında dosya sahipliği ve yetki bilgilerini işlerken ortaya çıkan hatalı kontrollerden yararlanır.

### 8.1 / OverlayFS Nedir?

OverlayFS, Linux üzerinde farklı dosya sistemi dizinlerini birleştirerek tek bir görünüm altında sunabilen bir dosya sistemi mekanizmasıdır.

Temel olarak üç bileşen üzerinden çalışır:

- **Lower:** Salt okunur temel dosya sistemi katmanı.
- **Upper:** Değişikliklerin ve yeni dosyaların tutulduğu katman.
- **Merged:** Lower ve Upper katmanlarının birleştirilmiş görünümü.

OverlayFS özellikle container teknolojilerinde ve Linux tabanlı sistemlerde yaygın olarak kullanılır.

CVE-2023-0386 zafiyetinde, dosya sahipliği ve SetUID gibi izin bilgilerinin hatalı işlenmesinden yararlanılarak yetki yükseltme gerçekleştirilebilir.

### 8.2 / Exploit Araştırması

Zafiyeti test etmek için aşağıdaki PoC deposu kullanıldı:

[GitHub — CVE-2023-0386 PoC](https://github.com/xkaneiki/CVE-2023-0386)

Exploit dosyaları yerel makinede hazırlandıktan sonra hedef sisteme aktarıldı.

```bash
scp -r CVE-2023-0386 admin@10.129.229.174:/tmp/
```

Ardından hedef makinede exploit dizinine geçildi:

```bash
cd /tmp/CVE-2023-0386
```

### 8.3 / Exploit'in Derlenmesi

PoC deposunda bulunan kaynak kodların çalıştırılabilir dosyalara dönüştürülmesi gerekiyordu.

Bu işlem için `make` kullanıldı:

```bash
make all
```

Derleme işlemi sonucunda aşağıdaki dosyalar oluşturuldu:

| Dosya | İşlev |
| :--- | :--- |
| `fuse` | FUSE tabanlı dosya sistemi işlemleri |
| `exp` | Yetki yükseltme işlemini gerçekleştiren exploit |
| `gc` | Exploit sürecinde kullanılan yardımcı bileşen |

Derleme sırasında bazı uyarılar görülse de gerekli çalıştırılabilir dosyalar başarıyla oluşturuldu.

### 8.4 / Exploit'in Çalıştırılması

Exploit'in çalışması için iki ayrı SSH oturumu kullanıldı.

**Birinci SSH oturumu:**

```bash
cd /tmp/CVE-2023-0386
./fuse ./ovlcap/lower ./gc
```

Bu komut FUSE tabanlı dosya sistemi işlemini başlattı. İşlem tamamlanmadan terminalin açık bırakılması gerekiyordu.

**İkinci SSH oturumu:**

```bash
cd /tmp/CVE-2023-0386
./exp
```

Exploit çalıştırıldığında aşağıdaki gibi bir çıktı elde edildi:

```text
uid:1000 gid:1000
[+] mount success
total 8
drwxrwxr-x 1 root root ...
-rwsrwxrwx 1 nobody nogroup ... file
[+] exploit success!
```

Çıktıda `mount success` ifadesi dosya sistemi bağlama işleminin başarılı olduğunu, `exploit success!` ifadesi ise exploit işleminin tamamlandığını göstermektedir.

Bu aşamada CVE-2023-0386 kullanılarak yerel yetki yükseltme gerçekleştirildi.

Root erişimini doğrulamak ve root bayrağını okumak için:

```bash
whoami
id
cd /root
cat root.txt
```

Bu işlemle makinenin son aşaması tamamlandı.

---

## 09 / Saldırı Zincirinin Özeti

TwoMillion makinesindeki saldırı zinciri, birbirini takip eden birkaç farklı güvenlik probleminin bir araya gelmesiyle tamamlandı.

| Aşama | Teknik | Elde Edilen Sonuç |
| :--- | :--- | :--- |
| 1 | Reconnaissance | SSH ve HTTP servislerinin keşfi |
| 2 | JavaScript Analysis | Invite API uç noktalarının keşfi |
| 3 | ROT13 / Base64 | Davet kodunun elde edilmesi |
| 4 | API Enumeration | Uygulamanın API yapısının anlaşılması |
| 5 | Mass Assignment | Yönetici yetkisi elde edilmesi |
| 6 | Command Injection | `www-data` yetkisiyle komut çalıştırılması |
| 7 | Information Disclosure | `.env` dosyasından kimlik bilgisi elde edilmesi |
| 8 | Credential Reuse | SSH erişiminin sağlanması |
| 9 | CVE-2023-0386 | Yerel yetki yükseltme |

Bu makinede dikkat çeken nokta, tek bir zafiyetin doğrudan root erişimi sağlamamasıdır. Web uygulamasındaki yetkilendirme problemi, komut enjeksiyonu, hassas bilgi sızıntısı ve yerel kernel zafiyeti birlikte kullanılarak tam sistem erişimine ulaşılmıştır.

---

## 10 / Güvenlik Önerileri

Makinede tespit edilen güvenlik problemlerinin giderilmesi için aşağıdaki önlemler uygulanmalıdır.

**1. API Yetkilendirme Kontrolleri**

Her API isteğinde kullanıcının kimliği ve rolü sunucu tarafında doğrulanmalıdır. Yönetici işlemleri yalnızca yetkili kullanıcılar tarafından gerçekleştirilebilmelidir.

**2. Mass Assignment Koruması**

Kullanıcıdan gelen parametreler doğrudan veri nesnelerine aktarılmamalıdır. Güncellenmesine izin verilen alanlar açıkça tanımlanmalı ve `is_admin` gibi kritik alanlar istemci girdisinden bağımsız yönetilmelidir.

**3. Command Injection Koruması**

Kullanıcı girdileri doğrudan işletim sistemi komutlarına eklenmemelidir. Mümkün olduğunda güvenli sistem API'leri tercih edilmeli, zorunlu komut çalıştırma durumlarında parametreler ayrı argümanlar olarak aktarılmalı ve girdi doğrulaması yapılmalıdır.

**4. Hassas Bilgilerin Korunması**

`.env` dosyaları web kök dizininden erişilemeyecek şekilde konumlandırılmalı ve dosya izinleri sınırlandırılmalıdır. Veritabanı parolaları ile servis kimlik bilgileri güvenli biçimde saklanmalıdır.

**5. Credential Reuse Önlemi**

Aynı parolanın farklı servislerde kullanılmasından kaçınılmalıdır. Her servis için benzersiz ve güçlü parolalar kullanılmalı, hassas kimlik bilgileri düzenli olarak yenilenmelidir.

**6. Kernel Güncellemeleri**

CVE-2023-0386 gibi bilinen çekirdek zafiyetlerine karşı sistemler güncel ve güvenlik yamaları uygulanmış Linux kernel sürümlerini kullanmalıdır.

**7. En Az Yetki İlkesi**

Web uygulaması süreçleri ve servis hesapları yalnızca ihtiyaç duydukları dosya ve sistem izinlerine sahip olmalıdır. Böylece bir web uygulaması ele geçirilse bile saldırganın hareket alanı sınırlandırılabilir.

---

## 11 / Öğrendiklerim

TwoMillion çözümü sırasında özellikle aşağıdaki konularda pratik kazanıldı:

- Nmap ile servis ve port keşfi.
- JavaScript dosyaları üzerinden API uç noktalarının keşfedilmesi.
- ROT13 ve Base64 kodlama yöntemlerinin incelenmesi.
- HTTP istekleri ve API yanıtlarının analiz edilmesi.
- Mass Assignment ve Broken Access Control zafiyetlerinin anlaşılması.
- Command Injection üzerinden uzaktan komut çalıştırmanın doğrulanması.
- Linux yapılandırma dosyalarında hassas bilgi araştırılması.
- SSH üzerinden sistem erişimi.
- Linux kernel zafiyetlerinin araştırılması.
- OverlayFS ve CVE-2023-0386 kullanılarak yerel yetki yükseltme.

---

<a href="{{ '/' | relative_url }}">← Ana Sayfaya Dön</a>

</div>
