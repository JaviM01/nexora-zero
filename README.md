<img src="icono.png" width="96" alt="Nexora Zero logo">

# Nexora Zero

**English** | [Español](#español)

Uninstalls your apps and removes what they leave behind. It shows you everything first, app by app, and keeps a backup for 30 days.

**[Download nexora-zero-setup.exe](https://github.com/JaviM01/nexora-zero/releases/latest/download/nexora-zero-setup.exe)** (1 MB, for 64-bit Windows 10 and 11)

![List of installed apps in Nexora Zero](list-en.png)

- **See what takes up space:** every app with its real size, including games.
- **Remove several at once:** tick them and it goes through them one by one, using each app's own uninstaller.
- **Leftovers, explained:** folders, registry entries, startup items, services and scheduled tasks, sorted by app and labeled as leftover, settings or possibly important.
- **Careful with your things:** anything that may hold your documents, saved games or passwords is left unticked.
- **Undo:** what you remove is moved to a backup for 30 days and goes back to its place with one click. Until then it still takes up space, unless you delete the backup.
- **Unclaimed folders:** lists the ones it couldn't match to any installed app, for you to check. It doesn't delete them.
- **Nothing runs in the background:** close the window and it's gone.
- English and Spanish. Updates itself. Written in Rust, with no browser inside.

![Leftovers of an app, with the important ones unticked](leftovers-en.png)

### Good to know

- What the app's own uninstaller deletes can't be undone from Zero: the backup covers the leftovers that Zero removes.
- If you cancel an uninstaller, press **Skip this one** and none of that app's leftovers are touched.
- No cleaner is right every time. Look at the list before deleting, above all at anything marked as possibly important.
- Microsoft Store apps don't appear in the list yet.
- Windows asks for permission only when something needs administrator rights.

### If Windows shows a warning when installing

You may see "Windows protected your PC", because the app does not have a paid certificate. Click **More info**, then **Run anyway**.

### What data it sends

No telemetry and no account. It only connects to GitHub, once a day at most, to check for a new version. Your list of apps never leaves your PC.

### Credits

How leftovers are matched to an app, and several of the places searched, were learned from [Bulk Crap Uninstaller](https://github.com/Klocman/Bulk-Crap-Uninstaller), Copyright (c) 2017 Marcin Szeniak, Apache License 2.0. The code of Nexora Zero is its own.

---

## Español

Desinstala tus programas y quita también lo que dejan. Te lo enseña todo antes, programa por programa, y guarda una copia durante 30 días.

**[Descargar nexora-zero-setup.exe](https://github.com/JaviM01/nexora-zero/releases/latest/download/nexora-zero-setup.exe)** (1 MB, para Windows 10 y 11 de 64 bits)

![Lista de programas instalados en Nexora Zero](list-es.png)

- **Mira qué ocupa sitio:** cada programa con su tamaño real, también los juegos.
- **Quita varios a la vez:** márcalos y los va quitando uno a uno, con el desinstalador de cada programa.
- **Los restos, explicados:** carpetas, registro, arranque, servicios y tareas programadas, ordenados por programa y marcados como residuales, ajustes o posiblemente importantes.
- **Con cuidado:** lo que pueda llevar documentos, partidas o contraseñas tuyas sale sin marcar.
- **Se puede deshacer:** lo que quitas pasa a una copia de 30 días y vuelve a su sitio con un clic. Hasta entonces sigue ocupando espacio, salvo que borres la copia.
- **Carpetas sin dueño:** enseña las que no ha sabido de qué programa son, para que las mires. No las borra.
- **No deja nada en segundo plano:** al cerrar la ventana, se acaba.
- En español y en inglés. Se actualiza sola. Escrita en Rust, sin navegador dentro.

![Restos de un programa, con lo importante sin marcar](leftovers-es.png)

### Conviene saber

- Lo que borra el desinstalador del propio programa no se puede deshacer desde Zero: la copia es de los restos que quita Zero.
- Si cancelas un desinstalador, pulsa **Saltar este** y no se toca ningún resto de ese programa.
- Ningún limpiador acierta siempre. Mira la lista antes de borrar, sobre todo lo marcado como posiblemente importante.
- Las aplicaciones de Microsoft Store todavía no salen en la lista.
- Windows pide permiso solo cuando algo necesita ser administrador.

### Si Windows muestra un aviso al instalar

Puede salir «Windows protegió su PC», porque la aplicación no tiene un certificado de pago. Pulsa **Más información** y luego **Ejecutar de todas formas**.

### Qué datos envía

Ni telemetría ni cuentas. Solo se conecta a GitHub, como mucho una vez al día, para mirar si hay versión nueva. Tu lista de programas no sale de tu PC.

### Créditos

La forma de saber a quién pertenece un resto y varios de los sitios donde se busca se han aprendido de [Bulk Crap Uninstaller](https://github.com/Klocman/Bulk-Crap-Uninstaller), Copyright (c) 2017 Marcin Szeniak, con licencia Apache 2.0. El código de Nexora Zero es propio.
