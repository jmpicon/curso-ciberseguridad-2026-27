# PPS · UT4 — GUION DE AULA (profesor)
## Taller práctico de Hacking Ético Web: **audito MI propia web** — enumerar, explotar y saber cómo se corrige

> **Curso:** 1CES · **Módulo:** Puesta en Producción Segura (PPS) · **Unidad:** UT4 (y puente a UT5)
> **Fecha:** martes 2026-12-01 · sesión de mañana, con dos descansos
> **RA cubiertos:** RA3 (a, b, c, d) — entrada, inyección, sesión, control de acceso · Puente a RA3 (e, f) en el cierre
> **Evidencias asociadas:** `PPS-E6` (informe vulnerabilidad→causa→contramedida)
> **Nivel del grupo:** desde cero en pentesting web
> **Entorno:** **sin laboratorio compartido.** Cada alumno audita **su propia web**, ya desplegada **en su propio equipo**. Kali/su SO de siempre como atacante y, a la vez, como anfitrión de la víctima.

---

> **Nota mía (leer antes de empezar):** este guion es para seguirlo yo en el proyector. Cada bloque tiene tres carriles:
> **🗣️ lo que digo** (breve) · **⌨️ lo que ejecuto / lo que hacen ellos** (comandos exactos, con el objetivo = SU web) · **🛡️ el giro PPS** (la contramedida: nunca me quedo en el exploit).
> **Cambio clave respecto al guion anterior:** hoy **no monto DVWA en Docker**. El objetivo de cada alumno es **la web que ya tiene en su equipo** (del proyecto transversal o la suya propia). Como los stacks son **heterogéneos** (Flask/Python, PHP, estáticas…), el guion es **agnóstico**: doy el ataque genérico y cada uno lo **traduce a su tecnología** con la **tabla de traducción** (Anexo D). Hoy el alcance es **auditoría web** (no hay reverse shell ni escalada a root: sin víctima controlada, eso no se hace contra la propia máquina).
> La regla del módulo manda: **una vulnerabilidad no está cerrada hasta que hay una prueba que fallaría si alguien la reintroduce.** Hoy **audito y evidencio**; la corrección en el código + la prueba de regresión son la tarea de la próxima sesión (`PPS-E7`).
> **Principio nuevo y potente para este formato:** como cada web es distinta, **la ausencia de una vulnerabilidad, demostrada con evidencia, también es un hallazgo válido de `PPS-E6`.** "Mi web NO es inyectable, y aquí está la prueba y el porqué" vale tanto como un exploit.

---

## Índice de la sesión

| Bloque | Contenido | RA |
|---|---|---|
| 0 | Encuadre, ética (mi propia máquina) y las 5 fases | — |
| 1 | Prepara tu objetivo: arranca TU web y mapea su superficie | — |
| 2 | HTTP de cerca + Burp contra tu web | — |
| — | **DESCANSO** | — |
| 3 | Fases 1-2: Reconocimiento y enumeración local | — |
| 4 | SQLi, XSS, CSRF/sesión y command injection (cada uno en su stack) | RA3 a,b,c,d |
| — | **DESCANSO** | — |
| 5 | Barrido con herramientas + verificación (ZAP/nikto/sqlmap) | RA3 d |
| 6 | Informe `PPS-E6`, contramedidas y cierre | RA3 e,f |

---

# ✅ CHECKLIST PRE-VUELO (lo hago ANTES de que entren)

Ya no monto DVWA. Ahora el pre-vuelo es **asegurarme de que cada alumno puede arrancar su web** y que las herramientas de auditoría están. Dejo un equipo de alumno comprobado.

```bash
# 1) Herramientas de auditoría que voy a usar (deben existir en Kali)
which nmap whatweb gobuster sqlmap curl burpsuite firefox
which nikto zaproxy 2>/dev/null        # barrido del Bloque 5 (al menos uno)
ls /usr/share/wordlists/dirb/common.txt
ls /usr/share/payloadsallthethings 2>/dev/null | head   # el repo que enseñó el compañero

# 2) Descargo y despliego MI web espejo = miweb (reservas, con DB y registros),
#    siguiendo la sección «🚀 PASO 0 — DESCARGAR Y DESPLEGAR» (justo debajo del pre-vuelo).
#    Resumen: git clone del repo, cd a PPS/practicas/PPS-2026-11-17-miweb-LAB, venv+pip,
#    2 variables de entorno, flask --app wsgi run → :5000

# 3) Tengo a mano la TABLA DE TRADUCCIÓN por stack (Anexo D) proyectable.
```

### 🎬 Web de demostración del proyector — `miweb` (payloads verificados)

> Es mi web transversal de reservas, con **DB real y registros sembrados**: `admin` (clave de mi `.env`), `lucia/Lucia.2026`, `marcos/Marcos.2026`. Proyecto los ataques aquí; luego cada alumno los replica en SU web. **Tres familias vivas + el contraste del login.**

| Familia | Lo que hago en el proyector | Qué sale |
|---|---|---|
| **SQLi** (`/buscar`) | logueado como `lucia`, en Buscar meto `%' OR 1=1 -- ` | aparecen **todas** las reservas, incluida la de `marcos` con la contraseña wifi del aula |
| **XSS almacenado** (`/reservas/nueva`) | creo una reserva con motivo `<script>alert('XSS')</script>` y la abro | salta el `alert` (plantilla con `\|safe`) |
| **IDOR** (`/reservas/<id>`) | como `lucia` abro `/reservas/2` (de `marcos`) | me sirve su reserva + la wifi, sin ser mía (solo la registra, no la bloquea) |
| **Login** (`/login`) | pruebo SQLi en el login | **aguanta** → *"misma app: el login sí separa el dato del código; la búsqueda no"* |

> **Command injection** y **sesión/CSRF**: esta web no las expone de forma limpia → las nombro como "no aplican aquí" (en el guion, command injection es "solo si tu web ejecuta algo del sistema"). El `|safe` del motivo es el agujero XSS; parametrizar `/buscar` y quitar el `|safe` es la corrección que harán en `PPS-E7`.

