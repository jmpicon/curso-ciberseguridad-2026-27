# PPS · UT4 — Hoja de laboratorio (alumnado)
## Taller de Hacking Ético Web: **audita TU propia web** — enumerar, explotar y razonar la corrección

> **Módulo:** Puesta en Producción Segura · **Unidad:** UT4 · **Fecha:** 2026-12-01
> **Objetivo:** auditar **tu propia web** (la del proyecto transversal o la tuya), **entender por qué ocurre cada fallo** y **razonar su corrección**.
> **Entorno:** **sin laboratorio compartido.** Tu máquina es a la vez el atacante y el anfitrión de la víctima (tu web, en `127.0.0.1`).
> **Importante:** hoy hacemos **auditoría web** (reconocimiento → enumeración → explotación → informe → contramedida). **No** hay reverse shell ni escalada a root: eso exige un entorno aislado, no tu propio equipo.

---

## ⚠️ Reglas de uso (léelas antes de empezar)

1. **Todo ocurre en tu propia máquina**, contra **tu propia web** en `127.0.0.1`. El objetivo es tuyo y tienes permiso total sobre él.
2. **Prohibido** escanear, atacar o probar nada contra: la red del centro, otros equipos, móviles, webs de internet **o la web de un compañero sin su permiso explícito**.
3. Fuera de un objetivo autorizado, lo de hoy es **delito** (arts. 197 bis/ter y 264 del Código Penal). La única diferencia entre un pentester y un delincuente es **la autorización y el alcance**.
4. Al terminar, **para tu web** y **guarda las evidencias**: son tu entrega.

> **No tienes web propia arrancable?** Opciones: (a) usa la del **proyecto transversal**; (b) **emparéjate** y audita la de un compañero **en su equipo, con su permiso**; (c) usa el **portal de prácticas** (`laboratorio/portal/`, Flask) que te da el profesor.

---

## Las 5 fases que vas a recorrer hoy

```
1. RECONOCIMIENTO → 2. ENUMERACIÓN → 3. EXPLOTACIÓN → 4. INFORME → 5. CONTRAMEDIDA
   (tu web, su URL,   (rutas, params,   (entro, o          (lo documento    (cómo se cierra;
    sus formularios)   formularios,      demuestro que NO)  con evidencia)   la próxima sesión,
                       cookie, BD)                                            en tu código: PPS-E7)
```

La fase 4 **no es opcional**: en este módulo, el informe incluye **la contramedida**. Por eso cada ejercicio termina con una casilla **🛡️ Contramedida** que **completas tú**.

> **Principio clave de hoy:** como tu web es única, la fase 3 tiene **dos resultados válidos**: la explotas (y lo evidencias) **o** demuestras con pruebas que **no es explotable** y explicas por qué. **Las dos cosas valen como `PPS-E6`.** "Mi web NO es inyectable, y aquí está la prueba" cuenta tanto como un exploit.

---

# PARTE 1 — Prepara tu objetivo

### 1.1 Arranca tu web y anota su URL local
Según tu stack:
```bash
# Flask / Python:           flask run         → normalmente http://127.0.0.1:5000
# Django:                   python manage.py runserver   → http://127.0.0.1:8000
# PHP (servidor embebido):  php -S 127.0.0.1:8000        → http://127.0.0.1:8000
# PHP con Apache/XAMPP:      → http://localhost/mi-web
# Node/Express:             npm start         → el puerto que diga la consola
# Estática (HTML/JS):       python3 -m http.server 8000  → http://127.0.0.1:8000
```
> Mi URL de objetivo: `http://127.0.0.1:______`  ·  Mi stack: ______________

### 1.2 Comprueba que responde (desde otra terminal)
```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:PUERTO   # espero 200 (o 302 si redirige a login)
```

### 1.3 Dibuja la "superficie de ataque" de tu web
No se puede atacar lo que no se ha mapeado. Rellena esta tabla de **tu** web:

