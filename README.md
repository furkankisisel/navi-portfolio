# Furkan Çalık — Navi Portfolio

Furkan Çalık için hazırlanan, Three.js tabanlı etkileşimli portfolyo sitesi.

## Yerel önizleme

```powershell
node server.js
```

Ardından `http://localhost:4173` adresini açın.

## Yayın

Site statik dosyalardan oluşur ve GitHub Pages üzerinde doğrudan çalışır.

## 3D model

`navi-tripo-web.glb` sadeleştirilmiş ve Meshopt ile sıkıştırılmıştır. Modeli değiştirirsen aynı işlemi uygula:

```bash
npx @gltf-transform/cli optimize kaynak.glb navi-tripo-web.glb --compress meshopt --simplify true --simplify-ratio 0.25 --simplify-error 0.0005 --texture-compress false
```
