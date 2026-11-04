# Nosense Free

Pixel Worlds icin ucretsiz Nosense istemcisi.

## Indirme

En son surum: [Releases](https://github.com/lerizan/nosense-free/releases/latest) -> `Nosense.exe`

Istemci kendini otomatik gunceller: her acilista bu depodaki en son surume bakar,
dosyayi yalnizca `github.com` / `release-assets.githubusercontent.com` uzerinden HTTPS ile
indirir ve `update.json` icindeki SHA-256 + boyut ile dogrular.

## Icerik

Ucretsiz surumde 48 modul var: ESP, gorsel efektler, hareket (fly, speed, jump hack),
koruma (GodMode, anti-spike, anti-bounce), HUD, Discord RPC, Auto Attack ve **Auto Farm**
(Botting > General).

## Dogrulama

Her yayinda `Nosense.exe` dosyasinin SHA-256 degeri release notlarinda ve `update.json`
icinde yazilidir; indirdiginiz dosyayi `certutil -hashfile Nosense.exe SHA256` ile
karsilastirabilirsiniz.
