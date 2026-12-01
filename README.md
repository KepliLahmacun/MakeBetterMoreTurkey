# Make Better More Turkey — Hearts of Iron IV Modu

**Türkiye** için **alternatif tarih** modu — Paradox **Hearts of Iron IV**.

- **Oyun içi ad:** `Make Better More Turkey`
- **Mod sürümü:** `0.1`
- **Desteklenen oyun sürümü:** `1.15.*` *(diğer modların çoğundan farklı!)*
- **Kategoriler (tags, `descriptor.mod`):** Alternative History, Historical, National Focuses, Events, Gameplay
  *(Not: klasördeki eski dış `.mod` ayrıca `Map` + `Military` içeriyordu; asıl oyun `descriptor.mod`'unu okur.)*
- **Dil:** `localisation/english` + `localisation/turkish`
- **Yapay zeka destekli:** Evet; bu mod yapay zeka desteğiyle hazırlanmıştır. İçerik kapsamlı oyun içi testten geçmemiş olabilir; hatalar çıkabilir.

## İçerik

Repo kökü = mod klasörü. Varsa klasörler:

- `common/` — `characters`, `countries`, `country_leader`, `decisions`, `ideas`, `military_industrial_organization`, `national_focus`, `on_actions`, `scripted_effects`, `scripted_guis`, `scripted_localisation`, `scripted_triggers`, `unit_medals`
- `events/` — `mbmt_ataturk_health_events.txt`
- `gfx/` — `entities`, `flags`, `interface`, `super_events`
- `history/`, `interface/`, `sound/`
- `localisation/english`, `localisation/turkish`
- `descriptor.mod`

**Not:** AI çalışma dosyaları (`.kiro/`, `scratch/`, `tools/`) bu repo'ya dahil edilmedi. Küçük resim (`picture`/thumbnail) tanımlı değil.

## Kurulum (Hearts of Iron IV)

1. Bu repo'nun **içindeki dosyaları** şu klasöre kopyala/clone'la:
   `.../Hearts of Iron IV/mod/MakeBetterMoreTurkey`
2. `.../Hearts of Iron IV/mod/` dizininde `MakeBetterMoreTurkey.mod` adında bir dosya oluştur; içine repo'daki `descriptor.mod` içeriğini koyup `path` satırını ekle:

   ```
   name="Make Better More Turkey"
   path="mod/MakeBetterMoreTurkey"
   supported_version="1.15.*"
   ```

3. Başlatıcıda (Launcher) modu etkinleştir, **yeni oyun** başlat. **HOI4 1.15.\*** ile kullan.

## Lisans

MIT — bkz. `LICENSE`. Vanilla HOI4 / Paradox içeriği kendi şartlarına tabidir.
