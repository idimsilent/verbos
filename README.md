# Verbos irregulares

Web para practicar los verbos irregulares en inglés: tests con tiempo, repaso de fallos, tarjetas, deberes, trofeos y quiz en directo para la clase.

Funciona con **GitHub Pages** (la web) y **Firebase** (cuentas y base de datos), las dos gratis.

## Archivos

- `index.html`: la web entera.
- `firestore.rules`: las reglas de seguridad de la base de datos. No hace falta que estén en GitHub, pero sirven de copia.

## Puesta en marcha

1. **Firebase → Authentication → Método de acceso**: activa *Correo electrónico/contraseña*.
2. **Authentication → Configuración → Dominios autorizados**: añade `idimsilent.github.io`.
3. **Firestore (en Databases & Storage) → pestaña Reglas**: borra lo que haya, pega el contenido de `firestore.rules` y pulsa **Publicar**.
4. **Cuenta del profe**:
   1. Authentication → Usuarios → **Agregar usuario**. Escribe tu correo y una clave.
   2. Copia el **UID** que aparece en la lista.
   3. Firestore → pestaña Datos → **Iniciar colección**. ID de la colección: `admins`.
   4. ID del documento: pega el UID. Añade un campo `name` de tipo *string* con tu nombre. Guarda.
5. **GitHub**: sube `index.html` al repositorio. Después, Settings → Pages → *Deploy from a branch* → rama `main`, carpeta `/ (root)` → Save.
6. Abre la web, entra con tu correo y tu clave de profe, pega los verbos en **Verbos → Pegar una lista de verbos** y crea los grupos en **Grupos**.

## Qué se guarda de cada alumno

Nombre y apellido, correo, grupo y resultados de los tests. Las claves las guarda Firebase cifradas: nadie puede verlas, tampoco el profe. Si un alumno olvida la clave, pulsa *¿Has olvidado tu clave?* y Firebase le manda un enlace a su correo.

## Borrar alumnos

Al eliminar un alumno desde la web se borran su cuenta del grupo y sus resultados. Su acceso con correo sigue existiendo en Authentication → Usuarios; bórralo allí si quieres quitarlo del todo. Si no lo borras, el alumno puede volver a entrar con un código de grupo nuevo.

## Límites del plan gratuito

50.000 lecturas y 20.000 escrituras al día. Una clase normal se queda muy por debajo.
