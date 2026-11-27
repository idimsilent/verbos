# Verbos irregulares

Web para practicar los verbos irregulares en inglés: tests con tiempo, repaso de fallos, tarjetas, deberes, trofeos, avatares con museo de recompensas y quiz en directo para la clase.

Funciona con **GitHub Pages** (la web) y **Firebase** (cuentas y base de datos), las dos gratis.

## Archivos

- `index.html`: la web entera.
- `firestore.rules`: las reglas de seguridad de la base de datos. Se pegan en Firebase; en GitHub solo sirven de copia.
- `correo-clave.html`: el texto del correo de recuperar la clave. Se pega en Firebase; en GitHub solo sirve de copia.

Dirección de la web: https://idimsilent.github.io/verbos/

## Configuración de Firebase

1. **Authentication → Método de acceso**: *Correo electrónico/contraseña* activado.
2. **Authentication → Configuración → Dominios autorizados**: `idimsilent.github.io`.
3. **Firestore → Reglas**: pegar `firestore.rules` y pulsar **Publicar**.
4. **Cuenta de profe**: Authentication → Usuarios → Agregar usuario. Copiar su UID. En Firestore, colección `admins`, documento con ese UID y un campo `name` (texto).
5. **Cuenta máster** (la que da y quita el rol de profe): en ese mismo documento de `admins`, añadir el campo `master` de tipo *boolean* con valor `true`.
6. **Correos**:
   - Configuración del proyecto → General: rellenar *Nombre público* (`Verbos irregulares`) y *Correo electrónico de asistencia*.
   - Authentication → Plantillas: *Idioma de la plantilla* en Español.
   - Restablecimiento de contraseña: remitente `Verbos irregulares`, asunto `Crea tu clave nueva de Verbos irregulares`, mensaje = contenido de `correo-clave.html`.
   - *Personalizar URL de acción*: `https://idimsilent.github.io/verbos/`.

## Qué se guarda de cada alumno

Nombre y apellido, correo, grupo, resultados, trofeos, avatar y recompensas abiertas. Las claves las guarda Firebase cifradas: nadie puede verlas. Cada alumno puede borrar su cuenta y todos sus datos desde *Mi cuenta*.

## Profes

La cuenta máster tiene la pestaña **Profes**: ahí ve a todas las personas con cuenta y puede dar o quitar el rol de profe. Para que un compañero aparezca, tiene que crearse antes una cuenta en la web con cualquier código de grupo.

## Límites del plan gratuito

50.000 lecturas y 20.000 escrituras al día. Una clase normal se queda muy por debajo.
