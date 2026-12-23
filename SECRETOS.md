# Auditoría de secretos — Reto 3, Módulo 1.1

> Todos los datos de este reto son ficticios.

## 1. Qué hice
1. Subí por error un `appsettings.json` con una contraseña ficticia (commit 5ae1c8e).
2. Seguí trabajando y lo "enterré" con otro commit (687e25a).
3. Agregué `.gitignore`, pero Git siguió vigilando el archivo.
4. Lo saqué de Git con `git rm --cached` (commit 1f494c2). El archivo sigue en mi disco.
5. Audité el historial y demostré que el secreto sigue ahí.

## 2. Por qué `.gitignore` no bastó
`.gitignore` solo evita que se agreguen archivos que Git **todavía no** vigila.
`appsettings.json` ya estaba versionado, por eso fue necesario `git rm --cached`.
Y aun así, el commit viejo con la contraseña sigue existiendo.

## 3. Evidencia de que el secreto sigue en el historial
- `git log -p -- appsettings.json`: la contraseña aparece en los diffs.
- `git log --all -S "NoEsReal123"`: encuentra los 2 commits en un segundo.
- `git show 5ae1c8e:appsettings.json`: muestra el archivo completo del pasado.

## 4. ¿Qué hace `git filter-repo`?
- Reescribe **todo el historial**, quitando el archivo de todos los commits.
- Cambia los identificadores (hash) de los commits desde ese punto.
- Obliga a hacer `push --force` y a que todo el equipo vuelva a clonar.
- **No** borra las copias que ya existen: clones de compañeros, forks,
  cachés, respaldos o lo que alguien ya vio o copió.
- No lo pude probar en este equipo porque no tiene Python instalado.

## 5. ¿Qué es rotar una credencial?
Cambiar la contraseña o el token en el sistema real e invalidar la anterior,
y guardar la nueva en un lugar seguro (variables de entorno, User Secrets
o un gestor de secretos).

## 6. ¿Por qué la rotación es lo que realmente protege?
Porque no puedo garantizar que todas las copias del secreto desaparecieron.
Si la contraseña filtrada ya no sirve, no importa quién la tenga.
Limpiar el historial es **higiene**; rotar la credencial es **seguridad**.

Analogía: si pierdo la llave de mi casa, no basta con quemar la foto de la
llave; tengo que **cambiar la cerradura**.

## 7. Qué haría en el trabajo real (en este orden)
1. Avisar **de inmediato** a mi líder; nunca esconderlo.
2. Que se rote la credencial.
3. Si el equipo lo decide, limpiar el historial con `git filter-repo`.
4. Prevenir: `.gitignore` desde el inicio, User Secrets en local,
   y herramientas como `git-secrets` o GitHub secret scanning.