**Lo que pido por el grupo de clase la víspera (mensaje enviado):**
1. "Traed vuestra web **ya desplegada y arrancable en vuestro equipo**. Comprobad hoy que arranca y **apuntad su URL local** (`http://127.0.0.1:PUERTO`)."
2. "Saber **qué la mueve**: ¿Flask/Python? ¿PHP? ¿solo HTML/JS? ¿tiene formularios, login, base de datos?"
3. "Si no tenéis web propia lista, traed la del **proyecto transversal**; y si tampoco, os asigno una pareja para auditar la suya **con su permiso**."

> **🔴 Plan B si un alumno no tiene web arrancable:** que se **empareje** (audita la del compañero, en el equipo del compañero, con permiso) o que trabaje sobre la **web de demostración del proyector** copiando el procedimiento. Nadie se queda sin objeto que auditar. Ver Anexo B.

---

# 🚀 PASO 0 — DESCARGAR Y DESPLEGAR LA WEB DE DEMOSTRACIÓN (miweb)

> Esto lo hago YO en el proyector, **una sola vez, antes de empezar los bloques, en el PC del aula**. Es la web espejo (reservas, con DB y registros reales). De paso ven **cómo se descarga y se levanta una web Flask de verdad**. Después, todo lo demás (Bloques 0 a 6) es atacar ESTA web y que ellos repliquen en la suya.

> **🖥️ Entorno del aula (Ubuntu anfitrión + Kali en VirtualBox):** hago **TODO dentro de la VM de Kali** —clonar, arrancar miweb, navegador, Burp, nmap—. Así todo es `127.0.0.1` en una sola máquina y me ahorro la red anfitrión↔VM.
> 🔴 **No** arranco miweb en el Ubuntu y ataco desde Kali: ahí `127.0.0.1:5000` en Kali **no** es el host (necesitaría IP del host, `--host 0.0.0.0` y tocar VirtualBox). Todo en Kali.
> ⏱️ **Clono e instalo ANTES de clase** (los pasos 1-2 necesitan Internet una vez); en clase ya arranca offline. Si `venv` falla en una Kali mínima: `sudo apt install -y python3-venv`.

### 1) Descargo la web desde GitHub (repo del curso)
```bash
git clone https://github.com/jmpicon/curso-ciberseguridad-2026-27.git
cd curso-ciberseguridad-2026-27/PPS/practicas/PPS-2026-11-17-miweb-LAB
```
> Sin git: en GitHub, botón verde **Code → Download ZIP**, lo descomprimo y entro a `PPS/practicas/PPS-2026-11-17-miweb-LAB`. (Esta es la miweb de partida, con las vulnerabilidades web **vivas a propósito** para hoy.)

### 2) Preparo el entorno e instalo dependencias
```bash
python3 -m venv .venv && . .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt                        # instala Flask y demás
```

### 3) Defino los secretos por variable de entorno (sin esto NO arranca)
```bash
export MIWEB_SECRET_KEY="$(python3 -c 'import secrets;print(secrets.token_hex(32))')"
export MIWEB_ADMIN_CLAVE="Admin2026Demo"
# Windows (cmd):  set MIWEB_SECRET_KEY=unacadenalarga    y    set MIWEB_ADMIN_CLAVE=Admin2026Demo
```
> La web lee estos valores de `os.environ`; **no hay secretos en el código**. Si falta uno, lanza `RuntimeError` y no arranca: es intencionado (justo lo que enseñamos en PPS).

### 4) (Opcional) Siembro la base de datos en limpio
```bash
rm -f datos/miweb.db        # borra la DB para re-sembrar usuarios y reservas de ejemplo
```

### 5) Arranco la web
```bash
flask --app wsgi run        # queda escuchando en http://127.0.0.1:5000
# Si el puerto 5000 está ocupado:  flask --app wsgi run --port 5001
```
> La primera vez crea `datos/miweb.db` y la **siembra** con: `admin` (clave la de mi `.env`), `lucia/Lucia.2026`, `marcos/Marcos.2026` y sus reservas.

### 6) Compruebo que está viva
```bash
curl -s -o /dev/null -w "miweb: %{http_code}\n" http://127.0.0.1:5000    # espero 200
```
Abro `http://127.0.0.1:5000` en el navegador, entro como **`lucia` / `Lucia.2026`** y veo sus reservas. **Ya tengo DB y registros reales que atacar en el proyector.**

### 7) Apagar / reiniciar entre demos
```bash
# Ctrl+C en la terminal de flask para pararla.
rm -f datos/miweb.db        # y repito el paso 5 si quiero la DB limpia de nuevo.
```

### ❓ ¿Necesito Kali Linux para esto?
| Tarea | ¿Kali? |
|---|---|
| **Levantar miweb** | **No** — solo Python 3 + Flask (Mac, Windows, Linux o Kali). |
| **Demo SQLi / XSS / IDOR a mano** (el núcleo) | **No** — basta el **navegador**. |
| **Burp Suite** (interceptar / Repeater) | Opcional; **Burp Community** es gratis en cualquier SO. |
| **nmap / whatweb / gobuster / sqlmap** (recon y automatización) | Aquí ayuda Kali; en un PC normal se instalan sueltas o se omite esa parte. |

> **En claro:** para proyectar la demo me basta **Python + navegador**. Kali es cómodo para las herramientas (Burp, nmap, sqlmap), no imprescindible para lo esencial. El curso asume Kali en los equipos de alumno; si el PC del proyector no lo es, hago la parte troncal igual.

> ✅ **Con la web descargada, desplegada y comprobada, paso a BLOQUE 0 y todo lo demás.** Este mismo PASO 0, hecho **antes de clase** en la VM, es mi **smoke test**: si la web levanta y entro como `lucia`, y de paso `which nmap whatweb gobuster sqlmap burpsuite` responde, voy sobrado.

---

# BLOQUE 0 — Encuadre, ética (mi propia máquina) y las 5 fases

