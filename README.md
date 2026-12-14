[index.html](https://github.com/user-attachments/files/36301536/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mapa Conceptual: Identidad Real vs. Identidad Digital</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #0b1120;
      color: #f8fafc;
      overflow-x: hidden;
    }

    /* Fondo tipo lienzo técnico */
    .canvas-grid {
      background-color: #0f172a;
      background-image:
        radial-gradient(circle at 1px 1px, rgba(148, 163, 184, 0.14) 1px, transparent 0);
      background-size: 24px 24px;
    }

    /* Estilo de nodos del mapa conceptual */
    .concept-node {
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }
    .concept-node:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 28px -6px rgba(0, 0, 0, 0.55);
    }

    /* Etiquetas de palabras enlace (proposiciones conceptuales) */
    .link-phrase {
      background: #1e293b;
      border: 1px solid #334155;
      color: #93c5fd;
      font-size: 0.72rem;
      font-weight: 600;
      letter-spacing: 0.02em;
      padding: 0.2rem 0.65rem;
      border-radius: 9999px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.35);
      white-space: nowrap;
      z-index: 20;
    }

    /* Contenedor adaptativo para móviles */
    #scale-outer {
      width: 100%;
      overflow: hidden;
      display: flex;
      justify-content: center;
    }

    #map-wrapper {
      transform-origin: top center;
      flex-shrink: 0;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Barra superior de herramientas -->
  <header class="sticky top-0 z-50 bg-slate-950/90 backdrop-blur border-b border-slate-800 px-3 sm:px-4 py-2.5 sm:py-3">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2 sm:gap-3">
      <div class="flex items-center gap-2.5 sm:gap-3">
        <div class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-gradient-to-br from-cyan-500 to-blue-600 flex items-center justify-center font-extrabold text-white text-xs sm:text-base shadow-lg shadow-cyan-500/20">
          MC
        </div>
        <div>
          <h1 class="text-xs sm:text-base font-bold text-white leading-tight">
            Taller: Identidad Real vs. Identidad Digital
          </h1>
          <p class="text-[11px] sm:text-xs text-slate-400">
            Evidencia 04 · Mapa Conceptual Completo (11 ejes temáticos)
          </p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
        <button onclick="filterCategory('all')" data-filter="all"
          class="filter-btn px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-cyan-600 text-white transition cursor-pointer">
          Todo el mapa
        </button>
        <button onclick="filterCategory('identidad')" data-filter="identidad"
          class="filter-btn px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700 transition cursor-pointer">
          Identidades
        </button>
        <button onclick="filterCategory('huella')" data-filter="huella"
          class="filter-btn px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700 transition cursor-pointer">
          Huella y Metadatos
        </button>
        <button onclick="filterCategory('reputacion')" data-filter="reputacion"
          class="filter-btn px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700 transition cursor-pointer">
          Reputación y Ética
        </button>
      </div>
    </div>
  </header>

  <!-- Contenedor principal del Mapa Conceptual -->
  <main class="flex-1 p-2 sm:p-6">
    <div id="scale-outer">
      <div id="map-wrapper" class="relative w-[1120px] xl:w-full xl:max-w-[1380px] mx-auto canvas-grid rounded-3xl border border-slate-800 p-6 sm:p-10 shadow-2xl">
        
        <!-- Capa SVG dinámica para líneas conectoras y flechas -->
        <svg id="connectors-svg" class="absolute inset-0 w-full h-full pointer-events-none z-10"></svg>

        <!-- NIVEL 1: CONCEPTO CENTRAL -->
        <div class="relative z-20 flex justify-center mb-12">
          <div id="node-root"
            class="concept-node bg-gradient-to-r from-cyan-600 via-blue-600 to-indigo-600 border-2 border-cyan-300/60 rounded-2xl px-8 py-4 text-center shadow-xl shadow-blue-950/60 max-w-xl">
            <span class="inline-block text-[11px] uppercase tracking-widest font-bold text-cyan-100 bg-white/10 px-2.5 py-0.5 rounded-full mb-1">
              Concepto Nuclear
            </span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-white tracking-tight">
              LA IDENTIDAD HUMANA EN LA ERA DIGITAL
            </h2>
            <p class="text-xs text-blue-100 mt-1">
              Articulación entre la existencia física/social y la proyección tecnológica en red
            </p>
          </div>
        </div>

        <!-- Palabras enlace Nivel 1 -> Nivel 2 -->
        <div class="relative z-20 grid grid-cols-2 gap-8 mb-4 px-16">
          <div class="flex justify-center">
            <span id="label-root-real" class="link-phrase">se manifiesta físicamente como</span>
          </div>
          <div class="flex justify-center">
            <span id="label-root-digital" class="link-phrase">se proyecta en internet como</span>
          </div>
        </div>

        <!-- NIVEL 2: IDENTIDAD REAL VS IDENTIDAD DIGITAL -->
        <div class="relative z-20 grid grid-cols-2 gap-8 mb-12">
          
          <!-- Nodo 1: Identidad Real -->
          <div id="node-real" data-cat="identidad"
            class="concept-node bg-slate-900/95 border-2 border-emerald-500/70 rounded-2xl p-5 shadow-lg">
            <div class="flex items-center justify-between gap-2 mb-2">
              <span class="text-xs font-bold uppercase tracking-wider text-emerald-400">01 · Identidad Real</span>
              <span class="text-[11px] px-2 py-0.5 rounded-md bg-emerald-500/15 text-emerald-300 font-medium">Plano Físico y Social</span>
            </div>
            <p class="text-xs text-slate-300 leading-relaxed mb-3">
              Construcción integral del individuo abordada desde dos dimensiones fundamentales:
            </p>
            <div class="grid grid-cols-2 gap-2.5 text-xs">
              <div class="bg-slate-800/80 border border-slate-700/80 rounded-xl p-2.5">
                <strong class="text-emerald-300 block mb-0.5">Psicología y Sociología</strong>
                <span class="text-slate-300">Autoconcepto, personalidad, valores y construcción social mediante interacción cotidiana.</span>
              </div>
              <div class="bg-slate-800/80 border border-slate-700/80 rounded-xl p-2.5">
                <strong class="text-emerald-300 block mb-0.5">Atributos Verificables</strong>
                <span class="text-slate-300">Nombre legal, documento de identidad, biografía comprobable y presencia física directa.</span>
              </div>
            </div>
          </div>

          <!-- Nodo 2: Identidad Digital -->
          <div id="node-digital" data-cat="identidad"
            class="concept-node bg-slate-900/95 border-2 border-cyan-500/70 rounded-2xl p-5 shadow-lg">
            <div class="flex items-center justify-between gap-2 mb-2">
              <span class="text-xs font-bold uppercase tracking-wider text-cyan-400">02 · Identidad Digital</span>
              <span class="text-[11px] px-2 py-0.5 rounded-md bg-cyan-500/15 text-cyan-300 font-medium">Plano Virtual y Algorítmico</span>
            </div>
            <p class="text-xs text-slate-300 leading-relaxed mb-3">
              Representación en línea construida a partir de perfiles, datos, publicaciones e interacciones:
            </p>
            <div class="grid grid-cols-2 gap-2.5 text-xs">
              <div class="bg-slate-800/80 border border-slate-700/80 rounded-xl p-2.5">
                <strong class="text-cyan-300 block mb-0.5">Identidad Declarada</strong>
                <span class="text-slate-300">Lo que el usuario expresa voluntariamente: biografía, fotos, opiniones, código y aportes.</span>
              </div>
              <div class="bg-slate-800/80 border border-slate-700/80 rounded-xl p-2.5">
                <strong class="text-cyan-300 block mb-0.5">Identidad Inferida</strong>
                <span class="text-slate-300">Lo que otros y los algoritmos deducen según clics, hábitos, búsquedas y conexiones.</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Palabra enlace hacia Tensiones y Criterios -->
        <div class="relative z-20 flex justify-center mb-4">
          <span id="label-tension" class="link-phrase">generan relaciones, tensiones y contrastes mediante</span>
        </div>

        <!-- NIVEL 3: RELACIÓN, TENSIONES Y CRITERIOS DE COMPARACIÓN -->
        <div class="relative z-20 flex justify-center mb-12">
          <div id="node-tensiones" data-cat="identidad"
            class="concept-node bg-slate-900/95 border-2 border-amber-500/70 rounded-2xl p-5 shadow-lg w-full max-w-5xl">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
              <span class="text-xs font-bold uppercase tracking-wider text-amber-400">
                03 y 04 · Tensiones y Criterios de Comparación
              </span>
              <span class="text-[11px] px-2.5 py-0.5 rounded-md bg-amber-500/15 text-amber-300 font-medium">
                Proyección parcial y mediada
              </span>
            </div>

            <div class="grid grid-cols-12 gap-4 items-stretch text-xs">
              <!-- Dinámicas de tensión -->
              <div class="col-span-5 bg-slate-800/80 border border-slate-700/80 rounded-xl p-3.5 flex flex-col justify-between">
                <strong class="text-amber-300 text-xs uppercase tracking-wide mb-2 block">Dinámicas de Tensión</strong>
                <ul class="space-y-1.5 text-slate-300">
                  <li><strong class="text-white">• Selección:</strong> Mostramos solo una parte elegida (logros o recortes).</li>
                  <li><strong class="text-white">• Amplificación:</strong> Terceros y algoritmos difunden e interpretan los datos.</li>
                  <li><strong class="text-white">• Brecha identitaria:</strong> Desalineación entre lo que somos y lo proyectado.</li>
                </ul>
              </div>

              <!-- 5 Criterios de comparación -->
              <div class="col-span-7 bg-slate-800/80 border border-slate-700/80 rounded-xl p-3.5">
                <strong class="text-amber-300 text-xs uppercase tracking-wide mb-2 block">5 Criterios Comparativos (Real vs. Digital)</strong>
                <div class="grid grid-cols-5 gap-2 text-center">
                  <div class="bg-slate-900/90 border border-slate-700 rounded-lg p-2">
                    <div class="font-bold text-amber-300 mb-1">Control</div>
                    <p class="text-[11px] text-slate-300">Directo en persona vs. limitado en red.</p>
                  </div>
                  <div class="bg-slate-900/90 border border-slate-700 rounded-lg p-2">
                    <div class="font-bold text-amber-300 mb-1">Permanencia</div>
                    <p class="text-[11px] text-slate-300">Efímera vs. persistente en servidores.</p>
                  </div>
                  <div class="bg-slate-900/90 border border-slate-700 rounded-lg p-2">
                    <div class="font-bold text-amber-300 mb-1">Verificación</div>
                    <p class="text-[11px] text-slate-300">Física/legal vs. suplantable o técnica.</p>
                  </div>
                  <div class="bg-slate-900/90 border border-slate-700 rounded-lg p-2">
                    <div class="font-bold text-amber-300 mb-1">Alcance</div>
                    <p class="text-[11px] text-slate-300">Local y cercano vs. global e inmediato.</p>
                  </div>
                  <div class="bg-slate-900/90 border border-slate-700 rounded-lg p-2">
                    <div class="font-bold text-amber-300 mb-1">Contexto</div>
                    <p class="text-[11px] text-slate-300">Audiencias separadas vs. colapso de contextos.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Palabra enlace hacia Huella y Metadatos -->
        <div class="relative z-20 flex justify-center mb-4">
          <span id="label-huella" class="link-phrase">toda actividad en línea deja un rastro acumulativo llamado</span>
        </div>

        <!-- NIVEL 4: HUELLA DIGITAL, TIPOS Y METADATOS -->
        <div class="relative z-20 grid grid-cols-3 gap-6 mb-12">
          
          <!-- Nodo 5: Huella Digital -->
          <div id="node-huella-def" data-cat="huella"
            class="concept-node bg-slate-900/95 border-2 border-violet-500/70 rounded-2xl p-4 shadow-lg">
            <span class="text-xs font-bold uppercase tracking-wider text-violet-400 block mb-1.5">
              05 · Huella Digital
            </span>
            <p class="text-xs text-slate-300 leading-relaxed mb-2.5">
              Rastro de datos generado al navegar o interactuar en servicios digitales.
            </p>
            <div class="space-y-1.5 text-xs bg-slate-800/80 border border-slate-700 rounded-xl p-3">
              <div><strong class="text-violet-300">• Acumulativa:</strong> Cada acción suma registros sin borrar los previos.</div>
              <div><strong class="text-violet-300">• Persistente:</strong> Permanece almacenada en bases de datos y cachés.</div>
              <div><strong class="text-violet-300">• Impacto:</strong> Es la base sobre la que se evalúa la reputación.</div>
            </div>
          </div>

          <!-- Nodo 6: Tipos de Huella -->
          <div id="node-huella-tipos" data-cat="huella"
            class="concept-node bg-slate-900/95 border-2 border-purple-500/70 rounded-2xl p-4 shadow-lg">
            <span class="text-xs font-bold uppercase tracking-wider text-purple-400 block mb-1.5">
              06 · Tipos de Huella Digital
            </span>
            <div class="space-y-2.5 text-xs">
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-3">
                <strong class="text-purple-300 block mb-0.5">Huella Activa (Consciente)</strong>
                <span class="text-slate-300">Datos entregados voluntariamente: publicaciones, comentarios, repositorios en GitHub, videos y formularios.</span>
              </div>
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-3">
                <strong class="text-purple-300 block mb-0.5">Huella Pasiva (Automática)</strong>
                <span class="text-slate-300">Datos capturados sin acción directa: dirección IP, cookies, geolocalización, historial y métricas de navegación.</span>
              </div>
            </div>
          </div>

          <!-- Nodo 7: Metadatos -->
          <div id="node-metadatos" data-cat="huella"
            class="concept-node bg-slate-900/95 border-2 border-fuchsia-500/70 rounded-2xl p-4 shadow-lg">
            <span class="text-xs font-bold uppercase tracking-wider text-fuchsia-400 block mb-1.5">
              07 · Metadatos y Datos Ocultos
            </span>
            <p class="text-xs text-slate-300 leading-relaxed mb-2.5">
              Información técnica incrustada automáticamente dentro de archivos (ej. datos <strong class="text-fuchsia-300">EXIF</strong> en fotos).
            </p>
            <div class="space-y-1.5 text-xs bg-slate-800/80 border border-slate-700 rounded-xl p-3">
              <div><strong class="text-fuchsia-300">• Contenido oculto:</strong> Coordenadas GPS, fecha, hora, dispositivo y autor.</div>
              <div><strong class="text-fuchsia-300">• Consulta:</strong> Visibles desde propiedades del archivo o lectores EXIF.</div>
              <div><strong class="text-fuchsia-300">• Riesgo:</strong> Exponer ubicación privada o rutinas al compartir sin limpiar.</div>
            </div>
          </div>
        </div>

        <!-- Palabra enlace hacia Reputación Digital -->
        <div class="relative z-20 flex justify-center mb-4">
          <span id="label-reputacion" class="link-phrase">el conjunto de esta huella construye la</span>
        </div>

        <!-- NIVEL 5: REPUTACIÓN DIGITAL Y FUTURO PROFESIONAL -->
        <div class="relative z-20 grid grid-cols-12 gap-6 mb-12">
          
          <!-- Nodo 8: Reputación Digital -->
          <div id="node-reputacion" data-cat="reputacion"
            class="col-span-7 concept-node bg-slate-900/95 border-2 border-sky-500/70 rounded-2xl p-5 shadow-lg">
            <div class="flex items-center justify-between gap-2 mb-2">
              <span class="text-xs font-bold uppercase tracking-wider text-sky-400">08 · Reputación Digital</span>
              <span class="text-[11px] px-2 py-0.5 rounded-md bg-sky-500/15 text-sky-300 font-medium">Valoración y Confianza</span>
            </div>
            <p class="text-xs text-slate-300 mb-3">
              Prestigio o juicio que otros forman sobre una persona a partir de su presencia en internet.
            </p>
            <div class="grid grid-cols-2 gap-3 text-xs">
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-3">
                <strong class="text-sky-300 block mb-1">5 Características Clave</strong>
                <ul class="text-slate-300 space-y-0.5">
                  <li>• <strong>Social:</strong> Co-construida con terceros.</li>
                  <li>• <strong>Acumulativa</strong> y <strong>Persistente</strong>.</li>
                  <li>• <strong>Contextual:</strong> Depende de quien evalúa.</li>
                  <li>• <strong>Recuperable:</strong> Puede mejorarse con acción.</li>
                </ul>
              </div>
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-3">
                <strong class="text-sky-300 block mb-1">Elementos que la Conforman</strong>
                <ul class="text-slate-300 space-y-0.5">
                  <li>• Publicaciones propias y menciones ajenas.</li>
                  <li>• Resultados en buscadores y reseñas.</li>
                  <li>• Participación en comunidades y foros.</li>
                  <li>• Perfiles académicos y profesionales.</li>
                </ul>
              </div>
            </div>
          </div>

          <!-- Nodo 9: Futuro Profesional -->
          <div id="node-profesional" data-cat="reputacion"
            class="col-span-5 concept-node bg-slate-900/95 border-2 border-blue-500/70 rounded-2xl p-5 shadow-lg">
            <div class="flex items-center justify-between gap-2 mb-2">
              <span class="text-xs font-bold uppercase tracking-wider text-blue-400">09 · Futuro Profesional</span>
              <span class="text-[11px] px-2 py-0.5 rounded-md bg-blue-500/15 text-blue-300 font-medium">Empleabilidad</span>
            </div>
            <p class="text-xs text-slate-300 mb-3">
              Impacto directo en procesos de selección laboral, becas y evaluaciones crediticias o académicas.
            </p>
            <div class="space-y-2 text-xs bg-slate-800/80 border border-slate-700 rounded-xl p-3">
              <div><strong class="text-blue-300">• Revisión de perfiles:</strong> Empresas analizan redes para validar habilidades y ética.</div>
              <div><strong class="text-blue-300">• Marca personal positiva:</strong> Portafolios en GitHub, LinkedIn y comunidades técnicas demuestran competencia real.</div>
            </div>
          </div>
        </div>

        <!-- Palabras enlace Nivel 5 -> Nivel 6 -->
        <div class="relative z-20 grid grid-cols-2 gap-8 mb-4 px-16">
          <div class="flex justify-center">
            <span id="label-gestion" class="link-phrase">se fortalece y protege mediante</span>
          </div>
          <div class="flex justify-center">
            <span id="label-etica" class="link-phrase">se regula y equilibra a través de</span>
          </div>
        </div>

        <!-- NIVEL 6: GESTIÓN DE REPUTACIÓN Y DERECHO AL OLVIDO / ÉTICA -->
        <div class="relative z-20 grid grid-cols-2 gap-8">
          
          <!-- Nodo 10: Gestión de la Reputación -->
          <div id="node-gestion" data-cat="reputacion"
            class="concept-node bg-slate-900/95 border-2 border-teal-500/70 rounded-2xl p-5 shadow-lg">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-400 block mb-2.5">
              10 · Gestión de la Reputación Digital
            </span>
            <div class="grid grid-cols-2 gap-2.5 text-xs">
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2.5">
                <strong class="text-teal-300 block mb-0.5">1. Auditoría de Identidad</strong>
                <span class="text-slate-300">Búsqueda periódica del nombre propio y revisión de resultados públicos.</span>
              </div>
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2.5">
                <strong class="text-teal-300 block mb-0.5">2. Limpieza y Protección</strong>
                <span class="text-slate-300">Depurar contenido antiguo, ajustar privacidad, limpiar metadatos y activar 2FA.</span>
              </div>
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2.5">
                <strong class="text-teal-300 block mb-0.5">3. Construcción Positiva</strong>
                <span class="text-slate-300">Compartir proyectos, documentación clara y aportes de valor constante.</span>
              </div>
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2.5">
                <strong class="text-teal-300 block mb-0.5">4. Protocolo de Crisis</strong>
                <span class="text-slate-300">Respuesta rápida ante suplantación o errores, reporte y monitoreo continuo.</span>
              </div>
            </div>
          </div>

          <!-- Nodo 11: Derecho al Olvido, Protección y Ética -->
          <div id="node-etica" data-cat="reputacion"
            class="concept-node bg-slate-900/95 border-2 border-rose-500/70 rounded-2xl p-5 shadow-lg">
            <span class="text-xs font-bold uppercase tracking-wider text-rose-400 block mb-2.5">
              11 · Derecho al Olvido, Protección de Datos y Ética
            </span>
            <div class="space-y-2.5 text-xs">
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2.5">
                <strong class="text-rose-300 block mb-0.5">Derecho al Olvido y Privacidad</strong>
                <span class="text-slate-300">Facultad de solicitar la supresión o desindexación de datos personales obsoletos, inexactos o perjudiciales.</span>
              </div>
              <div class="grid grid-cols-3 gap-2">
                <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2">
                  <strong class="text-rose-300 block">Usuario</strong>
                  <span class="text-[11px] text-slate-300">Autocuidado y respeto a datos de terceros.</span>
                </div>
                <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2">
                  <strong class="text-rose-300 block">Plataformas</strong>
                  <span class="text-[11px] text-slate-300">Seguridad, control y transparencia algorítmica.</span>
                </div>
                <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2">
                  <strong class="text-rose-300 block">Estado</strong>
                  <span class="text-[11px] text-slate-300">Leyes de protección y tutela de derechos.</span>
                </div>
              </div>
              <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-2.5">
                <strong class="text-rose-300">Dilemas éticos:</strong>
                <span class="text-slate-300">Tensión entre libertad de expresión vs. privacidad, perfilado comercial sin consentimiento pleno y memoria perpetua de errores pasados.</span>
              </div>
            </div>
          </div>

        </div>
      </div>
    </div>
  </main>

  <script>
    /**
     * Ajusta automáticamente la escala del mapa en pantallas pequeñas (móviles/tablets)
     * sin alterar la vista de escritorio (PC).
     */
    function fitMapToViewport() {
      const outer = document.getElementById('scale-outer');
      const wrapper = document.getElementById('map-wrapper');
      if (!outer || !wrapper) return;

      wrapper.style.transform = 'none';
      outer.style.height = 'auto';

      const availableWidth = outer.clientWidth;
      const baseWidth = 1120;

      if (availableWidth < baseWidth) {
        const scale = availableWidth / baseWidth;
        wrapper.style.transform = `scale(${scale})`;
        outer.style.height = `${wrapper.offsetHeight * scale}px`;
      } else {
        wrapper.style.transform = 'none';
        outer.style.height = 'auto';
      }
    }

    /**
     * Dibuja las líneas conectoras SVG entre los nodos del mapa conceptual
     * usando coordenadas internas sin verse afectado por el escalado CSS.
     */
    function drawConnectors() {
      const wrapper = document.getElementById('map-wrapper');
      const svg = document.getElementById('connectors-svg');
      if (!wrapper || !svg) return;

      const wrapWidth = wrapper.offsetWidth;
      const wrapHeight = wrapper.offsetHeight;

      svg.setAttribute('viewBox', `0 0 ${wrapWidth} ${wrapHeight}`);
      svg.innerHTML = `
        <defs>
          <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5"
            markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1.5 L 8 5 L 0 8.5 z" fill="#64748b" />
          </marker>
        </defs>
      `;

      const getInternalRect = (el) => {
        let top = 0;
        let left = 0;
        let curr = el;
        while (curr && curr !== wrapper) {
          top += curr.offsetTop;
          left += curr.offsetLeft;
          curr = curr.offsetParent;
        }
        return {
          top,
          left,
          width: el.offsetWidth,
          height: el.offsetHeight,
          bottom: top + el.offsetHeight
        };
      };

      const getAnchor = (id, side) => {
        const el = document.getElementById(id);
        if (!el) return { x: 0, y: 0 };
        const r = getInternalRect(el);
        const x = r.left + r.width / 2;
        if (side === 'top') return { x, y: r.top };
        if (side === 'bottom') return { x, y: r.bottom };
        return { x, y: r.top + r.height / 2 };
      };

      const connect = (fromId, toId, color = '#475569') => {
        const p1 = getAnchor(fromId, 'bottom');
        const p2 = getAnchor(toId, 'top');
        const midY = (p1.y + p2.y) / 2;
        const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
        path.setAttribute('d', `M ${p1.x} ${p1.y} C ${p1.x} ${midY}, ${p2.x} ${midY}, ${p2.x} ${p2.y}`);
        path.setAttribute('fill', 'none');
        path.setAttribute('stroke', color);
        path.setAttribute('stroke-width', '2.2');
        path.setAttribute('marker-end', 'url(#arrow)');
        svg.appendChild(path);
      };

      connect('node-root', 'node-real', '#10b981');
      connect('node-root', 'node-digital', '#06b6d4');

      connect('node-real', 'node-tensiones', '#f59e0b');
      connect('node-digital', 'node-tensiones', '#f59e0b');

      connect('node-tensiones', 'node-huella-def', '#8b5cf6');
      connect('node-tensiones', 'node-huella-tipos', '#a855f7');
      connect('node-tensiones', 'node-metadatos', '#d946ef');

      connect('node-huella-def', 'node-reputacion', '#0ea5e9');
      connect('node-huella-tipos', 'node-reputacion', '#0ea5e9');
      connect('node-metadatos', 'node-profesional', '#3b82f6');

      connect('node-reputacion', 'node-gestion', '#14b8a6');
      connect('node-reputacion', 'node-etica', '#f43f5e');
      connect('node-profesional', 'node-gestion', '#14b8a6');
      connect('node-profesional', 'node-etica', '#f43f5e');
    }

    function updateLayout() {
      drawConnectors();
      fitMapToViewport();
    }

    /**
     * Resalta ramas temáticas específicas para facilitar la exposición o captura.
     */
    function filterCategory(category) {
      document.querySelectorAll('.filter-btn').forEach(btn => {
        const active = btn.dataset.filter === category;
        btn.className = active
          ? 'filter-btn px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-cyan-600 text-white transition cursor-pointer'
          : 'filter-btn px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700 transition cursor-pointer';
      });

      document.querySelectorAll('.concept-node[data-cat]').forEach(node => {
        if (category === 'all' || node.dataset.cat === category) {
          node.style.opacity = '1';
          node.style.filter = 'none';
        } else {
          node.style.opacity = '0.28';
          node.style.filter = 'grayscale(70%)';
        }
      });
    }

    window.addEventListener('load', () => {
      updateLayout();
      setTimeout(updateLayout, 250);
    });
    window.addEventListener('resize', updateLayout);
  </script>
</body>
</html>
