# 🧠 Mi Organizador — Enfoque, Bloques y Rachas

Aplicación web personal de productividad diseñada para transformar notas desordenadas o fotos de libretas escritas a mano en tareas organizadas por bloques, micro-pasos accionables, un **Top 3 diario** y **rachas de hábitos** estilo Duolingo.

🔗 **Demo / Acceso:** [https://opi09-desig.github.io/mi-organizador/](https://opi09-desig.github.io/mi-organizador/)

---

## ✨ Funciones principales

- **🧠 Vaciado mental con IA (Texto y Fotos):** Escribe pendientes revueltos o sube una o varias fotos de tu libreta. Gemini extrae automáticamente las tareas, detecta fechas/horas, las clasifica en bloques y divide las tareas grandes en micro-pasos.
- **⭐ Top 3 Prioridades de Hoy:** Permite fijar máximo 3 tareas clave al inicio de la pantalla para mantener el enfoque y evitar la saturación.
- **📦 Organización por Bloques:** Filtra tus actividades por categoría (`Citas`, `Escuela`, `Proyectos`, `Hogar` y `Personal`), con soporte para micro-pasos interactivos y creación manual.
- **🔥 Rachas Diarias:** Seguimiento de hábitos cotidianos con contador de días consecutivos y récord personal.
- **📱 Sincronización multiplataforma:** Al estar conectada a Supabase, cualquier foto o tarea que subas desde el celular aparece al instante en tu computadora.

---

## 🛠️ Stack Tecnológico

- **Frontend:** HTML5, Tailwind CSS (CDN) y JavaScript puro (desplegado en **GitHub Pages**).
- **Base de datos y Autenticación:** **Supabase** (PostgreSQL + Auth + Row Level Security).
- **Inteligencia Artificial:** **Google Gemini API** (`gemini-3.5-flash-lite`) vía Google AI Studio.

---

## 🔒 Privacidad y Seguridad

- **Cero credenciales en el código:** La URL de Supabase, la clave pública (`anon`) y tu API Key de Gemini nunca se suben al repositorio; se configuran desde la interfaz y se guardan únicamente en el `localStorage` de tu navegador.
- **Datos privados (RLS):** Las tablas en Supabase tienen *Row Level Security* activado, garantizando que únicamente tu usuario autenticado pueda leer, crear o modificar sus tareas y hábitos.

---

## 🚀 Cómo desplegar tu propia instancia

1. **Clona o haz fork** de este repositorio y activa **GitHub Pages** desde `Settings → Pages` (rama `main`).
2. **Configura Supabase:**
   - Crea un proyecto gratuito en [supabase.com](https://supabase.com).
   - Ejecuta el esquema SQL en el **SQL Editor** para crear las tablas `tasks` y `habits` con sus políticas RLS.
   - Crea tu usuario en **Authentication → Users** (con *Auto Confirm User* activado) y desactiva el registro público si es de uso personal.
3. **Obtén tu clave de Gemini:**
   - Genera una API Key gratuita en [aistudio.google.com](https://aistudio.google.com).
4. **Conecta e inicia sesión:**
   - Abre tu enlace de GitHub Pages, despliega **⚙️ Claves de conexión**, pega tus credenciales de Supabase y Gemini, e inicia sesión con tu correo y contraseña.

---

## 🗺️ Próximas mejoras (V2)

- [ ] Entrada por dictado de voz (Web Speech API).
- [ ] Edición rápida de tareas y fechas existentes.
- [ ] Resumen semanal de tareas completadas y rachas.