### 🗣️ Lo que digo
- "Hoy hacéis lo mismo que un atacante real contra una web, pero con un objetivo distinto: **entender el fallo para cerrarlo**. Somos el equipo que audita y arregla, no el que rompe y huye."
- "Y hoy hay un matiz importante: **cada uno ataca SU propia web, en SU propio equipo.** Eso es lo más limpio que existe en ética ofensiva: **el objetivo es tuyo y tienes permiso total sobre él.**"

### El marco legal (lo digo claro)
- **Art. 197 bis / 197 ter CP** — acceso no autorizado a sistemas de información: es delito aunque no "robes" nada.
- **Art. 264 CP** — daños informáticos.
- La única diferencia entre un pentester y un delincuente es **la autorización y el alcance**. Hoy esa autorización es trivial: **es tu máquina y tu web.**
- Regla de oro del aula, reforzada por el formato de hoy: **solo `127.0.0.1` / `localhost` de TU equipo, y solo TU web** (o la del compañero que te da permiso, en su equipo). Nada de escanear la red del centro, el equipo de al lado sin permiso, ni webs de internet. **La web de un compañero sin su permiso explícito es exactamente lo que no vamos a hacer.**

### Las 5 fases de una auditoría ofensiva (pizarra)
Dibujo esto en la pizarra y lo dejo toda la sesión:

```
   1. RECONOCIMIENTO  →  2. ENUMERACIÓN  →  3. EXPLOTACIÓN  →  4. INFORME  →  5. CONTRAMEDIDA
      (qué hay ahí:        (qué versiones,      (entro por el        (lo documento      (cómo se cierra;
       TU web, su URL,      rutas, parámetros,   agujero, o           con evidencia)      la próxima sesión
       sus formularios)     formularios, cookie) demuestro que NO)                        lo llevamos al código)
```

- "Fijaos que la fase 4 **no es opcional**. Un pentest sin informe no vale nada. Y en nuestro módulo, el informe incluye **la contramedida**."
- **Matiz del formato de hoy:** "Como cada web es distinta, la fase 3 tiene dos resultados válidos: **la exploto** (y lo evidencio) o **demuestro con pruebas que no es explotable** (y explico por qué). Las dos cosas son `PPS-E6`."
- Menciono las dos fuentes de payloads de las jornadas: **PayloadsAllTheThings** (`/usr/share/payloadsallthethings`) y **OWASP Cheat Sheets**. "Son la chuleta; hoy aprendéis a usarla con criterio sobre vuestro propio código, no a copiar a ciegas."

---

# BLOQUE 1 — Prepara tu objetivo: arranca TU web y mapea su superficie

> Todos conmigo. Yo ya tengo **miweb** arrancada en el proyector (`http://127.0.0.1:5000`, ver pre-vuelo) y la uso como espejo; voy esperando a que cada uno tenga **la suya** arrancada y con la **URL anotada**.

### ⌨️ Paso 1 — Arranca tu web y anota su URL local
Cada alumno, según su stack (lo proyecto con la tabla del Anexo D a la vista):
```bash
# Flask / Python:           flask run         → normalmente http://127.0.0.1:5000
# Django:                   python manage.py runserver   → http://127.0.0.1:8000
# PHP (servidor embebido):  php -S 127.0.0.1:8000        → http://127.0.0.1:8000
# PHP con Apache/XAMPP:      → http://localhost/mi-web
# Node/Express:             npm start         → el puerto que diga la consola
# Estática (HTML/JS):       python3 -m http.server 8000  → http://127.0.0.1:8000
```
> **🗣️ Explico:** "Anotad la **URL exacta y el puerto**. Es vuestra dirección del objetivo durante toda la sesión. Si no sabéis el puerto, lo dice la consola al arrancar."

### ⌨️ Paso 2 — Comprueba que responde (desde otra terminal)
```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:PUERTO   # espero 200 (o 302 si redirige a login)
```

### ✍️ Paso 3 — Dibuja la "superficie de ataque" de TU web (ficha en papel/editor)
No se puede atacar lo que no se ha mapeado. Cada uno rellena, de SU web:

| Pregunta | Mi web |
|---|---|
| ¿Qué **URLs/rutas** tiene? (páginas, endpoints) | … |
| ¿Qué **formularios** y **campos** hay? (login, búsqueda, comentarios, contacto…) | … |
| ¿Qué **parámetros** viajan en la URL? (`?id=…`, `?q=…`) | … |
| ¿Tiene **login / sesión**? ¿Usa **cookies**? | … |
| ¿Tiene **base de datos**? ¿Qué motor? (SQLite, MySQL/MariaDB, Postgres, ninguno) | … |
| ¿Algún campo acaba en una **operación del sistema**? (ejecutar algo, generar un fichero, un PDF, llamar a otro comando) | … |

> **🛡️ Giro PPS (lo siembro ya):** "Cada **entrada** de esa tabla (cada campo, cada parámetro, cada cabecera) es un **punto por donde el dato del usuario entra en vuestro servidor**. La seguridad web consiste en **qué hacéis con ese dato**. Si lo metéis tal cual en una consulta, en el HTML o en una orden del sistema, tenéis un agujero. Hoy lo vamos a comprobar, campo a campo."

### ✅ Comprobación de todos
- "Levantad la mano cuando tengáis (1) vuestra web respondiendo y (2) la tabla de superficie rellena." No sigo hasta que la mayoría esté. Al que no tenga web arrancable → plan B (emparejar o seguir la demo del proyector).

---

# BLOQUE 2 — HTTP de cerca + Burp Suite contra tu web

### 🗣️ Lo que digo
- "Una web es una conversación: el navegador **pide** (request) y el servidor **responde** (response). Todo ataque web consiste en **manipular lo que pedimos**. Para manipularlo, primero hay que verlo. Para verlo, usamos Burp."

