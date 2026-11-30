# Hasibe Öğretmen Portalı

Paket, Node.js 24 veya üzeri çalıştırabilen bir sunucu içindir. Portalı bir alan adı veya alt alan adının kökünde yayımlayın. Giriş işlemleri Express üzerinden yürütüldüğü için yalnızca statik dosya sunan barındırma yeterli değildir.

1. ZIP dosyasını açın ve terminalde `sunucu` klasörüne geçin.
2. `.env.example` dosyasını `.env` adıyla kopyalayın veya barındırma panelinden aynı ortam değişkenlerini tanımlayın.
3. `PORTAL_USERNAME` ve `PORTAL_PASSCODE` için kendi kullanıcı adınızı ve güçlü bir parola belirleyin. `SESSION_SECRET` için aşağıdaki komutun ürettiği değeri kullanın.
4. `npm install --include=dev` ve ardından `npm run build` komutlarını çalıştırın.
5. `npm start` ile uygulamayı başlatın. Panel başlangıç dosyası istiyorsa `start.mjs` seçin. Panel port sağlıyorsa onun değerini kullanın. Varsayılan port 3000'dir.
6. Alan adını HTTPS üzerinden Node.js uygulamasına yönlendirin. Giriş ekranını açıp belirlediğiniz hesapla oturum açın.

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Yoklama, notlar ve diğer portal kayıtları mevcut projede tarayıcıda tutulur. Yeni alan adı veya farklı tarayıcı kullanıldığında eski kayıtlar otomatik olarak taşınmaz.
