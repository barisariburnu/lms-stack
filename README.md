# LMS Stack

LMS Stack, çevrimiçi kurs yayımlamak ve satmak için geliştirilmiş bir öğrenme yönetim sistemi (LMS) uygulamasıdır. Ziyaretçiler yayımlanan kursları inceleyebilir, öğrenciler satın aldıkları kurslara erişip ilerlemelerini takip edebilir, yöneticiler ise kursları ve ders içeriklerini yönetebilir.

## Özellikler

| Alan | Kapsam |
| --- | --- |
| Kurs kataloğu | Yayımlanan kursları listeleme ve kurs ayrıntılarını görüntüleme |
| Öğrenci paneli | Kayıtlı kurslara erişim, ders videoları ve tamamlanan derslerin takibi |
| Yönetim paneli | Kurs oluşturma ve yayımlama, bölüm ve dersleri düzenleme, sürükleyerek sıralama ve kayıt istatistikleri |
| Kimlik doğrulama | Better Auth ile GitHub girişi ve Resend üzerinden e-postayla gönderilen tek kullanımlık giriş kodu |
| Ödeme | Stripe Checkout ile kurs satın alma ve ödeme webhook’u üzerinden kurs kaydını etkinleştirme |
| Medya | Kurs görselleri ve ders videoları için Amazon S3 ve önceden imzalanmış yükleme bağlantıları |

Uygulama Next.js 16 App Router, React 19 ve TypeScript kullanır. Veriler PostgreSQL’de tutulur ve Prisma 7 ile yönetilir. Arayüz Tailwind CSS 4 ve shadcn/ui bileşenlerini, ders düzenleyicisi ise Tiptap’i kullanır.

## Yerel kurulum

Bun, Node.js 22.12 veya daha güncel bir 22.x sürümü ve bir PostgreSQL geliştirme veritabanı kullanın. [Prisma 7 sistem gereksinimleri](https://www.prisma.io/docs/orm/v7/reference/system-requirements)

```bash
git clone https://github.com/barisariburnu/lms-stack.git
cd lms-stack
```

### 1. Ortam değişkenlerini hazırlayın

[`.env.example`](.env.example) dosyasını depo kökünde `.env` adıyla kopyalayın. Örnek değerleri kendi geliştirme ortamınızın değerleriyle değiştirin. Uygulamanın başlangıçta beklediği değişkenler [`lib/env.ts`](lib/env.ts) dosyasında tanımlıdır.

| Kullanım | Değişkenler |
| --- | --- |
| PostgreSQL bağlantısı | `DATABASE_URL` |
| Better Auth | `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL` |
| GitHub ile giriş | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` |
| E-posta ile giriş kodu | `RESEND_API_KEY` |
| S3 bağlantısı | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_ENDPOINT_URL_S3`, `AWS_ENDPOINT_URL_IAM`, `AWS_REGION` |
| Tarayıcıda medya adresleri | `NEXT_PUBLIC_S3_BUCKET_NAME_IMAGES`, `NEXT_PUBLIC_AWS_REGION` |
| Stripe Checkout ve webhook | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` |

Yerelde `BETTER_AUTH_URL` için `http://localhost:3000` kullanın. GitHub OAuth geri dönüş adresi `/api/auth/callback/github` yolunu kullanır. E-posta ile giriş için [`lib/auth.ts`](lib/auth.ts) dosyasındaki gönderen adresinin Resend hesabınızda kullanılabilir olması gerekir. `NEXT_PUBLIC_` değişkenleri tarayıcıya açıktır. Gizli değerleri `.env` içinde saklayın ve bu dosyayı Git’e eklemeyin.

### 2. Bağımlılıkları kurun ve veritabanını hazırlayın

```bash
bun install --frozen-lockfile
bunx prisma db push
bun run dev
```

Kurulum sırasında `postinstall` betiği Prisma istemcisini üretir. `db push` işlemi, [`prisma/schema.prisma`](prisma/schema.prisma) şemasını `DATABASE_URL` ile belirttiğiniz yerel geliştirme veritabanına uygular.

### 3. Uygulamayı açın

- [Kurs kataloğu](http://localhost:3000/courses)
- [Giriş](http://localhost:3000/login)
- [Öğrenci paneli](http://localhost:3000/dashboard)
- [Yönetim paneli](http://localhost:3000/admin)

Yerel ortamda ilk yönetici için önce kendi hesabınızla giriş yapın. Ardından `bunx prisma studio` ile geliştirme veritabanını açıp ilgili kullanıcının `role` değerini `ADMIN` olarak ayarlayın. Yeni oturum açtıktan sonra yönetim paneline erişebilirsiniz.

## Üretim derlemesi

Üretim ortamına aynı değişkenleri tanımlayın ve `BETTER_AUTH_URL` değerini uygulamanın HTTPS adresine ayarlayın. Stripe’ın `checkout.session.completed` olayını `/api/webhook/stripe` yoluna yönlendirin. Uygulama bu olayı doğruladıktan sonra ilgili kurs kaydını etkinleştirir.

```bash
bun run build
bun run start
```

ESLint denetimini `bun run lint` ile çalıştırabilirsiniz.

## Depo yapısı

| Konum | İçerik |
| --- | --- |
| [`app/`](app) | Kurs kataloğu, öğrenci ve yönetim panelleri, giriş ve API rotaları |
| [`app/data/`](app/data) | Veritabanı sorguları ve erişim denetimleri |
| [`components/`](components) | Arayüz, dosya yükleme ve içerik düzenleme bileşenleri |
| [`lib/`](lib) | Prisma, Better Auth, Resend, S3, Stripe ve ortam yapılandırması |
| [`prisma/schema.prisma`](prisma/schema.prisma) | Kurs, bölüm, ders, kayıt ve ders ilerlemesi modelleri |