### Anatomía de una petición HTTP (pizarra rápida)
```
GET /buscar?q=hola HTTP/1.1               ← método + ruta + PARÁMETROS (esto cambia por web)
Host: 127.0.0.1:PUERTO
Cookie: session=...                        ← aquí viaja la sesión, si la hay
User-Agent: ...

(cuerpo, en los POST: usuario=..., mensaje=...)
```
- Señalo: **método**, **ruta**, **parámetros**, **cabeceras**, y la **cookie** de sesión. "Todo esto es texto y todo es manipulable. En vuestra web los nombres serán otros: usad los que anotasteis en la tabla de superficie."

### ⌨️ Arrancar Burp y su navegador (la vía fácil, sin configurar nada)
```bash
burpsuite &
```
1. "Temporary project" → Next → "Use Burp defaults" → **Start Burp**.
2. Pestaña **Proxy** → **Intercept** → botón **"Open Browser"** (navegador que trae Burp, ya configurado con el proxy; **no hay que tocar certificados ni FoxyProxy**).
3. En ese navegador de Burp: abro **mi propia web**, `http://127.0.0.1:PUERTO`.

> **🗣️ Por qué el navegador de Burp:** "Desde cero, nos ahorramos configurar proxy y certificados. Burp ya se mete en medio de la conversación." (Si alguien quiere su Firefox: FoxyProxy → `127.0.0.1:8080`. Lo dejo para quien vaya sobrado.)

### 🎬 Primero lo hago YO en el proyector (miweb)
Abro miweb (`http://127.0.0.1:5000`), entro como `lucia`, y con **Intercept on** envío una **Búsqueda**. Leo en voz alta la petición congelada: método, ruta `/buscar`, parámetro `q`, cookie de sesión. La mando a **Repeater** y cambio `q` → "pedir cosas distintas y leer la respuesta".

### ⌨️ Interceptar una petición de TU web (lo hacemos juntos)
1. En Burp, **Proxy → Intercept → "Intercept is on"**.
2. En **tu** web, usa **un formulario o enlace cualquiera** (login, búsqueda, enviar comentario…) y envíalo.
3. La petición se **congela** en Burp. La leemos entera: método, ruta, **tus** parámetros, cookie (si la hay).
4. **Botón derecho → "Send to Repeater"**. Voy a **Repeater**.
5. En Repeater **cambio el valor de un parámetro** (p. ej. el `id`, el `q`, el `usuario`), **Send**, y veo cómo cambia la respuesta. "Esto es un pentester: pedir cosas distintas y leer la respuesta. **Repeater es donde vais a vivir el resto del día.**"
6. Vuelvo a Proxy y pongo **"Intercept is off"** (para que el navegador no se quede colgado).

> **🛡️ Giro PPS (lo siembro ya):** "Si el servidor se fía de un parámetro sin validarlo ni tratarlo, estamos muertos. La defensa no es 'confiar menos'; es **estructural**: separar el dato del código, codificar la salida, comprobar permisos. Lo veréis bloque a bloque, **en vuestro propio código**."

---

# ☕ DESCANSO

---

# BLOQUE 3 — Fases 1-2: Reconocimiento y enumeración local

> **🗣️ Contexto:** "En un pentest real, antes de atacar NO sabes qué hay: lo descubres. Vuestra web la conocéis, pero vamos a mirarla **con ojos de atacante**, que ve cosas que vosotros, como autores, dais por hechas."

> **🎬 En el proyector (miweb):** lanzo todo contra `127.0.0.1:5000`. `whatweb` me delata **Werkzeug/Flask** (el servidor de desarrollo) → "eso no debería verse en producción". Ellos repiten contra su PUERTO.

### ⌨️ Reconocimiento con nmap (¿qué puerto/servicio expone tu web?)
```bash
# Yo (proyector): nmap -sT -sV -p 5000 127.0.0.1   ·   Ellos: cambia 5000 por el PUERTO de SU web
nmap -sT -sV -p PUERTO 127.0.0.1 | tee recon-nmap.txt
```
> **🗣️ Explico:** `-sV` = versión del servicio. "Os dice qué servidor web corre detrás (Werkzeug/Flask, Apache, PHP dev server, nginx…) y a veces la versión. **El puerto abierto es la puerta; la versión es saber de qué marca es la cerradura.**"
> **⚠️ Ética:** "`nmap` **solo** contra `127.0.0.1` de vuestro equipo. Escanear otra cosa en la red del centro es exactamente lo que no vamos a hacer."

### ⌨️ Fingerprinting web con whatweb
```bash
whatweb http://127.0.0.1:PUERTO
```
> Identifica servidor, lenguaje y a veces framework/versión. "Con esto ya sé contra qué me enfrento — y vosotros veis **qué está regalando vuestra web sin querer**."

### ⌨️ Enumeración de rutas con gobuster (contenido no enlazado)
```bash
gobuster dir -u http://127.0.0.1:PUERTO \
  -w /usr/share/wordlists/dirb/common.txt \
  -x php,txt,html -t 10 | tee recon-gobuster.txt
```
> **🗣️ Explico:** "Prueba miles de rutas típicas (`/admin`, `/config`, `/login`, `/backup`, `/.git`…) y me dice cuáles existen en **vuestra** web. Así se encuentra lo que no está enlazado." Señalo hallazgos peligrosos típicos en webs de clase: **`/.git` expuesto, `/config`, ficheros `.bak`, paneles `/admin` sin auth, un `debug=True` de Flask**.

### 🛡️ Giro PPS (enumeración → bastionado, puente a UT5)
- "Fijaos en todo lo que **se filtra sin querer**: versión del servidor, lenguaje, rutas internas, el modo debug. En producción, eso se **oculta y se apaga**:"
```
# Servidor: no revelar versión (ejemplos)
# Apache:  ServerTokens Prod   /   ServerSignature Off
# Flask:   app.run(debug=False)  ← el debugger de Werkzeug en producción es ejecución de código
# .git, .bak, .env NUNCA accesibles por web
```
- "La primera defensa es **no regalar información** y **no dejar puertas de desarrollo abiertas**. Lo que el atacante no sabe, le cuesta más."

