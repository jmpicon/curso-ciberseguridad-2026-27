# PPS · UT4 — Vulnerabilidades web I: entrada, inyección, sesión y control de acceso

**RA3 (a, b, c, d)** · Servicio SOC: Prevención — gestión de vulnerabilidades · Evidencias `PPS-E6`, `PPS-E7`

## Qué vamos a conseguir

Auditar **tu propia web**, reproducir en ella los fallos web más comunes (o demostrar con evidencia que no los tiene) y corregir su causa con una prueba de regresión.

## Antes de empezar

Objetivo = **tu web**, ya desplegada **en tu equipo** (la del proyecto transversal o la tuya). No se monta un laboratorio compartido. Si no tienes web propia arrancable: usa la del proyecto transversal, **emparéjate** con un compañero (auditas la suya, en su equipo, con su permiso) o usa el **portal de prácticas** en `laboratorio/portal/`.

Herramientas: navegador + proxy (Burp), `nmap`, `whatweb`, `gobuster`, `sqlmap`, `nikto`/ZAP; Python/pytest y Semgrep para la fase de corrección.

Consulta la [guía de instalación](../../comun/GUIA-INSTALACION.md), la [guía de herramientas](../../comun/GUIA-HERRAMIENTAS.md) y las [precisiones del curso](../../comun/PRECISIONES-DEL-CURSO.md). Prepara una carpeta propia para resultados; conserva intactas tus evidencias.

## Ruta de trabajo

1. Arranca **tu web** y anota su URL local (`http://127.0.0.1:PUERTO`) y su stack. Mapea su **superficie de ataque** (rutas, formularios, parámetros, sesión/cookies, base de datos).

2. Sigue [`PPS-UT4-LAB-ALUMNADO-2026-12-01-recon-a-root.md`](PPS-UT4-LAB-ALUMNADO-2026-12-01-recon-a-root.md). Para cada familia (SQLi, XSS, CSRF/sesión, command injection/IDOR) guarda **petición, respuesta y efecto observado**. Si una familia **no aplica** a tu web, documéntalo con la prueba y el porqué: también es un hallazgo válido de `PPS-E6`.

3. Localiza en **tu propio código** el dato del usuario que llega a la operación sensible (consulta, salida HTML, orden del sistema, acceso a objeto).

4. Escribe primero un test que falle ante el defecto. Corrige con **consultas parametrizadas**, **escape contextual de salida**, **gestión de sesión/CSRF** o **autorización por objeto** según corresponda a tu stack (usa la tabla de traducción de la hoja de laboratorio).

5. Ejecuta tests positivos y negativos: un usuario autorizado debe poder trabajar y otro no debe acceder al mismo objeto.

6. Entrega `PPS-E7` con el cambio, las regresiones y la comparación antes/después, sobre **tu** repositorio.

> **Alcance de la sesión de hoy:** auditoría web (recon → enumeración → explotación → informe → contramedida). **No** hay reverse shell ni escalada a root: eso exige un entorno aislado, no tu propio equipo, y queda para un laboratorio dedicado (UT8).

## Cómo comprobar que está hecho

Cuatro familias con evidencia (explotadas o descartadas con prueba); corrección estructural en tu código; permisos legítimos conservados.

> Que desaparezca una alerta del escáner no prueba que la vulnerabilidad esté corregida.

## Desarrollo y fichas

- [Explicación completa de la unidad](../unidades/UT4-vulnerabilidades-web-i.md).
- [Hoja de laboratorio (hoy)](PPS-UT4-LAB-ALUMNADO-2026-12-01-recon-a-root.md)
- [ficha-PPS-E6-explotacion](laboratorio/ficha-PPS-E6-explotacion.md)
- [ficha-PPS-E7-correccion](laboratorio/ficha-PPS-E7-correccion.md)
- [portal de prácticas (fallback, Flask)](laboratorio/portal/README-alumnado.md)

## Entrega y revisión

Los nombres y formatos están en el [cuaderno de entregables](../evaluacion/entregables.md). Antes de entregar, comprueba alcance, pasos reproducibles, resultados, interpretación y límites. Identifica tu trabajo por número de lista, módulo y evidencia.

Incluye una dificultad que hayas resuelto y explica por qué la solución funciona. Si utilizas una salida de ejemplo, declárala; no la presentes como ejecución propia.
