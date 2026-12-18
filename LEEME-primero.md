# Forja · Entrenador personal y nutricionista digital

App web instalable (PWA) que funciona en Android, iPhone, iPad y computador. No necesita cuentas, servidores ni APIs de pago: todo se calcula en tu dispositivo y funciona sin internet una vez instalada.

---

## 1. Cómo usarla en 5 minutos

1. **Crea tu perfil** la primera vez: edad, estatura, peso, objetivo, días y minutos por sesión, y el equipo que tienes.
2. **Pantalla Hoy**: verás la sesión que toca, tu comida del día, el agua, el cardio y los consejos del coach. Responde el «¿Cómo amaneciste?» (10 segundos) para que el coach ajuste la intensidad.
3. **Entrenar**: pulsa *Empezar*. En cada ejercicio verás el peso sugerido. Escribe kg y repeticiones y marca ✓ al terminar cada serie: arranca solo el temporizador de descanso. Al final pulsa *Terminar sesión*.
4. **Comida**: pulsa + en cada comida, busca el alimento (hay más de 70, incluidos alimentos colombianos como arepa, patacón, ajiaco o kumis), elige la porción y listo. Lo que comes seguido aparece primero. Para comidas fuera de casa usa *Entrada rápida*.
5. **Progreso**: pésate 3–4 veces por semana (en ayunas). Aquí ves tu tendencia de peso, tu fuerza estimada, las series por músculo y el cardio.

**Consejo:** registrar comidas y peso durante 2–3 semanas es lo que permite que la app aprenda tu gasto calórico real.

---

## 2. Cómo instalarla en tu celular (gratis, todo desde el celular)

Usa la carpeta **Forja-para-GitHub**: son solo 8 archivos, sin subcarpetas, pensados para subirlos desde el celular.

### Parte A · Publicarla en GitHub Pages (una sola vez, ~10 minutos)
1. **Descomprime el ZIP** en tu celular: abre la app *Archivos* (o *Files de Google*), toca el ZIP y elige *Extraer*. Verás la carpeta `Forja-para-GitHub` con 8 archivos.
2. **Crea tu cuenta** en github.com desde Chrome (gratis). Usa un nombre de usuario corto: será parte de la dirección de tu app.
3. **Activa la vista de escritorio**: en Chrome, menú ⋮ → marca *Sitio de escritorio*. GitHub muestra más opciones así.
4. **Crea el repositorio**: toca el **+** arriba a la derecha → *New repository*. Nombre: `forja`. Déjalo en **Public** y marca *Add a README file*. Toca *Create repository*.
5. **Sube los archivos**: dentro del repositorio toca *Add file* → *Upload files* → *choose your files*. Entra a la carpeta `Forja-para-GitHub`, **mantén presionado** el primer archivo y toca los demás hasta seleccionar los 8. Toca *Commit changes* (botón verde) y espera a que termine.
6. **Activa la página**: toca *Settings* (pestaña de arriba; desliza si no la ves) → en el menú, *Pages*. En *Branch* elige `main`, deja `/ (root)` y toca *Save*.
7. **Espera 1–2 minutos** y recarga esa misma página: aparecerá *Your site is live at* `https://TU-USUARIO.github.io/forja/`. Esa es la dirección de tu app.

### Parte B · Instalarla en cada celular
- **Android:** abre la dirección en Chrome (quita *Sitio de escritorio*) → menú ⋮ → *Instalar aplicación* (o *Agregar a pantalla principal*).
- **iPhone:** ábrela en **Safari** → botón Compartir → *Agregar a inicio*.
- **Computador:** en Chrome o Edge, icono de instalar en la barra de direcciones.

Queda con su icono, abre sin internet y **guarda todo en el celular de forma acumulativa**: no se borra al cerrar. Si mantienes presionado el icono verás accesos rápidos a *Entrenar* y *Registrar comida*.

### Parte C · Usarla en otro celular
Instálala con la misma dirección. Cada celular guarda sus propios datos. Para llevar los tuyos a otro celular: *Perfil → Copia de seguridad* (envíatela por WhatsApp o Drive) y en el otro celular *Perfil → Importar*.

