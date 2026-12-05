# Guía de redacción de Pediatripedia

Pediatripedia (pediatripedia.com) es una enciclopedia de **pediatría** en castellano y en inglés, con el mismo protagonismo para las dos: el recién nacido y el prematuro, el niño sano (lactancia, alimentación, crecimiento, desarrollo, sueño, vacunas, prevención, adolescencia), las enfermedades de la infancia, las urgencias y los accidentes, pruebas, tratamientos, fármacos, guías, novedades, historia y personajes. Es gemela de Gynecolopedia, Epidemiopedia, Rheumatopedia, Cardiolopedia, Neurolopedia y Pulmonopedia. Autor: **Alejandro Rosàs, médico de familia** con más de 38 años en atención primaria (escribe con la voz de un clínico de primaria que conoce bien la pediatría y deriva cuando toca; nunca se presenta como pediatra). Público: **familias** (madres, padres, cuidadores, docentes), estudiantes de medicina y enfermería, residentes (MIR, EIR de pediatría) y profesionales de atención primaria; lenguaje claro pero riguroso, sin infantilizar ni alarmar. Castellano de España. Hoy es **5 de diciembre de 2026**.

Lema: «Conocimiento para crecer con salud.» Principios que la web repite: **información que acompaña a las familias**; la web **no diagnostica** ni sustituye la valoración del pediatra; distingue **cribado** de **diagnóstico**; explica **indicaciones, alternativas, riesgos y seguimiento**, pero **sin pautas ni dosis individualizadas** (en pediatría la dosis depende del peso: dilo así y remite a la ficha técnica y al pediatra; nunca des mg/kg concretos); respeta la autonomía progresiva del adolescente y la confidencialidad; cada cifra lleva su **año y su fuente**.

Alex pide **máxima calidad científica**: contenidos muy completos, con **fuentes vigentes, pertinentes, fiables y contrastadas**.

**Textos propios.** Redacta de cero; no copies ni parafrasees textos de ninguna web.

El catálogo completo (sección, número, slugs, títulos, grupos e imagen) está en `/home/user/pediatripedia/CATALOGO.txt`. **Solo enlaza a fichas del catálogo.**

Modelos del formato (de la gemela Pulmonopedia; léelos antes de empezar: tono, densidad de datos y estructura son el modelo, el contenido debe ser nuevo):
- Enfermedad: `/home/user/pediatripedia/tools/EJEMPLO-pulmo-enfermedad.md` (y su versión inglesa `EJEMPLO-pulmo-enfermedad-EN.md`)
- Prueba: `tools/EJEMPLO-pulmo-prueba.md` · Fármaco: `tools/EJEMPLO-pulmo-farmaco.md` · Guía: `tools/EJEMPLO-pulmo-guia.md` · Novedad: `tools/EJEMPLO-pulmo-novedad.md` · Personaje: `tools/EJEMPLO-pulmo-personaje.md`

## Enfoque de atención primaria (lo pide Alex)

Pediatripedia tiene un **enfoque especial en la pediatría de atención primaria**: la consulta del pediatra y la enfermera de pediatría del centro de salud, el programa del niño sano, las vacunas y las enfermedades más frecuentes. En cada ficha de problema de salud incluye, cuando aplique:
- **Qué se hace en el centro de salud** (valoración, pruebas disponibles en primaria, tratamiento y seguimiento) y **cuándo derivar** al hospital o a la especialidad (tabla breve de criterios de derivación).
- **El papel de enfermería pediátrica** (educación a la familia, técnicas, seguimiento, vacunación).
- **Vacunas relacionadas** (si existen) con el calendario común 2026 y las recomendaciones del CAV-AEP.
- Recomendaciones preventivas de **PrevInfad/PAPPS** cuando existan.

## Secciones

