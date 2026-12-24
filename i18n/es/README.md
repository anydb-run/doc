# Repositorio de documentación de AnyDB

Repositorio unificado de documentación multilingüe de AnyDB. Centraliza el código fuente de documentación `i18n/` y las traducciones en múltiples idiomas del motor principal y de los repositorios periféricos, evitando que un gran volumen de archivos de traducción inflé el tamaño de los repositorios de código.

## Mapeo de directorios

Los directorios `i18n` de la raíz de cada repositorio de código y de cada subcrate apuntan a las rutas correspondientes de este repositorio mediante enlaces simbólicos relativos:

- [anydb](https://atomgit.com/anydb/anydb): `anydb/i18n` y `anydb/<layer>/<crate>/i18n`
- [compat](https://atomgit.com/anydb/compat): `compat/i18n`
- [bench](https://atomgit.com/anydb/bench): `bench/i18n`
- [ref](https://atomgit.com/anydb/ref): `ref/i18n`

## Traducción y generación

En la raíz del repositorio, ejecute `i18n-site` (que lee `i18n.nt` de la raíz, con `zh` como idioma fuente y escanea `./**/i18n`); a continuación, en cada repositorio de código, ejecute `bun x mdt .` para generar el `README.md` más reciente a partir de `README.mdt`.
