# Proyecto individual — 1ª evaluación · Ciberseguridad (1CES)
## Seguridad de una aplicación y gestión de incidentes

> **Plantilla de informe.** Rellena cada apartado conforme vayas haciendo las pruebas. Borra los textos en *cursiva entre corchetes* (son instrucciones) y deja tu contenido.
> **Entrega:** un único PDF llamado **`Apellidos_Nombre_Proyecto_Ciberseguridad.pdf`**, por el canal indicado en clase, **miércoles 9 de diciembre** antes de terminar la sesión.
> **Regla de oro:** no pongas capturas sin explicar. Diferencia siempre lo **observado** de lo que **deduces**, y lo **confirmado** de lo **no detectado** o **no aplicable**.

---

## Datos

- **Nombre y apellidos:** _[…]_
- **Número de lista:** _[…]_
- **Fecha:** _[…]_
- **Aplicación auditada:** _[nombre de tu web]_

## Descripción del laboratorio / aplicación
*[Breve: qué es tu aplicación, tecnología (Flask/PHP/estática…), funciones principales, qué datos maneja y cómo la ejecutas en local (URL y puerto, p. ej. `http://127.0.0.1:5000`). Indica que trabajas en un laboratorio autorizado y con datos ficticios.]*

---

# 1. Puesta en Producción Segura (martes 1-dic)

> Revisar tu web **como desarrollador** y demostrar que sabes mejorarla **sin romper su funcionamiento**.

### 1.1 Descripción de la aplicación
*[Tecnología, funciones, datos que maneja, cómo se ejecuta en local.]*

### 1.2 Dos comprobaciones de seguridad (mínimo)
> Elige **al menos dos** de: validación de entradas, autenticación, permisos, gestión de secretos o configuración.

**Comprobación A — _[nombre]_**
- **Riesgo que existe:** *[…]*
- **Qué he comprobado y cómo:** *[petición/prueba + evidencia]*
- **Resultado:** ☐ fallo confirmado ☐ no detectado ☐ no aplicable — *[explica]*

**Comprobación B — _[nombre]_**
- **Riesgo que existe:** *[…]*
- **Qué he comprobado y cómo:** *[…]*
- **Resultado:** ☐ fallo confirmado ☐ no detectado ☐ no aplicable — *[explica]*

### 1.3 Una mejora concreta (antes / después)
> Guarda la versión anterior antes de tocar nada (git o copia identificada).

- **Qué cambio y por qué:** *[si no hay fallo confirmado, justifica una mejora preventiva]*
- **Código / configuración ANTES:**
  ```
  [pega aquí el fragmento vulnerable]
  ```
- **Código / configuración DESPUÉS:**
  ```
  [pega aquí el fragmento corregido]
  ```

### 1.4 Comprobación del resultado (antes vs. después)
- **Repito la prueba de seguridad:** *[evidencia de que el fallo ya no se reproduce]*
- **Prueba de funcionamiento normal:** *[evidencia de que la app sigue funcionando]*
- **Comparación antes/después:** *[qué cambió]*

---

# 2. Gestión de Incidentes (miércoles 2-dic)

> Trabajar con las **evidencias y alertas de Wazuh** de las prácticas anteriores. **No** hace falta lanzar ataques nuevos.

### 2.1 Incidente elegido y contexto
- **Incidente / intento de ataque:** *[cuál de las prácticas anteriores]*
- **Equipo afectado y actividad simulada:** *[…]*

### 2.2 Alertas y registros en Wazuh
> Filtra por agente, fecha y regla. Conserva las evidencias originales.

| Intervalo temporal (con zona horaria) | Agente | Regla | Nivel | Campos relevantes |
|---|---|---|---|---|
| *[…]* | *[…]* | *[…]* | *[…]* | *[…]* |

*[Pega capturas o extractos de logs identificados.]*

### 2.3 Línea temporal (mínimo 3 eventos con evidencia)
> Indica la zona horaria. Diferencia lo **observado** de lo que **deduces**.

1. **_[hora]_** — *[evento, respaldado por qué evidencia]*
2. **_[hora]_** — *[…]*
3. **_[hora]_** — *[…]*

### 2.4 Clasificación, impacto y éxito
- **Clasificación del incidente:** *[…]*
- **Posible impacto:** *[…]*
- **¿Hay pruebas de que el ataque tuvo éxito?** *[una alerta por sí sola NO demuestra compromiso]*

### 2.5 Medidas de respuesta
> No ejecutes cambios destructivos: **explica** qué harías y **cómo verificarías** el resultado.

- **Contención:** *[…]*
- **Erradicación:** *[…]*
- **Recuperación:** *[…]*
- **Prevención:** *[…]*

---

# 3. Hacking Ético (jueves 3-dic)

> Ponerte en el papel del **auditor** sobre tu web en local (o la copia original del martes).

### 3.1 Alcance y superficie de ataque
- **Equipo, aplicación y servicios autorizados:** *[…]*
- **Superficie de ataque identificada:** *[rutas, formularios, parámetros, sesión/cookies, BD…]*

### 3.2 Reconocimiento y enumeración
> Herramientas vistas en clase (nmap, gobuster, whatweb, Burp…).

- **Qué he lanzado y qué información he obtenido:** *[…]*
- **Qué significa esa información:** *[…]*

### 3.3 Dos comprobaciones de seguridad (mínimo)
> De las familias practicadas y **aplicables a tu web**. Contrasta a mano cuando sea posible.

**Comprobación 1 — _[familia: SQLi / XSS / CSRF-sesión / IDOR / command injection]_**
| Campo | Contenido |
|---|---|
| **Objetivo** | *[qué pruebo y dónde]* |
| **Herramienta** | *[navegador / Burp / sqlmap / nmap…]* |
| **Evidencia** | *[petición/carga + captura]* |
| **Resultado** | ☐ confirmado ☐ no detectado ☐ no aplicable |
| **Impacto** | *[…]* |
| **Recomendación** | *[contramedida concreta en tu stack]* |

**Comprobación 2 — _[familia]_**
| Campo | Contenido |
|---|---|
| **Objetivo** | *[…]* |
| **Herramienta** | *[…]* |
| **Evidencia** | *[…]* |
| **Resultado** | ☐ confirmado ☐ no detectado ☐ no aplicable |
| **Impacto** | *[…]* |
| **Recomendación** | *[…]* |

> Recuerda: **no encontrar un fallo no demuestra que la web sea segura.** Documenta también lo "no detectado" y lo "no aplicable".

---

# 4. Conclusión final

*[Relaciona lo aprendido como **desarrollador** (PPS), **analista de incidentes** (IC) y **auditor** (HE), aunque las evidencias vengan de laboratorios distintos. Qué conecta los tres papeles.]*

---

## ✅ Antes de entregar, reviso
- [ ] Están los **tres apartados** y las evidencias son **legibles y explicadas**.
- [ ] Las conclusiones **coinciden** con los resultados y **no hay datos sensibles** (ni contraseñas, tokens o datos personales en capturas).
- [ ] La **mejora de seguridad** (apartado 1) está **comprobada** (antes/después).
- [ ] El **incidente** (apartado 2) tiene **línea temporal** con evidencias.
- [ ] El informe es **mío**. Si uso IA como apoyo, **lo indico** y **verifico** los resultados.
- [ ] El archivo se llama **`Apellidos_Nombre_Proyecto_Ciberseguridad.pdf`**.

> **Cómo se evalúa** (cada asignatura sobre 10): Ejecución técnica 30 % · Calidad y trazabilidad de evidencias 25 % · Comprensión y justificación técnica 35 % · Claridad y organización del informe 10 %.