| ES | EN | Qué contiene |
|---|---|---|
| neonatologia | neonatology | Recién nacido sano, problemas frecuentes del recién nacido, el prematuro, malformaciones congénitas |
| nino-sano | child-health | Alimentación, crecimiento y desarrollo, vacunas, prevención y revisiones, adolescencia |
| enfermedades | conditions | Enfermedades de la infancia por aparatos (infecciones, respiratorio y alergia, digestivo, corazón y riñón, neurología y salud mental, endocrino, sangre y cáncer, piel y huesos) |
| urgencias | emergencies | Urgencias y accidentes |
| pruebas | tests | Pruebas de cribado y diagnósticas |
| tratamientos | treatments | Tratamientos y procedimientos |
| farmacos | drugs | Fármacos y grupos de fármacos en pediatría |
| guias | guidelines | Sociedades científicas, guías y programas |
| novedades | advances | Avances recientes con sus estudios |
| historia | history | Historia de la pediatría |
| personajes | people | Personas que marcaron la pediatría |
| preguntas-frecuentes | faq | Dudas habituales de las familias |

## Dónde se guarda cada ficha

- Castellano: `/home/user/pediatripedia/src/es/<sección ES>/<nº>-<slug ES>.md`
- Inglés: `/home/user/pediatripedia/src/en/<sección EN>/<nº>-<slug EN>.md` (mismo número que la española).

Ejemplo: `src/es/enfermedades/08-bronquiolitis.md` y `src/en/conditions/08-bronchiolitis.md`.

Crea las carpetas si no existen. No toques ningún otro archivo. No ejecutes el generador (`build.py`) ni uses `/mnt/project-files`.

## Cabecera (front matter)

Exactamente así, una clave por línea, sin comillas, sin líneas en blanco dentro:

```
---
title: Bronquiolitis
desc: Una o dos frases (máx. ~260 caracteres) que resumen la ficha; salen en las tarjetas, en Google y en el buscador.
img: enferm-bronquiolitis
img_alt: Texto alternativo breve de la imagen
img_pie: Pie de foto de una frase, genérico.
health: si
grupo: Infecciones
rel: enfermedades/neumonia-en-la-infancia, nino-sano/nirsevimab-y-prevencion-del-vrs, pruebas/pulsioximetria, tratamientos/oxigenoterapia-y-alto-flujo
---
```

- `title`: el del catálogo (puedes acortarlo ligeramente). `img`: la clave del catálogo, tal cual. `img_alt` e `img_pie`: genéricos y prudentes.
- `health: si` en todas las fichas salvo personajes e historia.
- `grupo`: el del catálogo, en el idioma de la ficha.
- `rel`: 3 a 6 fichas relacionadas, siempre con la **ruta española** `sección-es/slug-es`, también en las fichas inglesas.
- Campos opcionales de **actualización y revisión** (fechas en formato `AAAA-MM-DD`):
  - `actualizado` (EN `updated`): fecha de actualización editorial. Normalmente **no hace falta**: la web toma la fecha del último commit de la ficha en git (o la fecha de modificación del archivo si tiene cambios sin commitear); si pones el campo y es posterior, se usa el campo. Es la fecha que sale como «Actualización editorial» y como `lastmod` en el sitemap.
  - `revisor`, `especialidad`, `revision` (EN `reviewer`, `specialty`, `reviewed`): **revisión clínica independiente** por un profesional distinto del autor, p. ej. `revisor: Dra. Ana Pérez` · `especialidad: Pediatría` · `revision: 2027-01-15`. Solo se rellenan cuando la revisión se ha hecho de verdad. En la ficha salen como «Revisión clínica: Dra. Ana Pérez, Pediatría, 15 de enero de 2027» (y como `lastReviewed`/`reviewedBy` en los datos estructurados); si faltan, la ficha muestra «Revisión clínica independiente: pendiente». Una actualización editorial **no** es una revisión clínica: no cambies `revision` al retocar el texto.
