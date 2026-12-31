# Sanal Temsilcim

Sanal Temsilcim, öğrencilerin ve akademisyenlerin ders bazında iletişim kurmasını, belge paylaşmasını, anketlere katılmasını ve akademik süreçleri yönetmesini sağlayan bir REST API projesidir. Java 17 (LTS), Spring Boot, PostgreSQL, JWT ve STOMP/WebSocket kullanır. Dört görev ayrı Java paketlerinde, tek backend uygulamasında çalışır.

## Projeyi anlamak için nereden başlamalıyım?

Önce Academic modülündeki kullanıcı ve ders kimliklerini öğren. Ardından aşağıdaki görevlerde bir HTTP isteğinin controller'dan service'e, tasarım kalıbına ve veri erişimine nasıl geçtiğini takip et. Her rehber gerçek sınıf ve metot isimlerini kullanır.

- [1 — İletişim — sınıflar ve istek akışları](docs/gorev1_communication/Sinif_ve_Metotlar.md)
- [2 — Kaynak ve bildirim — sınıflar ve istek akışları](docs/gorev2_resource/Sinif_ve_Metotlar.md)
- [3 — Etkileşim — sınıflar ve istek akışları](docs/gorev3_interaction/Sinif_ve_Metotlar.md)
- [4 — Akademik altyapı — sınıflar ve istek akışları](docs/gorev4_academic/Sinif_ve_Metotlar.md)

## Ortak mimari

```text
Postman / Swagger
      ↓ HTTP + JWT
SecurityConfig → JwtService
      ↓
Controller → Service / Facade → Repository / JdbcTemplate → PostgreSQL
                  ↓
          Tasarım kalıpları ve olaylar → Bildirim / WebSocket
```

Controller isteği alır; service iş kurallarını uygular; repository veya JDBC veriyle çalışır. DTO istemciyle taşınan veridir, entity ise kalıcı kaydı temsil eder. AcademicAccess modüllerin ortak kimlik ve ders erişim denetimini sağlar. Dosyaların içeriği yerel depoda tutulur.

## Yeni bilgisayarda kurulum

### 1. Java 17 ve Maven

JDK 17 ve PostgreSQL kurun. Bilgisayarınızın `JAVA_HOME` değişkenini kendi JDK 17 klasörünüze ayarlayın. `PATH` içinde bu JDK’nın `bin` dizini öncelikli olsun. IDE'yi yeniden açın. `java -version` ve `javac -version` çıktılarında 17 görmelisiniz.

Backend komutlarını `backend` klasöründe çalıştırın. Projedeki Maven Wrapper, Maven 3.9.12'yi ilk çalıştırmada indirir. Ayrı Maven kurulumu gerekmez. İlk derlemede internet bağlantısı gerekir. Windows'ta `.\mvnw.cmd`, macOS ve Linux'ta `sh ./mvnw` kullanın.

### 2. PostgreSQL bağlantısı

PostgreSQL hizmetini başlatın. **Yalnızca boş kurulumda** `sanal_temsilcim` veritabanını oluşturun. pgAdmin veya DBeaver'da bu veritabanını seçip [complete_schema.sql](database/complete_schema.sql) dosyasını bir kez çalıştırın. İsterseniz ardından [seed_data.sql](database/seed_data.sql) ile örnek hesapları yükleyin. Örnek dosyalar `backend/uploads` altındadır. Mevcut veritabanı için bu adımı atlayın.

`backend/.env.example` dosyasını aynı klasöre `.env` adıyla kopyalayın. Zaten bir `.env` varsa kendi değerlerinizi orada kontrol edin.

```properties
DB_URL=jdbc:postgresql://localhost:5432/sanal_temsilcim
DB_USERNAME=postgres
DB_PASSWORD=
```

Kendi sunucu adresinizi, portunuzu, veritabanı adınızı, kullanıcı adınızı ve parolanızı girin. `local` profili bu dosyayı Java properties biçiminde okur. Aynı isimli ortam değişkenleri varsa onlar önceliklidir. Kişisel `.env` dosyanızı paylaşmayın. ZIP hazırlarken bu dosyayı ve `backend/target` klasörünü dışarıda bırakın.

### 3. Derleme ve başlatma

Windows'ta `backend` dizininde çalıştırın:

```text
.\mvnw.cmd -v
.\mvnw.cmd clean package
.\mvnw.cmd -Dspring-boot.run.profiles=local spring-boot:run
```

macOS ve Linux:

```sh
sh ./mvnw -v
sh ./mvnw clean package
sh ./mvnw -Dspring-boot.run.profiles=local spring-boot:run
```

Wrapper sürüm çıktısında Maven 3.9.12 ve Java 17 görünmelidir. `clean` önceki derleme dosyalarını temizler. Maven Compiler Plugin `--release 17` ile Java 17 API'lerini ve sınıf sürümü 61'i hedefler. Java 25'in oluşturduğu 69 sürümlü sınıflarla karşılaşırsanız IDE ve sunucuyu durdurup Maven projesini yeniden yükleyin ve temiz derlemeyi tekrarlayın.

**Derleme ile testleri ayırma.** Mevcut Spring testleri `ST_JWT_SECRET` eksik olduğunda uygulama bağlamını açamayabilir. Uygulamayı çalıştırmak için `backend/.env` ile yukarıdaki `local` komutunu kullanın. Yalnızca paket oluşturmanız gerekiyorsa Windows'ta `.\mvnw.cmd clean package -DskipTests`, macOS/Linux'ta `sh ./mvnw clean package -DskipTests` çalıştırın. Bu seçenek testleri derler ama çalıştırmaz. Varsayılan derlemede testler açıktır.