| Pregunta | Mi web |
|---|---|
| ¿Qué **URLs/rutas** tiene? | … |
| ¿Qué **formularios** y **campos**? (login, búsqueda, comentarios…) | … |
| ¿Qué **parámetros** en la URL? (`?id=`, `?q=`) | … |
| ¿Tiene **login / sesión**? ¿**cookies**? | … |
| ¿Tiene **base de datos**? ¿Qué motor? | … |
| ¿Algún campo acaba en una **operación del sistema**? | … |

> **Idea clave:** cada entrada de esa tabla es **un punto por donde el dato del usuario entra en tu servidor**. La seguridad web es **qué haces con ese dato**. Hoy lo compruebas campo a campo.

✅ **Comprueba:** tu web responde y la tabla de superficie está rellena.

---

# PARTE 2 — Ver el tráfico con Burp Suite

### 2.1 Abrir Burp y su navegador
```bash
burpsuite &
```
1. "Temporary project" → Next → "Use Burp defaults" → **Start Burp**.
2. Pestaña **Proxy** → botón **"Open Browser"** (trae el proxy ya configurado; no toques certificados).
3. En ese navegador: abre **tu** web, `http://127.0.0.1:PUERTO`.

### 2.2 Interceptar y repetir una petición de TU web
1. **Proxy → Intercept → "Intercept is on"**.
2. En tu web, usa **un formulario o enlace** (login, búsqueda, enviar comentario…). La petición se **congela** en Burp.
3. Localiza: el **método**, los **parámetros** y la **cookie** de sesión (si la hay).
4. Botón derecho → **"Send to Repeater"** → pestaña **Repeater**.
5. Cambia el valor de un parámetro → **Send** → observa cómo cambia la respuesta.
6. Vuelve a **Proxy** y pon **"Intercept is off"**.

> **Anota:** ¿qué partes de una petición se pueden manipular? _______________
> **Repeater es donde vas a vivir el resto del día.**

---

# PARTE 3 — Reconocimiento y enumeración (sobre tu web)

### 3.1 Puertos y servicio
```bash
nmap -sT -sV -p PUERTO 127.0.0.1
```

### 3.2 Tecnología del servidor web
```bash
whatweb http://127.0.0.1:PUERTO
```
> Anota: servidor → ______ · lenguaje → ______ · versión → ______

### 3.3 Rutas no enlazadas
```bash
gobuster dir -u http://127.0.0.1:PUERTO \
  -w /usr/share/wordlists/dirb/common.txt \
  -x php,txt,html -t 10
```
> Anota 2 rutas interesantes: ______________________ (¿aparece `/.git`, `/config`, algún `.bak`, un `/admin` sin login?)

> **🛡️ Contramedida (complétala tú):** ¿qué información está "regalando" tu servidor que **no debería** en producción (versión, modo debug, rutas internas)? ¿Cómo se oculta/apaga?
> _______________________________________________________________

---

# PARTE 4 — Explotación (OWASP), cada familia en TU stack

> Por cada familia: **(1) pruébala en tu web** → **(2) mira el resultado (vulnerable o no)** → **(3) completa la contramedida**.
> Si una familia **no aplica** a tu web (p. ej. SQLi sin base de datos), **documéntalo**: "no aplica, porque …". Eso también es `PPS-E6`.
> Usa la **tabla de traducción por stack** del final para saber **dónde** entra y **cómo** se corrige en tu tecnología.

## 4.1 Inyección SQL — (si tu web tiene base de datos)
En un campo que llegue a la BD (login, búsqueda, `?id=`), prueba en orden:
```
'
'  OR  '1'='1
```
> ¿Suelta un error de SQL, se "cae" o te devuelve de más? → señal de inyección. Anota el efecto: ______

**Confirmación con sqlmap:**
```bash
# GET con parámetro:
sqlmap -u "http://127.0.0.1:PUERTO/ruta?id=1" --batch --level=2
# Formulario POST: captura la request en Burp (botón derecho → "Copy to file" → req.txt)
sqlmap -r req.txt --batch --level=2
```
> **Si aguanta** todas las pruebas: documenta "no inyectable" y por qué (seguramente usas consultas parametrizadas). Hallazgo válido.