- Personajes: en vez de `img_alt`/`img_pie`/`health`, usan `vida` (p. ej. `1818–1865`), `pais`, `campo`, `aporte` (una frase corta), `premio` (o `—`) e `img`. Mira el ejemplo de personaje.

## Recuadro «En resumen» (obligatorio en neonatología, niño sano, enfermedades, urgencias y novedades; recomendable en el resto)

Justo después de la cabecera, antes del primer `##`:

```
**En resumen**

- **Qué es:** …
- **Cuánto afecta:** … (cifra clave con año y fuente)
- **Síntomas o cómo se detecta:** …
- **Tratamiento y seguimiento:** …
- **Cuándo consultar o ir a urgencias:** …
```

En inglés: `**In brief**` con `What it is`, `How common it is`, `Symptoms or how it is found`, `Treatment and follow-up`, `When to get help`. En niño sano (alimentación, desarrollo, vacunas, prevención): Qué es · Por qué importa · Qué recomiendan las guías · Cuándo consultar. En urgencias: Qué es · Qué hacer ya · Qué no hacer · Cuándo llamar al 112. En pruebas: Para qué sirve · Cómo se hace · Qué significa el resultado · Limitaciones. En tratamientos y fármacos: Qué es · Para qué se usa · Beneficios y riesgos · Alternativas. En novedades: Qué es · Qué ha demostrado · Estado actual · Qué falta por saber. En historia: Qué pasó · Cuándo y dónde · Quiénes · Qué cambió.

## Enlaces internos

- En el cuerpo, rutas relativas a la **versión española**, también en las fichas inglesas (el generador las convierte):
  - misma sección: `[neumonía](../neumonia-en-la-infancia/)`
  - otra sección: `[pulsioximetría](../../pruebas/pulsioximetria/)`
- Entre 8 y 18 enlaces internos por ficha, donde ayuden. Nunca a fichas que no estén en el catálogo.
- Conecta siempre: **problema ↔ prueba ↔ tratamiento ↔ fármaco ↔ guía ↔ historia/personaje ↔ pregunta frecuente**, y recién nacido ↔ niño sano ↔ enfermedades ↔ urgencias cuando proceda (prematuridad y displasia broncopulmonar, VRS y nirsevimab, fiebre y sepsis, asma y crisis de asma…).
- **No** enlaces a Medicapedia, Farmacos.ai ni otras pedias: el generador añade esos recuadros solo.
- Enlaces externos solo a fuentes fiables: AEP (y sus sociedades: SENeo, SEUP, SEPEAP, SEGHNP, SENP, SEICAP…), AEPap y su grupo PrevInfad, Comité Asesor de Vacunas de la AEP, AAP, RCPCH, NICE, OMS/WHO, UNICEF, ESPGHAN, ESPID, ERC, ILCOR, GINA, Ministerio de Sanidad (calendario común de vacunación 2026, programa de cribado neonatal), AEMPS, EMA, FDA, CDC, ECDC, INE, Cochrane, PubMed, DOI, revistas (Pediatrics, JAMA Pediatrics, Lancet Child Adolesc Health, Arch Dis Child, Anales de Pediatría, NEJM, Lancet, BMJ).

## Estructura y extensión

`##` para secciones y `###` para subsecciones. Tablas en Markdown cuando ayuden (cifras, signos de alarma por edad, hitos del desarrollo, calendarios, comparaciones, criterios diagnósticos, cronologías). Negritas para las ideas clave. La última sección es siempre `## Fuentes` (en inglés `## Sources`), lista numerada.

Cajas destacadas: un párrafo que empiece por `**Señales de alarma**`, `**Acude a urgencias**`, `**Importante**` (en inglés `**Warning signs**`, `**Act immediately**`, `**Important**`) se muestra como recuadro. En problemas de salud y urgencias incluye siempre cuándo consultar y cuándo ir a urgencias o llamar al **112**, con los signos por edad cuando cambien (dificultad respiratoria, decaimiento o irritabilidad que no cede, manchas que no desaparecen al presionar, convulsión, deshidratación, fiebre en menores de 3 meses, vómitos biliosos, rechazo de tomas).

