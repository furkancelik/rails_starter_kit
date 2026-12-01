# rails_starter_kit

[English](README.md) · **Türkçe**

Rails 4.1 scaffold'uyla üretilmiş küçük bir görev yöneticisi; Mart 2015'te Ruby on Rails öğrenirken yazdım.

> **Durum:** Arşivlendi. 2015 tarihli öğrenme projesi; kayıt için duruyor, artık geliştirilmiyor.

Adına rağmen yeniden kullanılabilir bir başlangıç kiti değil: tek bir scaffold kaynağı (`Task`) olan
bir `rails new` uygulaması. Eski README'deki adı "Görev Yöneticisi Uygulaması" idi. Alan adları
Türkçe: `gorev`, `aciklama`, `tamamlandi`.

## Özellikler
- `/tasks` altında görev ekleme, listeleme, görüntüleme, düzenleme ve silme; HTML ve JSON (Jbuilder) olarak
- Doğrulamalar: görev 5–255 karakter, açıklama en az 10 karakter olmalı
- Generator'ın ürettiği controller testleri (doğrulamalar eklendikten sonra güncellenmedi)

## Kullanılan teknolojiler
- Ruby on Rails 4.1.8, SQLite3
- jQuery, Turbolinks, Jbuilder, Sass
- `coffee-script-source` 1.8.0'a sabitlendi (o dönem Windows'taki ExecJS hatasının bilinen çözümü)

## Yerelde çalıştırma
```bash
bundle install
bin/rake db:migrate
bin/rails server
```

Sonra http://localhost:3000/tasks adresini aç (kök rota tanımlı değil).

> 2015'te Windows'ta Rails 4.1 için yazıldı (`Gemfile.lock` platformu `x86-mingw32`); güncel
> sürümlerde çalışması için büyük olasılıkla güncelleme gerekir.

## İlgili projeler
- [rails-on-form](https://github.com/furkancelik/rails-on-form) — ertesi hafta yazdığım kayıt ve giriş uygulaması
- [HizliRuby](https://github.com/furkancelik/HizliRuby) — aynı hafta yazdığım Türkçe Ruby notları