---

# BLOQUE 4 — Fase 3: Explotación OWASP sobre TU web

> **El bloque central.** Por cada familia hago SIEMPRE el mismo ciclo, que es el método del módulo:
> **(1) Proyecto el ataque genérico en mi web de demo** → **(2) cada alumno lo prueba en SU web** → **(3) relacionamos el resultado con el código y la contramedida (Anexo D).**
> **Dos resultados válidos por familia:** o la web **es vulnerable** (guardo petición + respuesta + efecto) o **no lo es** (guardo la prueba de que lo intenté y el porqué). **Las dos cosas son `PPS-E6`.**
> **Agnóstico:** doy la carga de prueba; cada uno la mete **en el campo/parámetro de SU web** que corresponda (los de su tabla de superficie). La **contramedida se nombra por stack** en el Anexo D.

---

## 4.1 — Inyección SQL (SQLi) · RA3.b

> Aplica si tu web **tiene base de datos** y algún campo/param llega a una consulta. Si tu web no tiene BD (estática), **se documenta "no aplica, sin base de datos"** y pasas a XSS.

### 🎬 Primero lo hago YO en el proyector (miweb)
1. Entro como `lucia` / `Lucia.2026`.
2. Pruebo la inyección **en el login** (`' OR 1=1 -- `) → **falla**: el login está parametrizado. *"Ojo: no todo es inyectable; eso es buena señal."*
3. Voy a **Buscar** y meto: `%' OR 1=1 -- ` → salen **todas** las reservas, incluida la de `marcos` con la **contraseña wifi del aula**. *"El login separa el dato del código; la búsqueda, no — ahí está el agujero."*
> **Ahora ELLOS**, en el campo que va a BD de SU web, con los pasos de abajo.

### ⌨️ Detección manual (en el navegador o en Burp Repeater, sobre TU campo)
Elige un campo que vaya a la BD (login, búsqueda, `?id=`, filtro…) y prueba, en orden:
```
# 1) ¿Rompe la consulta? (una comilla sola):
'
# 2) ¿Cambia el comportamiento con lógica siempre-verdadera?
'  OR  '1'='1
# 3) ¿La web tira un error de SQL, se "cae", o te devuelve de más?  → señal de inyección.
```
> **🗣️ Narro:** "Si al meter una comilla vuestra web suelta un error de base de datos, o con `OR '1'='1` os devuelve lo que no debería, **el dato que escribo se está ejecutando como código SQL.** Eso es SQLi."
> **🗣️ Si NO pasa nada:** "Perfecto: probad 2-3 variantes y, si aguanta, **documentáis que no es inyectable y por qué** (seguramente ya usáis consultas parametrizadas). Eso es un hallazgo tan válido como el exploit."

### ⌨️ Confirmación con sqlmap (automatiza lo anterior sobre TU URL)
```bash
# GET con parámetro:
sqlmap -u "http://127.0.0.1:PUERTO/ruta?id=1" --batch --level=2

# Formulario POST (captura la request en Burp → botón derecho → "Copy to file" → req.txt):
sqlmap -r req.txt --batch --level=2
# Si confirma inyección y quieres evidencia del impacto (solo en TU web):
sqlmap -r req.txt --batch --dbs          # lista las bases de datos accesibles
```
> "Una herramienta hace en segundos lo que hicimos a mano. Pero **si no entendéis lo de antes, sqlmap es magia que no sabéis defender.** Y ojo: la salida de sqlmap es **evidencia** para el informe."

### 🛡️ Contramedida PPS (según TU stack — Anexo D)
- **La causa siempre es la misma:** el dato del usuario se **concatena** dentro de la consulta → dato y código mezclados.
- **La solución siempre es la misma idea, distinta sintaxis:** **consulta parametrizada** (el dato viaja por un hueco `?`/`:param`, **nunca** pegado al SQL):
  - **Python/SQLite:** `cur.execute("SELECT ... WHERE id = ?", (id,))`
  - **Python/SQLAlchemy:** usar parámetros vinculados / el ORM, nunca `f"...{id}..."`.
  - **PHP/PDO:** `$stmt = $pdo->prepare("SELECT ... WHERE id = :id"); $stmt->execute([':id'=>$id]);`
  - **Node:** consultas parametrizadas del driver (`?` / `$1`), nunca template strings.
- **La frase que quiero que se lleven:** *"La solución no es limpiar el dato; es **separar el dato del código**. Parametrizar."*

---

## 4.2 — Cross-Site Scripting (XSS) · RA3.b

> Aplica a **casi todas** las webs, incluidas las estáticas con JS. Si tu web **refleja o guarda** algo que escribe el usuario (búsqueda que repite el término, comentarios, perfil, nombre…), es candidata.

### 🎬 Primero lo hago YO en el proyector (miweb)
1. Como `lucia`, voy a **Reservas → Nueva** y en **Motivo** escribo: `<script>alert('XSS')</script>`.
2. Abro la reserva recién creada (`/reservas/<id>`) → **salta el `alert`**: el motivo se vuelca con `|safe`, sin codificar. *"Esto queda guardado; se ejecuta en todo el que abra la reserva."*
> **Ahora ELLOS**, en un campo de SU web que se refleje o se guarde (búsqueda, comentario, perfil…).

### ⌨️ XSS Reflejado (un valor que la web te devuelve en la página)
En un campo/parámetro cuyo valor **aparezca luego en la página** (búsqueda, mensaje de error, "no se encontró …"):
```
<script>alert('XSS')</script>
```
> Si salta el `alert`, "he conseguido que **tu** web ejecute **mi** JavaScript en el navegador de quien abra esto. Con esto se roban cookies de sesión, se hace keylogging, se redirige…"