Extensión de la ficha española (la inglesa, equivalente y completa, no un resumen):

- **Neonatología, enfermedades y urgencias (problemas de salud): 1.600-2.400 palabras.** En resumen · Qué es (y la fisiología necesaria) · Cuánto afecta (mundo, Europa y España, con año y fuente) · Causas y factores de riesgo · Síntomas (por edades si cambian) · Diagnóstico (con criterios y pruebas, enlazadas) y diagnóstico diferencial · Tratamiento (opciones con su eficacia y riesgos, sin dosis) · Cuidados en casa · Prevención · Seguimiento y pronóstico · Señales de alarma / cuándo consultar · Mitos y realidades · Preguntas para la consulta · Fuentes. En urgencias, pon arriba «Qué hacer ya» con pasos claros para la familia.
- **Niño sano (alimentación, desarrollo, vacunas, prevención, adolescencia): 1.300-2.100 palabras**, con tablas de hitos, calendarios u opciones cuando proceda.
- **Pruebas: 1.100-1.800 palabras.** Para qué sirve · Cribado o diagnóstico · Cómo se prepara al niño y cómo se hace · Qué siente el niño y cómo acompañarle · Resultados y su interpretación general (tabla) · Sensibilidad, especificidad y limitaciones · Riesgos · Fuentes.
- **Tratamientos y fármacos: 1.100-1.900 palabras.** Qué es · Indicaciones · Cómo actúa · Eficacia (con estudios y cifras) · Efectos adversos y contraindicaciones · Formas pediátricas y errores frecuentes de administración (sin dosis concretas) · Alternativas · Situación en España (AEMPS, financiación) cuando la sepas con seguridad · Fuentes.
- **Guías: 900-1.500 palabras.** Quién la publica, edición vigente y año, recomendaciones clave (tabla), cómo usarla, diferencias entre sociedades, enlaces oficiales.
- **Novedades: 1.000-1.600 palabras.** Estudios clave (nombre, año, revista, población, resultado con cifras) · Estado actual **solo con lo que sepas con seguridad**, con mes y año · Límites · Qué falta por saber.
- **Historia: 1.200-1.900 palabras.** En resumen · Contexto · Cronología (tabla) · Protagonistas · Qué cambió para los niños y la práctica clínica · Sombras (cuando las haya: experimentación sin consentimiento con niños de orfanatos, exhibición de prematuros en ferias, etc., contadas con respeto) · Legado hoy · Fuentes (historia de la medicina contrastada: revistas, libros, museos, Wellcome Collection).
- **Personajes: 700-1.100 palabras.** Quién fue · Su gran aportación · Otras aportaciones · Anécdotas verificadas y mitos desmontados · Controversias éticas si las hubo · Su legado hoy · Fuentes.
- **Preguntas frecuentes: 600-1.000 palabras**, empezando por la respuesta corta.

## Rigor: fuentes vigentes y pertinentes

**Cada ficha cita fuentes vigentes y pertinentes**: la edición en vigor de las guías y documentos de consenso, y los estudios que sostienen lo que se afirma, sea cual sea su año. No se exige un número mínimo de fuentes de un año concreto; una guía de 2019 vigente vale más que un artículo reciente poco pertinente. Si existe una actualización, cita la actualización. Usa la búsqueda web con moderación (como máximo 2 búsquedas por ficha: el cupo de búsquedas es compartido) para comprobar cifras recientes y lo que dudes. Si no puedes comprobar algo, no lo inventes: cítalo de forma menos detallada o quítalo.

