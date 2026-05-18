# AidatPanel

Apartman ve site yönetimi için full-stack platform — Node.js API + Flutter mobil uygulama.

## Yapı

| Klasör | Açıklama |
|--------|----------|
| `backend/` | Node.js + Express + Prisma + PostgreSQL API |
| `mobile/` | Flutter (iOS / Android) mobil uygulama |
| `docker-compose.yml` | Yerel PostgreSQL |

## Hızlı başlangıç

### Backend

```bash
docker compose up -d
cd backend
cp .env.example .env   # gerekirse düzenle
npm install
npx prisma migrate deploy
npm run dev            # http://127.0.0.1:4200
```

### Mobile

```bash
cd mobile
flutter pub get
flutter run -t lib/main_dev.dart
```

## Dokümantasyon

- [AIDATPANEL.md](./AIDATPANEL.md) — Master referans (API, modeller, fazlar)
- [PLAN.md](./PLAN.md) — Geliştirme planı ve ilerleme
- [FLUTTER-BACKEND.md](./FLUTTER-BACKEND.md) — Flutter ↔ API entegrasyonu
- [YUSUF_YAPILANLAR_BİLDİRİM.md](./YUSUF_YAPILANLAR_BİLDİRİM.md) — Bildirim modülü checkpoint
- [ANALIZ_RAPORU.md](./ANALIZ_RAPORU.md) — Proje analiz raporu

## API

Base URL (dev): `http://127.0.0.1:4200/api/v1`

Postman: `backend/postman/AidatPanel-Notifications.postman_collection.json`

## Lisans

Özel proje — Yusuf KARAGÜZEL / [Majestelerinizz](https://github.com/Majestelerinizz)
