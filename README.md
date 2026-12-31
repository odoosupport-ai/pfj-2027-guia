# PFJ 2027 · Santa Fe 1 — Guía Digital de Bolsillo

> **“Regocíjate en Cristo” — Filipenses 4:4**

Aplicación web progresiva (PWA) y guía operativa de bolsillo diseñada para los **coordinadores auxiliares** y **consejeros** de las **Compañías 7 y 8** en la conferencia *Para la Fortaleza de la Juventud* (PFJ / FSY) 2027 — Sesión **Santa Fe 1** (Argentina).

🌐 **Acceso en vivo:** [https://odoosupport-ai.github.io/pfj-2027-guia/](https://odoosupport-ai.github.io/pfj-2027-guia/)

---

## ✨ Qué incluye la app (v6)

* **Horario Argentino (Día 0 al Día 6):** Cronograma adaptado a hora local con vista **Ahora / Después** y anuncios sugeridos del día.
* **Actividades por Bloques + Temporizador universal:** Actividades clave con **temporizador preciso basado en `Date.now()`** (no se atrasa con la pantalla bloqueada), aviso por vibración al finalizar cada bloque y referencias de páginas de los manuales oficiales.
* **Checklist personalizado por rol:** Diferenciado para Coordinadores Auxiliares (`auxh` / `auxm`) y para cada grupo de consejeros, incluyendo tareas asignadas en vivo desde Firebase.
* **Preguntas Frecuentes (FAQ) + Mini-chat offline (`Ayuda PFJ`):** Buscador instantáneo y asistente local por palabras clave basado en el *Manual para el personal* y el *Manual para el participante* (funciona sin internet y sin exponer API keys).
* **Protocolo SOS / Emergencia:** Acceso rápido en el encabezado con las reglas clave de seguridad y bienestar (no quedarse a solas con un joven, recuentos e informe inmediato a Coordinadores de Bienestar).
* **Panel Privado con Firebase:**
  * **Admins (`auxh`, `auxm`):** Notas del día y acuerdos nocturnos con botón *Copiar para WhatsApp*, asignación de tareas por grupo, estado de recuentos en tiempo real y gestión de jóvenes por grupo.
  * **Consejeros:** Vista filtrada únicamente a su compañía (**Compañía 7** o **Compañía 8**), reporte rápido de recuento presencial (presentes / total esperado, con fecha y hora) y lista de jóvenes asignados.

---

## 🗂️ Estructura del repositorio

```text
pfj-2027-guia/
├── index.html      # Aplicación principal (UI, lógica, Firebase Auth/Firestore y chat offline)
├── manifest.json   # Configuración PWA para instalar en Android e iPhone
├── sw.js           # Service Worker para caché y apertura en modo avión / sin señal
└── README.md       # Documentación del proyecto