Referencias de partida (comprueba la edición vigente):
- **España:** AEP (Manual de urgencias de la SEUP, protocolos de la AEP en anpediatria/aeped.es, Anales de Pediatría), AEPap y PrevInfad (recomendaciones preventivas), Comité Asesor de Vacunas de la AEP (calendario 2026), Ministerio de Sanidad (calendario común de vacunación a lo largo de la vida 2026, programa de cribado neonatal, Estrategia de Salud Pública), AEMPS (CIMA), INE (nacimientos, mortalidad infantil), registros como el RETI-SEHOP de tumores infantiles.
- **Internacional:** AAP (Clinical Practice Guidelines: bronquiolitis 2014 actualizada, fiebre en lactantes de 8-60 días 2021, ITU, hiperbilirrubinemia 2022, sueño seguro 2022, obesidad 2023), NICE (fever in under 5s NG143, bronchiolitis NG9, UTI in under 16s NG224, jaundice CG98, neonatal infection NG195, asthma NG245 2024 con BTS/SIGN, ADHD NG87, constipation CG99, head injury NG232 2023), OMS (crecimiento infantil, IMCI, inmunización), UNICEF (State of the World's Children), UN IGME (mortalidad infantil), GINA 2024-2025, ERC Guidelines 2025 (soporte vital pediátrico y neonatal), ESPGHAN (alimentación complementaria, celíaca 2020, APLV), EAACI (anafilaxia, alergia alimentaria), ISPAD 2024 (diabetes infantil), Cochrane.
- **Libros:** Nelson Textbook of Pediatrics (edición vigente; comprueba el número antes de citarla), Cruz Tratado de Pediatría, Red Book de la AAP.
- Cifras con su fuente y año en el propio texto. No inventes cifras, estudios, DOI ni URL. Si no estás seguro del DOI, cita sin DOI.
- Distingue lo establecido, lo que está en investigación y la desinformación (mitos sobre vacunas y autismo, «la dentición da fiebre alta», el ayuno en la gastroenteritis, los jarabes para la tos en menores de 6 años, el collar de ámbar, la leche de crecimiento…).
- **Fiebre y antitérmicos** (NICE NG143: la respuesta al antitérmico no distingue la enfermedad grave de la leve): el antitérmico sirve para el **confort**, no para diagnosticar. No escribas «baja la fiebre y reevalúa a la hora» ni «obsérvalo después de bajar la fiebre». Usa: «Ante signos de alarma, solicita atención sin esperar al efecto del antitérmico. La mejoría de la fiebre no descarta una enfermedad importante.» (EN: «If there are warning signs, seek care without waiting for the antipyretic to work. A fall in temperature does not rule out a serious illness.»)
- Nunca des consejo médico individual ni dosis personalizadas. Emergencias: **112** en España (en inglés: «112 in Europe, or your local emergency number»). Toxicología: **Servicio de Información Toxicológica, 91 562 04 20**.
- Lenguaje respetuoso y sin culpabilizar a las familias (lactancia materna o artificial, obesidad, prematuridad, discapacidad); habla de «niños, niñas y adolescentes» cuando proceda, sin forzarlo en cada frase; «persona con autismo» o «persona autista» según preferencia de la comunidad.
- Inglés británico (paediatric, haemoglobin, oesophagus, anaemia, tumour, centre, diarrhoea, behaviour, nappy, A&E, GP, health visitor), mismo contenido y profundidad que la española, adaptando lo que sea solo de España (menciona la cifra española y añade, si la sabes, la del Reino Unido, con NHS/NICE/ONS/UKHSA).

## Imágenes

No hace falta buscar imágenes. Deja `img_alt` e `img_pie` genéricos.

## Al terminar

Ejecuta `python3 /home/user/pediatripedia/tools/check.py <tus archivos .md>`: comprueba la pareja ES/EN, la cabecera, que los enlaces `../` apuntan a slugs del catálogo, el recuadro «En resumen» y que la ficha termina con `## Fuentes` / `## Sources`, y cuenta las palabras. Corrige lo que señale. Responde con una lista breve de los archivos creados, el número de palabras de cada ficha española y cualquier dato que no pudiste verificar.
