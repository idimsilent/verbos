# Verbos irregulares

Web para practicar los verbos irregulares en inglés: tests con tiempo, repaso de fallos, tarjetas, deberes, trofeos, avatares con museo de recompensas y quiz en directo para la clase.

Funciona con **GitHub Pages** (la web) y **Firebase** (cuentas y base de datos), las dos gratis.

## Archivos

- `index.html`: la web entera.
- `CNAME`: el dominio propio. No borrarlo.
- `firestore.rules`: las reglas de seguridad de la base de datos. Se pegan en Firebase; en GitHub solo sirven de copia.
- `correo-clave.html`: el texto del correo de recuperar la clave. Se pega en Firebase; en GitHub solo sirve de copia.

Dirección de la web: https://verbosirregulares.dpdns.org/

## Configuración de Firebase

1. **Authentication → Método de acceso**: *Correo electrónico/contraseña* activado.
2. **Authentication → Configuración → Dominios autorizados**: `verbosirregulares.dpdns.org` (y `idimsilent.github.io`).
3. **Firestore → Reglas**: pegar `firestore.rules` y pulsar **Publicar**.
4. **Firestore → Índices → Compuesto → Crear índice** (dos veces):
   - Colección `results`: campo `teacher` *Ascendente* y campo `ts` *Descendente*. Ámbito: *Colección*.
   - Colección `results`: campo `group` *Ascendente* y campo `ts` *Descendente*. Ámbito: *Colección*.
   Tardan unos minutos en estar listos. Si falta alguno, la web lo avisa con un enlace que lo crea.
5. **Cuenta máster** (la que da y quita el rol de profe): documento de `admins` con su UID, campo `name` (texto) y campo `master` (*boolean*, `true`).
6. **Correos**:
   - Configuración del proyecto → General: rellenar *Nombre público* (`Verbos irregulares`) y *Correo electrónico de asistencia*.
   - Authentication → Plantillas: *Idioma de la plantilla* en Español.
   - Restablecimiento de contraseña: remitente `Verbos irregulares`, asunto `Crea tu clave nueva de Verbos irregulares`, mensaje = contenido de `correo-clave.html`.
   - *Personalizar URL de acción*: `https://verbosirregulares.dpdns.org/`.

## Cada profe, lo suyo

- Cada profe tiene sus propios grupos, verbos, deberes, códigos y quizzes. Ningún profe puede ver, cambiar ni borrar lo de otro; lo impiden las reglas de Firestore, no solo la web.
- Un alumno es del profe dueño del código con el que se registró. Ese profe es el único que lo ve.
- En *Global*, el alumno solo ve los resultados de su grupo.
- A un quiz en directo solo pueden entrar alumnos del grupo elegido. Si se elige *Todos los verbos*, solo los alumnos de ese profe.
- La cuenta máster ve a todas las personas en la pestaña **Profes**, con el profe de cada alumno.

## Dar el rol de profe a alguien

1. La persona se crea una cuenta en la web con un código de cualquiera de tus grupos.
2. Con la cuenta máster: pestaña **Profes**, buscarla por nombre o correo y pulsar **Hacer profe**.
3. Al volver a entrar, empieza vacía: el tutorial le obliga a crear su primer grupo, le enseña el código para sus alumnos y le ofrece añadir 50 verbos básicos.

## Tutoriales

- Los alumnos nuevos y los profes nuevos ven un tutorial la primera vez que entran.
- Se puede repetir desde *Mi cuenta → Ver el tutorial otra vez*.

## Qué se guarda de cada alumno

Nombre y apellido, correo, grupo, resultados, trofeos, avatar y recompensas abiertas. Las claves las guarda Firebase cifradas: nadie puede verlas. Cada alumno puede borrar su cuenta y todos sus datos desde *Mi cuenta*.

## Dejar la web limpia (empezar de cero)

Borra alumnos y resultados; conserva profes, grupos y verbos.

1. **Firestore → Datos**. En cada una de estas colecciones, abrir el menú de los tres puntos junto al nombre, elegir eliminar la colección y escribir el nombre para confirmar:
   `accounts`, `results`, `perms`, `rooms`, `roomkeys`, `players`, `answers`.
   Si también quieres borrar los códigos de alta y los deberes: `codes` y `homework`.
   **No borrar** `admins` (son los profes), ni `groups` y `verbs` si quieres conservarlos.
2. **Authentication → Usuarios**. Marcar las casillas de los alumnos y eliminarlos. No marcar a los profes (sus UID son los documentos de `admins`).

## Límites del plan gratuito

50.000 lecturas y 20.000 escrituras al día. Una clase normal se queda muy por debajo.