### Actualizar la app más adelante
Sube los archivos nuevos con *Add file → Upload files* (reemplazan a los viejos). Los celulares se actualizan solos la siguiente vez que abran la app con internet. Tus datos no se tocan.

### Opción para computador
En la carpeta `forja` (código fuente), ejecuta `python3 -m http.server 8000` y abre `http://localhost:8000`. Para regenerar la carpeta plana: `npm i esbuild` y `python3 build.py`.

---

## Novedades de la versión 2
- **Configuración una sola vez**: tus datos se guardan en el celular (dos copias internas). Cada mes (o cada 2 semanas / 2 meses, tú eliges) te pide revisar tu peso y objetivo.
- **Kilos o libras por ejercicio**: cambia con un toque según la máquina; la app recuerda la unidad de cada una y calcula todo internamente en kg.
- **Cronómetros**: reloj de la sesión con aviso de ritmo, reloj por ejercicio con el tiempo recomendado, descanso recomendado (con sonido y vibración) y cuenta regresiva para ejercicios por tiempo como la plancha.
- **Tus propios ejercicios**: crea máquinas o variantes y añade cualquier ejercicio a mitad de sesión, o haz un *Entreno libre*.
- **Cómo se hace**: cada ejercicio tiene un dibujo del movimiento (posición inicial y final) y 3 claves de técnica, más su historial y gráfica.
- **Tu plato**: reparto visual de proteína, carbohidratos y grasas, y cuánto servir medido con la mano.
- **Foto de la comida**: estima alimentos y macros desde una foto (dentro de Claude, o con una IA con visión conectada en Perfil).
- **Más gráficas**: peso, fuerza por ejercicio, volumen semanal, sesiones, calorías y proteína diarias, cardio.
- **Excel con gráficas**: *Progreso → Descargar Excel* genera un archivo con todas tus series, comidas, peso y cardio, más 6 gráficas nativas de Excel.

---

## 3. La «inteligencia» de la app y sus límites

Forja tiene dos niveles. El primero viene incluido y no cuesta nada; el segundo es opcional.

### Nivel 1 · Coach incorporado (sin internet, sin pagos)
Son algoritmos basados en principios reconocidos de ciencias del ejercicio y nutrición, que se adaptan con tus registros:

| Qué hace | Cómo aprende de ti |
|---|---|
| **Plan semanal** según tus días (2–6), con cuerpo completo, torso/pierna o empuje-tirón-pierna | Recuerda los ejercicios que cambias y rota las sesiones en orden |
| **Ajuste al tiempo**: si la sesión no cabe en tus minutos, reduce series de aislamiento, crea superseries y recorta | Compara cuánto tardas realmente con lo estimado y corrige sus cálculos |
| **Cargas sugeridas** por ejercicio con *doble progresión* | Si completas el rango alto, sube el peso; si fallas dos veces, baja 10 % |
| **Calorías y macros**: fórmula Mifflin-St Jeor y luego tu gasto real | Con 10+ días de comidas y 2+ semanas de pesajes calcula tu gasto real (ingesta − cambio de peso × 7700 kcal/kg) y lo mezcla con la fórmula |
| **Ritmo de ganancia de peso** según tu nivel | Propone ±150 kcal si subes muy rápido o no subes |
| **Volumen por músculo** (10–20 series semanales) | Avisa qué grupos se están quedando atrás |
| **Estancamiento y descargas** | Si 2+ ejercicios no mejoran en 3 sesiones, propone una semana de descarga |
| **Cardio por zonas** (FC máx. de Tanaka, zona 2 e intervalos 4×4) y meta de 150 min/semana de la OMS | Reparte los minutos que faltan en la semana y evita robar recuperación a las pesas |
| **Recuperación diaria** (sueño, energía, agujetas) | Baja la intensidad cuando tu recuperación es baja |