### ⌨️ XSS Almacenado (el peligroso — si tu web guarda y vuelve a mostrar)
En comentarios, perfil, cualquier cosa que quede guardada y se muestre después:
```
<script>alert(document.cookie)</script>
```
> "Esto queda **guardado** y se ejecuta en **todo el que visite la página**. Robo de sesión servido." Si aparece la cookie, hay XSS almacenado.
> **🗣️ Si tu web escapa la salida:** verás el `<script>` **impreso como texto**, no ejecutado. "Eso es la contramedida funcionando. **Documéntalo:** 'intenté XSS, la salida sale escapada, no ejecuta' — hallazgo válido."

### 🛡️ Contramedida PPS (Anexo D)
- "El fallo no es dejar escribir `<script>`; es **devolverlo sin codificar**."
- **Codificación de salida según contexto** (HTML entities): `<` → `&lt;`.
  - **PHP:** `htmlspecialchars($dato, ENT_QUOTES, 'UTF-8')`.
  - **Flask/Jinja2:** el autoescape está **por defecto**; el agujero típico es usar `| safe` o `render_template_string` con datos del usuario. **Quitar el `| safe`.**
  - **JS de cliente:** usar `textContent`, **nunca** `innerHTML` con datos del usuario.
- **Defensa en profundidad:** cabecera **Content-Security-Policy** que prohíbe scripts inline: `Content-Security-Policy: default-src 'self'; script-src 'self'`.
- Matiz (va al examen): *"Validar la entrada NO sustituye a codificar la salida. Son dos cosas distintas."*

---

## 4.3 — CSRF y sesión · RA3.c

> Aplica si tu web **tiene login/sesión** y acciones que cambian estado (cambiar datos, borrar, cambiar contraseña). Si no hay sesión, se documenta "no aplica".

### 🎬 Primero lo hago YO en el proyector (miweb)
1. Logueado, abro **DevTools → Application → Cookies** (o la respuesta en Burp) y miro la cookie de sesión de miweb.
2. Explico con honestidad: *"En miweb la sesión es una cookie **firmada de Flask** y con `HttpOnly` → aquí os enseño a inspeccionarla, pero esta no es la parte floja."* Les enseño **qué mirar** (`HttpOnly`, `Secure`, `SameSite`).
> **Ahora ELLOS**: este es el fallo que tienen que **buscar en SU web** (cookie sin flags, acción sensible por GET sin token). Muchas de sus webs sí lo tendrán.

### ⌨️ Dos comprobaciones concretas sobre TU web
1. **¿Acción sensible por GET y sin token?** Mira si una acción que cambia algo se puede disparar con una simple URL:
   ```
   http://127.0.0.1:PUERTO/cambiar?clave=hackeada   (ejemplo: adáptalo a TU endpoint)
   ```
   "Si estando logueado esa URL hace el cambio, cualquier enlace malicioso logra que **la víctima lo dispare con su propia sesión**. Eso es CSRF."
2. **Inspecciona la cookie de sesión** (Burp → pestaña de la respuesta, cabecera `Set-Cookie`, o DevTools → Application → Cookies). Comprueba si tiene **`HttpOnly`**, **`Secure`**, **`SameSite`**.

### 🛡️ Contramedida PPS (Anexo D)
- **Token CSRF sincronizador**: un valor aleatorio por formulario que el atacante no puede adivinar.
  - **Flask:** `Flask-WTF` / `CSRFProtect`.
  - **PHP:** token en sesión + campo oculto que se compara en el POST.
  - **Acciones que cambian estado → siempre `POST`, nunca `GET`.**
- **Cookies de sesión bien puestas:** `HttpOnly` (JS no la lee → corta el robo por XSS), `Secure` (solo HTTPS), `SameSite=Strict/Lax` (corta el CSRF entre sitios).
- **Rotar el ID de sesión al autenticarse** (contra fijación de sesión).

---

## 4.4 — Inyección de comandos y control de acceso · RA3.b / RA3.d

> **Command injection** solo aplica si algún campo acaba en **una orden del sistema** (generar un PDF, hacer `ping`, convertir una imagen, llamar a otro programa). Muchas webs de clase **no** tienen esto → se documenta "no aplica". **El control de acceso (IDOR), en cambio, aplica a casi todas.**

### 🎬 Primero lo hago YO en el proyector (miweb)
- **IDOR:** como `lucia` (que solo tiene sus reservas), abro directamente `/reservas/2` → **me sirve la reserva de `marcos`** (con su contraseña wifi), sin ser mía. *"No he roto nada: he pedido un objeto ajeno y el servidor me lo ha dado. miweb solo lo registra en el log, pero no lo bloquea."*
- **Command injection:** en miweb **no aplica** (ningún campo ejecuta órdenes del sistema) → lo digo y explico en qué webs sí saldría (un campo que hace `ping`, genera un PDF, etc.).
> **Ahora ELLOS**: IDOR cambiando el `?id=`/`/<id>` en SU web; command injection solo si su web ejecuta algo del sistema.

### ⌨️ A) Command injection (si tu web ejecuta algo del sistema con datos del usuario)
En ese campo, encadena un comando:
```
; id
| whoami
$(id)
```
> "Si ves la salida de `id`/`whoami`, **tu web está ejecutando órdenes del sistema con lo que escribe el usuario.** Es de lo más grave que hay." (En este formato **no** pasamos de aquí a reverse shell: el objetivo es tu propia máquina. Lo **documentamos** y se corrige.)

### ⌨️ B) Control de acceso roto / IDOR (aplica a casi todas las webs con `?id=`)
```
# Si ves tu recurso en:   /perfil?id=12   o   /pedido/12
# cambia el número:        /perfil?id=13   /pedido/13
```
> **🗣️ Narro:** "Si cambiando el `id` ves **datos de otro usuario** sin ser el dueño ni admin, eso es **IDOR / Broken Access Control**. No he roto nada: **he pedido un objeto que no es mío y el servidor me lo ha dado.**"

### 🛡️ Contramedida PPS (Anexo D)
- **Command injection:** *"Si puedes, **no llames a la shell**. Y si llamas, pasa los argumentos **separados** (p. ej. `subprocess.run([...], shell=False)`), nunca una cadena montada con la entrada del usuario. Valida con **allowlist**."*
- **IDOR:** *"El servidor debe **comprobar en cada acceso que el objeto pertenece al usuario** (o que tiene permiso). Nunca fiarse de que el `id` venga en la URL."*

