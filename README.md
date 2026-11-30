<div align="center">

<a href="https://flako-dev.vercel.app/">
  <img src="assets/header.svg" alt="Samuel «Flako» Fuentes · Full-Stack Engineer · IA · Ciberseguridad" width="100%"/>
</a>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2600&pause=900&color=2DD4BF&center=true&vCenter=true&width=720&height=28&lines=construyo+plataformas+completas%3A+del+modelo+de+datos+a+la+UI;seguridad+de+serie%3A+SSO%2C+MFA%2C+RBAC%2C+RLS+y+auditor%C3%ADa;IA+aplicada%3A+visi%C3%B3n+por+computador%2C+agentes+y+RAG;11+proyectos+propios%2C+KAIR0S+ya+en+producci%C3%B3n" alt="Typing SVG"/>

<br/>

[![Portfolio](https://img.shields.io/badge/portfolio-flako--dev.vercel.app-2dd4bf?style=for-the-badge&labelColor=06060a&logo=vercel&logoColor=2dd4bf)](https://flako-dev.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/linkedin-notsaam-8b5cf6?style=for-the-badge&labelColor=06060a&logo=linkedin&logoColor=8b5cf6)](https://www.linkedin.com/in/notsaam)
[![Email](https://img.shields.io/badge/email-samufuentesp-2dd4bf?style=for-the-badge&labelColor=06060a&logo=gmail&logoColor=2dd4bf)](mailto:samufuentesp@gmail.com)

</div>

<br/>

<img src="assets/sec-proyectos.svg" alt="01 · Proyectos" width="100%"/>

<!-- ─────────────── KAIR0S ─────────────── -->

<a href="https://kair0s.es/r/web">
  <img src="https://raw.githubusercontent.com/NotSaam/kair0s-showcase/main/assets/marca/banner-kair0s.png" alt="KAIR0S" width="100%"/>
</a>

### ⚽ KAIR0S &nbsp;·&nbsp; <sub>`SaaS · deporte` &nbsp; 🟢 en producción</sub>

**Clubes que gestionan carga, lesiones y vídeo en hojas de cálculo sueltas → un solo panel, del GPS al clip del partido.**

Los jugadores responden RPE y wellness desde el móvil, el staff importa el GPS (Catapult / STATSports) y KAIR0S calcula sola la carga semanal y el ACWR. Partidos etiquetados con seis teclas, mapa de tiros y clips cortados con FFmpeg. Cada club solo ve sus datos: el aislamiento lo hace Row-Level Security en Postgres, no la interfaz.

<table>
  <tr>
    <td width="33%"><img src="https://raw.githubusercontent.com/NotSaam/kair0s-showcase/main/assets/app/carga-semanal-acwr.webp" alt="Carga semanal y ACWR"/></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/NotSaam/kair0s-showcase/main/assets/app/video-sala-etiquetado.webp" alt="Sala de vídeo y etiquetado"/></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/NotSaam/kair0s-showcase/main/assets/app/staff-disponibilidad-lesiones.webp" alt="Disponibilidad y lesiones"/></td>
  </tr>
</table>

![Next.js](https://img.shields.io/badge/Next.js_16-06060a?style=flat-square&logo=nextdotjs)
![Supabase](https://img.shields.io/badge/Supabase-06060a?style=flat-square&logo=supabase)
![PostgreSQL](https://img.shields.io/badge/Postgres_·_RLS-06060a?style=flat-square&logo=postgresql)
![FastAPI](https://img.shields.io/badge/FastAPI-06060a?style=flat-square&logo=fastapi)
![FFmpeg](https://img.shields.io/badge/FFmpeg-06060a?style=flat-square&logo=ffmpeg)
![PWA](https://img.shields.io/badge/PWA-06060a?style=flat-square&logo=pwa)
![Blender](https://img.shields.io/badge/Blender-06060a?style=flat-square&logo=blender)

**[→ kair0s.es](https://kair0s.es/r/web)** &nbsp;·&nbsp; **[escaparate](https://github.com/NotSaam/kair0s-showcase)** &nbsp;·&nbsp; 611 commits · +4.800 tests

<br/>

<!-- ─────────────── KRIT0S ─────────────── -->

### 🛡️ KRIT0S &nbsp;·&nbsp; <sub>`ciberseguridad · reporting de pentest` &nbsp; 🔵 MVP v1</sub>

**Informes de pentest en Word y CVSS calculado a mano → del hallazgo al veredicto en una sola plataforma.**

<table>
  <tr>
    <td width="50%"><img src="assets/projects/krit0s-dashboard.png" alt="KRIT0S · panel con riesgo abierto por severidad"/></td>
    <td width="50%"><img src="assets/projects/krit0s-cvss.png" alt="KRIT0S · calculadora CVSS 3.1"/></td>
  </tr>
</table>

Proyectos con alcance y equipo, hallazgos puntuados con CVSS 3.1 que **el servidor recalcula siempre**, plantillas OWASP / AD / cloud y un PDF generado en una cola Redis como versión inmutable con huella SHA-256. Tres roles con Policies (admin, pentester y cliente con portal de solo lectura) y auditoría append-only. 60 tests Pest y CI sobre PostgreSQL real.

![Laravel](https://img.shields.io/badge/Laravel_12-06060a?style=flat-square&logo=laravel)
![Vue](https://img.shields.io/badge/Vue_3_·_Inertia-06060a?style=flat-square&logo=vuedotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-06060a?style=flat-square&logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-06060a?style=flat-square&logo=postgresql)
![Redis](https://img.shields.io/badge/Redis_queues-06060a?style=flat-square&logo=redis)
![Docker](https://img.shields.io/badge/Docker-06060a?style=flat-square&logo=docker)

**[→ krit0s.vercel.app](https://krit0s.vercel.app)** &nbsp;·&nbsp; **[código](https://github.com/NotSaam/KRIT0S)**

<br/>

<!-- ─────────────── SYNERG0S ─────────────── -->

### 🤖 SYNERG0S &nbsp;·&nbsp; <sub>`app web · agentes de IA` &nbsp; 🟢 en vivo</sub>

**Pedirle código a una IA y cruzar los dedos → tres agentes que se reparten la petición y no paran hasta que las pruebas pasan.**

<table>
  <tr>
    <td width="50%" valign="top"><a href="https://synerg0s.vercel.app"><img src="assets/projects/synerg0s.png" alt="SYNERG0S · petición completada con 2 de 2 tareas aprobadas"/></a></td>
    <td width="50%" valign="top"><a href="https://synerg0s.vercel.app"><img src="assets/projects/synerg0s-agentes.png" alt="SYNERG0S · Orquestador, Develop y Testing"/></a></td>
  </tr>
</table>

El **Orquestador** divide la petición en tareas con criterios de aceptación, **Develop** escribe los archivos de la web y **Testing** ejecuta las pruebas y le devuelve cada fallo con su detalle. Testing no opina: sus tests son datos que corre un banco de pruebas determinista con un parser de HTML real, más una suite base y la regresión de lo ya aprobado. El equipo es una máquina de estados en Postgres con cerrojo atómico y turnos idempotentes: cierras la pestaña y la ejecución sigue donde estaba. Los mismos tres agentes existen como `.md` para programar el repo con Claude Code.

![Next.js](https://img.shields.io/badge/Next.js_16-06060a?style=flat-square&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-06060a?style=flat-square&logo=typescript)
![AI SDK](https://img.shields.io/badge/AI_SDK-06060a?style=flat-square&logo=vercel)
![Supabase](https://img.shields.io/badge/Supabase_·_Postgres-06060a?style=flat-square&logo=supabase)
![Drizzle](https://img.shields.io/badge/Drizzle-06060a?style=flat-square&logo=drizzle)
![Zod](https://img.shields.io/badge/Zod-06060a?style=flat-square&logo=zod)
![Tailwind](https://img.shields.io/badge/Tailwind_4-06060a?style=flat-square&logo=tailwindcss)

**[→ synerg0s.vercel.app](https://synerg0s.vercel.app)** &nbsp;·&nbsp; **[código](https://github.com/NotSaam/SYNERG0S)**

<br/>

<!-- ─────────────── SYNK0S · PHAR0S ─────────────── -->

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://synk0s.onrender.com"><img src="https://raw.githubusercontent.com/NotSaam/SYNK0S/main/docs/board.png" alt="SYNK0S"/></a>
      <h3>⚡ SYNK0S</h3>
      <sub><code>app web · tiempo real</code> &nbsp; 🟢 demo en vivo</sub>
      <p><b>Tableros que hay que recargar → un kanban donde cada cambio llega al resto en milisegundos.</b></p>
      <p>Sin registro: compartes el enlace y trabajáis a la vez con cursores en vivo y presencia. UI optimista, ordenación fraccional y un servidor Socket.IO que valida cada operación con Zod, aísla tableros y limita peticiones.</p>
      <p><code>Next.js 15</code> <code>Socket.IO</code> <code>Drizzle</code> <code>Zod</code> <code>dnd-kit</code></p>
      <p><a href="https://synk0s.onrender.com"><b>→ demo</b></a> · <a href="https://github.com/NotSaam/SYNK0S"><b>código</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/NotSaam/FLK0S-Ecosystem"><img src="https://raw.githubusercontent.com/NotSaam/FLK0S-Ecosystem/main/screenshots/hub-overview.png" alt="PHAR0S"/></a>
      <h3>🛰️ PHAR0S</h3>
      <sub><code>ciberseguridad · SOC</code> &nbsp; 🟣 RC v1.0</sub>
      <p><b>Cinco herramientas de seguridad inconexas → un ecosistema con SSO, IA y observabilidad de extremo a extremo.</b></p>
      <p>Blue Team con detección como código y MITRE ATT&amp;CK, Red Team con agentes de IA, copiloto con RAG y reporting. Seis servicios bajo un único SSO con MFA y RBAC.</p>
      <p><code>Next.js 14</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>OpenTelemetry</code></p>
      <p><a href="https://github.com/NotSaam/FLK0S-Ecosystem"><b>→ código y capturas</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/projects/ment0r-demo.png" alt="MENT0R"/>
      <h3>📅 MENT0R</h3>
      <sub><code>app web · reserva de clases</code> &nbsp; 🔵 MVP</sub>
      <p><b>Cuadrar horarios profe–familia por chat → reservas con disponibilidad real y confirmación al instante.</b></p>
      <p>Asistente paso a paso con asignatura, franja y modalidad; el profesor acepta desde su panel y cada paso llega por email. Transacciones contra dobles reservas.</p>
      <p><code>Next.js 16</code> <code>Prisma</code> <code>Auth.js</code> <code>Zod</code></p>
      <p><a href="https://flako-dev.vercel.app/#proyectos"><b>→ demo interactiva</b></a> · <a href="https://github.com/NotSaam/ment0r-showcase"><b>escaparate</b></a></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/projects/flak0s-demo.png" alt="Flak0S"/>
      <h3>🖥️ Flak0S</h3>
      <sub><code>sistema operativo · el proyecto soñado</code> &nbsp; 🟠 en desarrollo</sub>
      <p><b>Ningún sistema operativo está hecho a mi medida → construir el mío.</b></p>
      <p>Escritorio FLK sobre Wayland, servicios en Rust (broker D-Bus con Polkit, actualizaciones con snapshots Btrfs y rollback) y apps propias. Fluido desde 4 GB de RAM.</p>
      <p><code>Rust</code> <code>Wayland</code> <code>Btrfs</code> <code>Tauri</code></p>
      <p><code>▰▰▰▱▱▱▱</code> hito 2 de 7 · escritorio</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/NotSaam/grafik0s-showcase"><img src="https://raw.githubusercontent.com/NotSaam/grafik0s-showcase/main/assets/app/panel-1440.png" alt="GRAFIK0S"/></a>
      <h3>📈 GRAFIK0S</h3>
      <sub><code>trading automático · MT5</code> &nbsp; 🟠 en pruebas en demo</sub>
      <p><b>Perder una cuenta de fondeo por saltarte una norma → un bot que las respeta todas, cuenta a cuenta.</b></p>
      <p>Un proceso y una terminal MetaTrader 5 por cuenta, gestor de riesgo con las normas de cada firma y fase, bloqueo por noticias de alto impacto y backtest que simula si habrías aprobado el examen.</p>
      <p><code>Python</code> <code>MetaTrader 5</code> <code>FastAPI</code> <code>HTMX</code> <code>SQLite</code></p>
      <p><a href="https://github.com/NotSaam/grafik0s-showcase"><b>→ escaparate</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://pont0s.vercel.app"><img src="assets/projects/pont0s.png" alt="PONT0S"/></a>
      <h3>🌊 PONT0S</h3>
      <sub><code>web · open source</code> &nbsp; 🟢 en vivo</sub>
      <p><b>Mirar cinco webs antes de ir a la playa → la costa de Galicia en directo en una sola.</b></p>
      <p>38 cámaras en 32 puntos de Ribadeo a A Guarda, con tiempo, olas, marea y temperatura del agua de cada sitio. En español y gallego, sin cookies ni servidor.</p>
      <p><code>Astro</code> <code>Open-Meteo</code> <code>MeteoGalicia</code></p>
      <p><a href="https://pont0s.vercel.app"><b>→ web</b></a> · <a href="https://github.com/NotSaam/PONT0S"><b>código</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/NotSaam/kyb0s-showcase"><img src="https://raw.githubusercontent.com/NotSaam/kyb0s-showcase/main/assets/app/fair-dice-1440.png" alt="KYB0S"/></a>
      <h3>🎲 KYB0S</h3>
      <sub><code>casino social · provably fair</code> &nbsp; 🟠 en desarrollo</sub>
      <p><b>«Fíate de la casa» → cada tirada se puede comprobar con matemáticas públicas.</b></p>
      <p>Doce juegos (Crash multijugador, Dice, Mines, Plinko, Ruleta…) con fichas que no valen nada. El servidor publica el hash de su semilla antes de apostar y el verificador recalcula el resultado en tu navegador. Libro de doble partida, juego responsable y arte 3D propio en Blender.</p>
      <p><code>Next.js</code> <code>PostgreSQL 17</code> <code>Redis</code> <code>WebSocket</code> <code>Playwright</code></p>
      <p><a href="https://github.com/NotSaam/kyb0s-showcase"><b>→ escaparate</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/NotSaam/mcp-sql-guard"><img src="assets/projects/mcp-sql-guard.svg" alt="mcp-sql-guard"/></a>
      <h3>🔌 mcp-sql-guard</h3>
      <sub><code>servidor MCP · seguridad de datos</code> &nbsp; 🟢 open source</sub>
      <p><b>Darle a un agente de IA la base de datos entera → solo lectura, y cada token ve solo sus tablas, filas y columnas.</b></p>
      <p>La base real se adjunta en solo lectura bajo un esquema de nombre aleatorio, cada rol lee vistas filtradas y un authorizer de SQLite revisa cada operación del plan. Límites por consulta, auditoría JSON de cada llamada y 34 tests de intentos de saltarse el filtro.</p>
      <p><code>Python 3.12</code> <code>MCP</code> <code>SQLite</code> <code>uv</code> <code>pytest</code></p>
      <p><a href="https://github.com/NotSaam/mcp-sql-guard"><b>→ código</b></a></p>
    </td>
  </tr>
</table>

<div align="center">

**[Todos los proyectos con sus demos interactivas → flako-dev.vercel.app](https://flako-dev.vercel.app/)**

</div>

<br/>

<img src="assets/sec-stack.svg" alt="02 · Stack" width="100%"/>

<div align="center">
  <br/>
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,vue,tailwind,vite,python,fastapi,pytorch,laravel,php,rust&perline=12&theme=dark" alt="Lenguajes y frameworks"/>
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=postgres,supabase,redis,prisma,docker,linux,githubactions,grafana,vercel,blender,tauri,git&perline=12&theme=dark" alt="Datos, infraestructura y herramientas"/>
  <br/><br/>
</div>

<img src="assets/sec-enfoque.svg" alt="03 · Enfoque" width="100%"/>

<table>
  <tr>
    <td width="25%" valign="top"><b>🔐 Seguridad de serie</b><br/><sub>SSO, MFA, RBAC, RLS en base de datos y auditoría append-only desde el primer commit.</sub></td>
    <td width="25%" valign="top"><b>🤖 IA aplicada</b><br/><sub>Visión por computador, agentes y RAG metidos en productos reales, no en demos sueltas.</sub></td>
    <td width="25%" valign="top"><b>🏗️ Full-stack</b><br/><sub>Del modelo de datos a la UI. El servidor decide; el cliente solo muestra.</sub></td>
    <td width="25%" valign="top"><b>📦 DevOps</b><br/><sub>Docker, CI con bases de datos reales, colas y despliegues reproducibles.</sub></td>
  </tr>
</table>

<br/>

<div align="center">

<sub><code>flako@dev:~$</code> disponible para oportunidades y colaboración técnica · <a href="mailto:samufuentesp@gmail.com">samufuentesp@gmail.com</a></sub>

</div>