**Limitaciones:**
- No es una red neuronal: son reglas explícitas. Son predecibles y transparentes, pero no entienden preguntas libres.
- Las estimaciones (1RM, gasto calórico, FC máxima) tienen un margen de error de ±5–10 %.
- La base de alimentos es orientativa: las recetas caseras varían. Crea tus propios alimentos para más precisión.
- Sin registros, la app no puede aprender. Cuanto más constante seas registrando, mejores serán los consejos.
- **No sustituye a profesionales de la salud.** Si tienes una enfermedad, una lesión, dolor, embarazo o tomas medicación, consulta a un médico o nutricionista.

### Nivel 2 · IA conversacional opcional
En **Perfil → IA conversacional** puedes conectar un modelo de lenguaje para hacerle preguntas libres al coach («¿qué ceno para llegar a mi proteína?»). La app le envía un resumen de tus últimos 14 días.

- **Gratis y privado:** instala [Ollama](https://ollama.com) en tu computador, ejecuta `ollama pull llama3.2`, y luego inícialo permitiendo el origen de tu app: `OLLAMA_ORIGINS="*" ollama serve`. Dirección: `http://localhost:11434/v1/chat/completions`. Funciona desde ese mismo computador.
- **LM Studio** (gratis): dirección `http://localhost:1234/v1/chat/completions`.
- **Servicios en la nube** compatibles con la API de OpenAI: pega su dirección, el modelo y tu clave. Algunos tienen capa gratuita, pero sus condiciones cambian.

Límites: los modelos de lenguaje pueden equivocarse o inventar datos, sobre todo los pequeños. La app funciona igual de bien sin esta opción.

---

## 4. Arquitectura (para modificarla o ampliarla)

Código abierto, sin frameworks ni compilación: HTML, CSS y JavaScript moderno (módulos ES). Se edita con cualquier editor de texto.

```
forja/
├── index.html              Estructura base
├── manifest.webmanifest    Datos de instalación (nombre, iconos, colores)
├── sw.js                   Service worker: funciona sin conexión
├── css/app.css             Estilos. Paleta clara y oscura en las primeras líneas
├── icons/                  Iconos de la app
├── build.py              Crea la versión plana para GitHub
└── js/
    ├── app.js              Arranque, navegación y lista de módulos
    ├── core/
    │   ├── store.js        Estado y guardado local (+ migraciones de versión)
    │   ├── bus.js          Eventos entre módulos (workout:finished, meal:added…)
    │   ├── modules.js      Registro de módulos/pantallas
    │   ├── install.js      Instalación PWA
    │   └── utils.js        Fechas, números, estadística
    ├── data/
    │   ├── exercises.js    Biblioteca de ejercicios (añade los tuyos)
    │   └── foods.js        Base de alimentos (añade los tuyos)
    ├── engines/            La «inteligencia», separada de la interfaz
    │   ├── training.js     Plan, ajuste al tiempo, progresión, volumen
    │   ├── nutrition.js    Gasto adaptativo y macros
    │   ├── cardio.js       Zonas y minutos semanales
    │   ├── coach.js        Reglas de consejos (añade reglas aquí)
    │   └── ai.js           Conexión opcional a un modelo de lenguaje
    ├── ui/                 Componentes visuales, gráficas, temporizador
    ├── export/             Excel con gráficas (xlsx.js), ZIP y guardado de archivos
    ├── views/              Pantallas: hoy, entrenar, comida, progreso, perfil, fichas de ejercicio
    └── modules/_plantilla.js   Plantilla para crear una función nueva
```

### Añadir una función nueva
1. Copia `js/modules/_plantilla.js` (por ejemplo, como `sueno.js`).
2. Impórtala en `js/app.js`.
3. Añade el archivo a la lista `ASSETS` de `sw.js` y sube `VERSION` (por ejemplo, `forja-1.1.0`).

Un módulo puede aportar una pantalla, un botón en la barra y consejos propios para el coach, sin tocar el resto del código.

### Ideas para ampliarla
Medidas corporales y fotos de progreso, registro de sueño, lector de código de barras de alimentos (Open Food Facts es gratuito), sincronización entre dispositivos con un servidor propio, recordatorios, conexión a relojes con pulsómetro.

### Publicar cambios
Edita, sube `VERSION` en `sw.js` y vuelve a subir los archivos. Los dispositivos instalados se actualizarán la próxima vez que abran la app con internet.