> **🛡️ Contramedida (complétala tú):** ¿cómo se llama la técnica que separa el **dato** del **código** SQL? ¿Cómo se escribe en **tu** lenguaje?
> _______________________________________________________________

---

## 4.2 Cross-Site Scripting (XSS) — (casi todas las webs)
En un campo que la web **refleje** o **guarde** (búsqueda, comentario, perfil, nombre):
```
<script>alert('XSS')</script>
<script>alert(document.cookie)</script>
```
> ¿Salta el `alert` → hay XSS. ¿Sale el `<script>` **impreso como texto** → tu web ya escapa la salida (contramedida funcionando). Anota cuál de los dos:  ______

> **🛡️ Contramedida (complétala tú):** el fallo no es dejar escribir `<script>`, es **devolverlo sin ______ de salida**. ¿Qué cabecera HTTP ayuda como defensa extra?
> _______________________________________________________________

---

## 4.3 CSRF y sesión — (si tu web tiene login)
1. ¿Una acción que **cambia algo** se dispara con una simple URL (GET) sin token? Pruébalo con **tu** endpoint:
   ```
   http://127.0.0.1:PUERTO/______?______   (adáptalo a tu web)
   ```
2. Inspecciona la cookie de sesión (Burp o DevTools → Application → Cookies): ¿tiene **`HttpOnly`**, **`Secure`**, **`SameSite`**?
> Anota qué flags le faltan: ______________________

> **🛡️ Contramedida (complétala tú):** ¿qué valor único por formulario impide el CSRF? ¿Qué tres atributos de la cookie de sesión hay que poner (`____`, `____`, `____`)? ¿Por qué una acción que cambia estado nunca debe ir por GET?
> _______________________________________________________________

---

## 4.4 Inyección de comandos e IDOR
**A) Command injection** — solo si algún campo **ejecuta algo del sistema** (genera un PDF, hace `ping`, convierte una imagen):
```
; id        | whoami        $(id)
```
> ¿Ves la salida de `id`/`whoami`? → tu web ejecuta órdenes del sistema con lo que escribe el usuario (gravísimo). Si no tienes campos así → "no aplica".

**B) Control de acceso / IDOR** — si tienes recursos con `?id=`:
```
# /perfil?id=12  →  cámbialo a  /perfil?id=13
```
> ¿Ves datos de **otro usuario** sin ser su dueño? → **IDOR / Broken Access Control**. Anota: ______

> **🛡️ Contramedida (complétala tú):** en command injection, ¿por qué es peligroso montar un comando con la entrada del usuario y qué es una *allowlist*? En IDOR, ¿qué debe comprobar el servidor en **cada** acceso?
> _______________________________________________________________

---

# PARTE 5 — Barrido automático + verificación

Pasa un escáner por **tu** web para cazar lo que se te haya escapado:
```bash
nikto -h http://127.0.0.1:PUERTO
# o, más completo:
zaproxy &   # Quick Start → Automated Scan → URL de tu web → Attack
```
> **⚠️ Criterio del módulo:** un escáner da **falsos positivos y negativos**. Que marque algo **no** prueba que exista; que **no** lo marque **no** prueba que estés seguro. **Verifica cada hallazgo a mano** (reproduciéndolo en Burp). *Que desaparezca una alerta del escáner no prueba que la vulnerabilidad esté corregida.*

---

# PARTE 6 — Cierre: informe y limpieza

### Estructura del informe `PPS-E6`
```
1. Alcance y permiso (MI web, en MI equipo, URL, stack)
2. Metodología (recon → enumeración → pruebas por familia → barrido)
3. Hallazgos (por familia: VULNERABLE o NO, con EVIDENCIA)
4. Contramedida (cómo se corrige cada uno, en MI stack)   ← obligatorio
5. Anexos (comandos, salidas de sqlmap/nikto/ZAP, capturas)
```