---

# ☕ DESCANSO

---

# BLOQUE 5 — Barrido con herramientas + verificación

> **🗣️ Objetivo:** "Ya habéis auditado a mano, que es lo que enseña. Ahora pasamos un **escáner automático** por vuestra web para (1) cazar lo que se nos haya escapado y (2) aprender a **leer un informe de escáner con criterio**."

### ⌨️ Opción A — nikto (rápido, ligero)
```bash
nikto -h http://127.0.0.1:PUERTO | tee scan-nikto.txt
```

### ⌨️ Opción B — OWASP ZAP (más completo, con interfaz)
```bash
zaproxy &
# Quick Start → Automated Scan → URL = http://127.0.0.1:PUERTO → Attack
```

### 🛡️ El giro PPS más importante del bloque (va al examen)
- "Un escáner da **falsos positivos** y **falsos negativos**. Que ZAP marque algo **no** prueba que exista; que **no** lo marque **no** prueba que estéis seguros."
- **Regla del módulo (literal de la guía):** *"Que desaparezca una alerta del escáner no prueba que la vulnerabilidad esté corregida."*
- Por eso **cada hallazgo del escáner hay que verificarlo a mano** (reproducirlo en Burp). El escáner **orienta**; la **evidencia** la ponéis vosotros.

---

# BLOQUE 6 — Fase 4-5: Informe `PPS-E6`, contramedidas y cierre

### 🗣️ Lo que digo
- "Todo lo que hemos hecho hoy vale **cero** si no lo convertimos en un informe que permita **arreglarlo**. Eso es lo que nos diferencia de un atacante."

### Estructura del informe `PPS-E6` (pizarra)
```
1. Alcance y permiso     (MI web, en MI equipo, http://127.0.0.1:PUERTO, stack X)
2. Metodología           (recon → enumeración → pruebas por familia → barrido)
3. Hallazgos             (por cada familia: VULNERABLE o NO, con EVIDENCIA)
                          · petición/carga usada + captura + efecto observado
                          · si NO aplica o NO es vulnerable: por qué, con prueba
4. Contramedida          (cómo se corrige CADA hallazgo, en TU stack)   ← obligatorio en PPS
5. Anexos                (comandos, salidas de sqlmap/nikto/ZAP, capturas)
```

### 📌 ENCARGO para el alumnado (alinea con `PPS-E6`)
> "Cada uno entrega el informe de **su** web cubriendo **las cuatro familias** —inyección (SQLi/comandos), XSS, sesión/CSRF y control de acceso/IDOR—, y por cada una:
> **(1)** qué probé (petición/carga + captura), **(2)** el resultado (**vulnerable** con su efecto, o **no vulnerable/no aplica** con la prueba y el porqué), **(3)** la contramedida concreta **en mi stack**. Lo traéis la próxima sesión; es la base de `PPS-E6` y el punto de partida de `PPS-E7` (corregir en el código + prueba de regresión)."

### El puente a la próxima sesión (y a UT5)
- "Hoy hemos **auditado**. La próxima: **corregir en el código** y **escribir la prueba de regresión** que falle si alguien reintroduce el fallo. Recordad el criterio del módulo: *no está cerrado hasta que hay una prueba que lo demuestra.*"
- Hardening nombrado y que retomaremos (UT5): consultas parametrizadas · codificación de salida + CSP · tokens CSRF + cookies `HttpOnly/Secure/SameSite` · **Argon2id** para contraseñas · ocultar versiones · apagar modo debug · comprobación de propiedad del objeto (IDOR).

### 🧹 Cierre (todos, antes de irse)
```bash
# Parad vuestra web si ya no la vais a tocar (Ctrl+C en la terminal donde la arrancasteis).
# Guardad la carpeta de evidencias (recon-*.txt, scan-*.txt, req.txt, capturas) — es vuestro PPS-E6.
```
- "Higiene: lo que arrancasteis, lo apagáis. Y las **evidencias** no se pierden: son la entrega."

---
---

# ANEXO A — Cheatsheet de comandos (para mí, de un vistazo)

```bash
### OBJETIVO = TU WEB. Sustituye PUERTO por el real; usa 127.0.0.1.
### ARRANCAR TU WEB (según stack)
flask run                      # Flask     → :5000
python manage.py runserver     # Django    → :8000
php -S 127.0.0.1:8000          # PHP        → :8000
python3 -m http.server 8000    # estática   → :8000
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:PUERTO

### RECON / ENUM
nmap -sT -sV -p PUERTO 127.0.0.1
whatweb http://127.0.0.1:PUERTO
gobuster dir -u http://127.0.0.1:PUERTO -w /usr/share/wordlists/dirb/common.txt -x php,txt,html -t 10

### SQLi (manual, en el campo que va a BD)
'            /    ' OR '1'='1
### SQLi (sqlmap)
sqlmap -u "http://127.0.0.1:PUERTO/ruta?id=1" --batch --level=2
sqlmap -r req.txt --batch --level=2 --dbs    # req.txt = request copiada de Burp

### XSS
<script>alert('XSS')</script>
<script>alert(document.cookie)</script>

### CSRF / sesión
# acción sensible por GET sin token → vulnerable
# revisar Set-Cookie: HttpOnly / Secure / SameSite

### COMMAND INJECTION (solo si el campo ejecuta algo del sistema)
; id      |      | whoami      |      $(id)

### IDOR / control de acceso
/perfil?id=12  →  /perfil?id=13     (¿veo datos ajenos?)

### BARRIDO
nikto -h http://127.0.0.1:PUERTO
zaproxy &   # Automated Scan
```

---

# ANEXO B — Troubleshooting (plan B, para no bloquearme en directo)

