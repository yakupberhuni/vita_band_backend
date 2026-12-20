# QA Firebase ayrımı

QA bildirim testleri gerçek `vita-band` Firebase projesinden ve gerçek kullanıcı token'larından ayrılmalıdır.

## Gerekli kaynaklar

1. Firebase Console'da ayrı bir QA projesi oluşturun (ör. `vita-band-qa`).
2. QA Android uygulamasını QA paket yapılandırmasıyla kaydedin ve QA `google-services.json` dosyasını Flutter tarafında kullanın.
3. QA projesi için ayrı Firebase Admin servis hesabı oluşturun.
4. Servis hesabı JSON dosyasını depo dışında, yalnızca yerel makinede saklayın; Git'e eklemeyin.

Örnek dosya: `.env.qa.example`. Gerçek yerel dosya `.env.qa` adını almalı ve `.gitignore` kapsamındadır.

## QA backend başlatma

Uygulamanın `.env` dosyasını değiştirmeden süreç değişkenleriyle başlatın:

```bash
DB_NAME=ulgen_test \
PORT=3001 \
GOOGLE_APPLICATION_CREDENTIALS=/Users/<kullanici>/.secrets/vita-band-qa-firebase-adminsdk.json \
ENABLE_PUSH_WORKER=false \
npm start
```

Gerçek FCM gönderimi gereken kontrollü QA testinde `ENABLE_PUSH_WORKER=true` yalnızca bu QA sürecine verilebilir. Başlatmadan önce `ulgen_test` kuyruğunda eski `queued`/`sending` kayıt bulunmadığı doğrulanmalıdır. Gerçek `ulgen` süreci ve gerçek Firebase servis hesabı bu komuttan etkilenmez.

QA ve gerçek ortamın ayrıldığı başlangıç logunda şu üç değer doğrulanmalıdır:

- `DB_NAME=ulgen_test`
- QA servis hesabının `project_id` değeri (`vita-band` olmamalı)
- QA portu (`3001`)

Servis hesabı anahtarı, FCM token, JWT veya parola bu belgeye yazılmamalıdır.