### 🧹 Cierre
```bash
# Para tu web (Ctrl+C en la terminal donde la arrancaste).
# Guarda la carpeta de evidencias (recon-*.txt, scan-*.txt, req.txt, capturas) — es tu PPS-E6.
```

---

# 📌 ENTREGA — `PPS-E6`

Documenta **las cuatro familias** sobre **tu** web: inyección (SQLi/comandos), XSS, sesión/CSRF y control de acceso/IDOR. Por cada una:

1. **Qué probé** (carga/petición + **captura de pantalla**).
2. **El resultado**: **vulnerable** (con su efecto) **o** **no vulnerable / no aplica** (con la prueba y el porqué).
3. **La contramedida** concreta **en mi stack** (la que has ido completando arriba).

> Criterio del módulo: *una vulnerabilidad no está cerrada hasta que existe una prueba que fallaría si alguien la reintroduce.* En la próxima sesión (`PPS-E7`) convertimos estas contramedidas en **correcciones de código en tu repositorio con su prueba de regresión**.

---

## TABLA DE TRADUCCIÓN por stack (tu chuleta)

> El **ataque** es el mismo; cambia **dónde entra** y **cómo se corrige** en tu tecnología.

| Familia | Cómo probarlo | Flask / Python | PHP | Estática (HTML/JS) | Contramedida |
|---|---|---|---|---|---|
| **SQLi** | `'` y `' OR '1'='1` en campo que va a BD | parámetros `?`/ORM, nunca f-strings | PDO `prepare`+`execute` | no aplica (sin BD) | Consultas parametrizadas |
| **XSS** | `<script>alert(1)</script>` en campo reflejado/guardado | Jinja2 autoescapa; quita `\| safe` | `htmlspecialchars(...)` | `textContent`, no `innerHTML` | Codificación de salida + CSP |
| **Command injection** | `; id` / `$(id)` en campo que ejecuta algo | `subprocess.run([...], shell=False)` | `escapeshellarg` / evitar `shell_exec` | no aplica | Evitar shell / allowlist |
| **CSRF** | acción sensible por GET sin token | `Flask-WTF` CSRFProtect | token en sesión + hidden | no aplica | Token + `SameSite` + POST |
| **Cookies** | revisar `Set-Cookie` | `SESSION_COOKIE_HTTPONLY/SECURE/SAMESITE` | `session_set_cookie_params` | — | `HttpOnly`,`Secure`,`SameSite` |
| **IDOR** | cambiar el `?id=` por otro | comprobar dueño del objeto | comprobar dueño antes de servir | — | Verificar propiedad en servidor |

---

## Chuleta de comandos

```bash
# OBJETIVO = TU WEB (127.0.0.1:PUERTO)
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:PUERTO
# RECON
nmap -sT -sV -p PUERTO 127.0.0.1
whatweb http://127.0.0.1:PUERTO
gobuster dir -u http://127.0.0.1:PUERTO -w /usr/share/wordlists/dirb/common.txt -x php,txt,html -t 10
# SQLi
'   /   ' OR '1'='1
sqlmap -r req.txt --batch --level=2
# XSS
<script>alert(document.cookie)</script>
# Command injection / IDOR
; id        |   /perfil?id=13
# BARRIDO
nikto -h http://127.0.0.1:PUERTO
```

### Si algo falla
- No sé el puerto de mi web → lo dice la consola al arrancar; o `ss -ltnp`.
- `curl` no responde → confirma `127.0.0.1` y el puerto; no uses `0.0.0.0` para `curl`.
- sqlmap no inyecta en un POST → captura la request en Burp → `req.txt` → `sqlmap -r req.txt`.
- gobuster muy lento → baja `-t` a 10 o usa `dirb`.
- "Mi web no es vulnerable a nada" → es un resultado válido: documenta las pruebas y por qué aguanta.
- Si tu equipo no va, sigue la demostración por el proyector y retómalo después.