| Síntoma | Causa probable | Arreglo |
|---|---|---|
| Un alumno **no tiene web arrancable** | no la trajo / no arranca | **emparejar** (auditar la del compañero en su equipo, con permiso) o seguir la **web de demo del proyector** |
| "No sé en qué puerto está mi web" | no miró la consola | la consola al arrancar lo dice; o `ss -ltnp` / `nmap -sT -p- 127.0.0.1` |
| La web no responde (`curl` falla) | no está arrancada / otro host | confirmar `127.0.0.1` y el puerto; no usar `0.0.0.0` para `curl` |
| gobuster muy lento/ruidoso | wordlist grande | bajar `-t` a 10, o usar `dirb http://127.0.0.1:PUERTO` |
| sqlmap "no inyecta" en un POST | pasó la URL en vez de la request | capturar en Burp → `req.txt` → `sqlmap -r req.txt` |
| `rockyou.txt` no existe (si se cracan hashes) | viene comprimido | `sudo gunzip /usr/share/wordlists/rockyou.txt.gz` |
| "Mi web no es vulnerable a nada" | puede ser cierto | **es un resultado válido**: documentar las pruebas hechas y por qué aguanta (eso es `PPS-E6`) |
| Burp no intercepta | se usó Firefox sin proxy | usar el **navegador de Burp** ("Open Browser") |

> **Regla anti-pánico:** si algo no va en un equipo, que ese alumno **mire la pantalla del proyector** (mi web de demo) y lo retomamos después. No paro la clase por un equipo.

---

# ANEXO C — Encuadre del formato de hoy (por qué sin laboratorio)

Hoy **no** monto un laboratorio compartido (DVWA). Cada alumno trabaja sobre **su propia web, ya desplegada en su propio equipo**. Ventajas pedagógicas y éticas:

- **Autorización trivial y real:** el objetivo es tuyo; no hay zona gris legal.
- **Transferencia directa:** encuentras fallos en **tu** código, no en uno de juguete. La corrección de la próxima sesión (`PPS-E7`) es sobre **tu** repositorio.
- **Heterogeneidad = aprendizaje:** como los stacks son distintos, se interioriza que **la vulnerabilidad es un patrón** (dato→operación sin control) y **la contramedida es el mismo principio** traducido a cada tecnología (Anexo D).
- **Límite honesto:** sin víctima controlada, hoy **no** hay reverse shell ni escalada a root (eso exige un entorno aislado, no la máquina del alumno). El alcance de hoy es **auditoría web**; la shell/escalada queda para un laboratorio dedicado (UT8).

> El script `laboratorio/lab.sh` (DVWA) **no se usa hoy**; queda disponible para una sesión futura de post-explotación en entorno aislado.

---

# ANEXO D — TABLA DE TRADUCCIÓN por stack (la "chuleta" del guion agnóstico)

> Proyectar esta tabla todo el Bloque 4. El **ataque** es el mismo; cambia **dónde entra** y **cómo se corrige**.

| Familia (RA3) | Cómo probarlo (igual para todos) | Flask / Python | PHP | Estática (HTML/JS) | Contramedida (al examen) |
|---|---|---|---|---|---|
| **SQLi** (b) | `'` y `' OR '1'='1` en un campo que va a BD | parámetros `?`/ORM, nunca f-strings | PDO `prepare`+`execute` | **no aplica** (sin BD) | Consultas parametrizadas |
| **XSS** (b) | `<script>alert(1)</script>` en campo que se refleja/guarda | Jinja2 autoescapa; quitar `\| safe` | `htmlspecialchars(...)` | `textContent`, no `innerHTML` | Codificación de salida + CSP |
| **Command injection** (b) | `; id` / `$(id)` en campo que ejecuta algo del sistema | `subprocess.run([...], shell=False)` | `escapeshellarg` / evitar `shell_exec` | **no aplica** | Evitar shell / allowlist / args separados |
| **CSRF** (c) | acción sensible por GET sin token | `Flask-WTF` CSRFProtect | token en sesión + hidden | **no aplica** (sin sesión) | Token sincronizador + `SameSite` + POST |
| **Cookies de sesión** (c) | revisar `Set-Cookie` | `SESSION_COOKIE_HTTPONLY/SECURE/SAMESITE` | flags en `session_set_cookie_params` | — | `HttpOnly`, `Secure`, `SameSite`, rotación |
| **IDOR / control de acceso** (d) | cambiar el `?id=` por otro | comprobar dueño del objeto en la vista | comprobar dueño antes de servir | — | Verificar propiedad del objeto en servidor |
| **Fuga de versión / debug** (f, UT5) | `whatweb`, `nmap -sV`, `/.git` | `debug=False`, no exponer `.git` | `ServerTokens Prod` | ocultar comentarios/credenciales en el HTML | Ocultar versión, apagar debug, cabeceras |

---

## Fuentes y referencias (las del taller + las del módulo)
- **PayloadsAllTheThings** — `/usr/share/payloadsallthethings` (SQLi, XSS, command injection).
- **OWASP WSTG 4.x** y **OWASP Cheat Sheets** (Injection, XSS, Session, Access Control, CSRF Prevention).
- **OWASP Top 10** — mapa de familias: A01 Broken Access Control, A03 Injection, A07 Identificación/Autenticación.
- Puente a UT5: OWASP Password Storage Cheat Sheet (`argon2-cffi`), CCN-STIC 652, CIS Benchmarks.

---

### Autoevaluación mía al terminar
- [ ] ¿Todos tuvieron **su** web arrancada y mapearon su **superficie de ataque**?
- [ ] ¿Cada uno probó al menos **una** familia con sus manos sobre **su** web?
- [ ] ¿Quedó claro que **"no es vulnerable", demostrado con evidencia, también es un hallazgo `PPS-E6`**?
- [ ] ¿Se llevaron la frase *"separar el dato del código"* y *"no está cerrado hasta que hay una prueba"*?
- [ ] ¿Entendieron que **el escáner orienta, pero la evidencia la ponen ellos**?
- [ ] Encargo `PPS-E6` (las 4 familias sobre su web) anotado por todos.
