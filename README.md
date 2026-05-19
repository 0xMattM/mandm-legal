# mandm-legal

Repositorio **solo** para la política de privacidad de PDF Tools (GitHub Pages).

No incluye código de la app ni keystores.

## URL final

```text
https://TU_USUARIO_GITHUB.github.io/mandm-legal/
```

(`index.html` en la raíz del repo.)

## Publicar (resumen)

1. En GitHub: **New repository** → nombre `mandm-legal` → **Public** → sin README.
2. En esta carpeta (`D:\mandm-legal` después del script):

```powershell
git add index.html README.md
git commit -m "Add PDF Tools privacy policy"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/mandm-legal.git
git push -u origin main
```

3. Repo → **Settings** → **Pages** → Branch `main`, folder **/ (root)** → Save.
4. Esperá unos minutos y abrí la URL en el celular.
5. Pegá la URL en `apps/pdf-tools/lib/config/store_config.dart` y en Play Console.

Copia editable del HTML en el monorepo: `docs/pdf-tools-privacy.html`.