Paketlenmiş uygulamayı `backend` içinden şu şekilde başlatabilirsiniz:

```text
java -jar target/sanal-temsilcim-0.0.1-SNAPSHOT-app.jar --spring.profiles.active=local
```

Başlatma yöntemlerinden birini seçin. Yerel profil sunucuyu yalnızca bu bilgisayarda açar. `ST_JWT_SECRET` verilmediyse yeniden başlatıldığında yeni bir anahtar oluşturulur. Tekrar giriş yapın. Boş kurulumda ilk yönetici için `ST_ADMIN_EMAIL` ve `ST_ADMIN_PASSWORD` değişkenlerini birlikte ayarlayabilirsiniz. Hibernate var olan şemayı doğrular.

### 4. IDE ve frontend

- **IntelliJ IDEA** üzerinden `backend` klasörünü Maven projesi olarak açın. **Project SDK** için JDK 17, **Maven home** için **Use Maven wrapper**, **Maven Runner → JRE** için **Project JDK** seçin. Maven'i yeniden yükleyip **Sanal Temsilcim (Yerel)** ayarını çalıştırın.
- **VS Code** ile `backend` klasörünü açın. Java Extension Pack kurulu olmalı. **Java: Configure Java Runtime** ekranında proje için JavaSE-17'yi kontrol edin. **Run and Debug** menüsünden yerel yapılandırmayı seçin. Java dil sunucusu kendi JDK'sını kullanabilir.

## Arayüzü çalıştırma

Backend'i 8080 portunda açık bırakın. Node.js 22.12 veya daha yeni bir sürümle proje kökünden şu komutları çalıştırın:

```sh
cd frontend
npm ci
npm run dev
```

[Öğrenci ve yönetim portalını açın](http://localhost:5173). İlk kurulumdan sonra `frontend` içinde `npm run dev` yeterlidir. Bağımlılıklar değiştiğinde `npm ci` komutunu tekrarlayın. Derleme için `npm run build`, derlenen arayüzü aynı yerel API ile incelemek için `npm run preview` kullanın.

- Öğrenci kendi derslerinden programa, soru ve cevaplara, belgelere, oylamalara, ekiplere ve taleplerine ulaşır. Temsilciye tanımlanan talep yetkisi seçili derse göre uygulanır.
- Akademisyen derslerini ve oturumlarını yönetir. Danışmanı olduğu sınıfları, ders kayıtlarını ve öğrenci taleplerini görür.
- Yönetici kullanıcıları, fakülte ve bölümleri, dönemleri, sınıfları, derslikleri, dersleri ve raporları yönetir.

Ders sayfalarında üstteki listeden şubeyi seçin. Kayıt sırasında bölüm numarası gerekir. Yönetici bu numarayı **Bölümler** sayfasında görebilir. Yeni öğrencinin hesabı yönetici tarafından etkinleştirilince giriş yapılabilir.

Vite, `/api` isteklerini ve `/ws-notifications` bağlantısını Spring Boot'a yönlendirir. Yerel backend adresi farklıysa `frontend/vite.config.js` içindeki `target` değerini ayarlayın ve Vite'ı yeniden başlatın. Oturum anahtarı sekme belleğinde tutulur. Bildirim merkezi kişisel STOMP kanalını dinler ve okunmamış sayısını ayrıca sunucudan yeniler. E-posta ve harici anlık iletim için sunucu tarafındaki sağlayıcıların yapılandırılması gerekir.

## Swagger ve oturum

Swagger UI, [localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html) adresindedir. OpenAPI JSON için [v3/api-docs](http://localhost:8080/v3/api-docs) yolunu kullanın.

`POST /api/auth/login` isteğine `eposta` ve `parola` alanlarını verin. Yanıttaki `accessToken` değerini Swagger Authorize alanına ekleyin. Doğrudan HTTP isteklerinde `Authorization: Bearer <token>` kullanın. `POST /api/auth/logout` o oturumu sunucuda iptal eder. Kendi kaydını yapan öğrenci yönetici etkinleştirmesinden sonra giriş yapabilir.

| Yerel örnek hesap | Rol |
| --- | --- |
| admin@demo.example | Admin |
| akademisyen@demo.example ve akademisyen2@demo.example | Akademisyen |
| ogrenci@demo.example, ogrenci2@demo.example ve ogrenci3@demo.example | Öğrenci |

Örnek hesapların parolası `StDemo-2026!Local` ve yalnızca sunum verisi içindir. İlk iki öğrenci şube 01’e, üçüncü öğrenci şube 02’ye kayıtlıdır.

## WebSocket

`ws://localhost:8080/ws-notifications` üzerinde STOMP CONNECT çerçevesine Bearer token ekleyin. Kişisel bildirim hedefi `/user/queue/notifications` olur. SockJS istemcisi için `/ws-notifications-sockjs` yolu kullanılabilir. Harici SMTP ve FCM göndericileri yapılandırılana kadar uygulama içi kanal kullanılır.


## Ek kaynaklar

[Postman kullanım rehberi](postman/Postman_Kullanim_Rehberi.md). Her görev klasöründe API, SQL ve UML belgeleri de bulunur.

## Katkıda Bulunanlar
- [Yağmur Seda Yılmaz](https://github.com/ygmrsd0-alt)
- [Birgül Güngör](https://github.com/BrglGngr1056)
