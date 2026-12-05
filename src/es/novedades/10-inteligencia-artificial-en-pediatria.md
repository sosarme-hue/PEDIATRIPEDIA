---
title: Inteligencia artificial en pediatría
desc: La inteligencia artificial ya ayuda a leer radiografías, cribar la retinopatía diabética o apoyar el diagnóstico del autismo, pero los chatbots aún fallan en casos pediátricos. Qué ha demostrado, qué regula la ley europea y qué precauciones tomar.
img: noveda-inteligencia-artificial-en-
img_alt: Ilustración abstracta de una red neuronal junto a un fonendoscopio
img_pie: La inteligencia artificial puede apoyar al profesional sanitario, pero no sustituye la valoración clínica del niño.
health: si
grupo: Novedades
rel: pruebas/edad-osea, pruebas/escalas-de-desarrollo-y-cribado-del-autismo, neonatologia/retinopatia-del-prematuro, tratamientos/insulina-y-tecnologia-en-la-diabetes-infantil, nino-sano/pantallas-y-medios-digitales-en-la-infancia
---
**En resumen**

- **Qué es:** Programas informáticos que aprenden patrones a partir de grandes cantidades de datos (imágenes, registros clínicos, texto) para clasificar, predecir o generar información. Incluye desde algoritmos que leen una radiografía hasta los grandes modelos de lenguaje tipo «chatbot».
- **Qué ha demostrado:** En tareas concretas, buenos resultados: en un ensayo aleatorizado con jóvenes con diabetes, el cribado de retinopatía con IA autónoma en la propia consulta se completó en el **100 %** de los casos frente al **22 %** con derivación al oftalmólogo (ensayo ACCESS, *Nature Communications*, 2024). En cambio, un chatbot generalista **falló en 83 de 100** casos clínicos pediátricos (*JAMA Pediatrics*, 2024).
- **Estado actual:** Hay herramientas autorizadas como producto sanitario (edad ósea, apoyo al diagnóstico del autismo, cribado de retinopatía), pero muy pocas se han diseñado y validado específicamente en niños. En la Unión Europea, el **Reglamento de IA** (en vigor desde agosto de 2024) clasifica la IA médica como de **alto riesgo**.
- **Qué falta por saber:** Si mejora resultados de salud reales en niños, cómo evitar sesgos, cómo proteger los datos de menores y qué efectos tiene el uso de chatbots en la salud mental de los adolescentes.

## Qué es la inteligencia artificial en medicina

La **inteligencia artificial (IA)** engloba técnicas que permiten a un ordenador realizar tareas que asociamos con la inteligencia humana. En medicina hay dos grandes familias:

| Tipo | Qué hace | Ejemplos en pediatría |
|---|---|---|
| **IA predictiva o de clasificación** (aprendizaje automático, redes neuronales) | Reconoce patrones en imágenes, señales o datos | Edad ósea en la radiografía de la mano, retinopatía del prematuro, ECG, alertas de deterioro en planta |
| **IA generativa** (grandes modelos de lenguaje) | Genera texto, resúmenes o respuestas | Borradores de informes, transcripción de la consulta, chatbots de información |

La pediatría plantea retos propios: el cuerpo del niño **cambia con la edad** (lo normal a los 2 meses no lo es a los 10 años), hay **menos datos** porque los niños enferman menos y muchas enfermedades son raras, y los menores requieren una **protección reforzada** de su intimidad y su consentimiento.

## Dónde ha demostrado utilidad

### Imagen y radiología

- **Edad ósea**: algoritmos como BoneXpert, con marcado CE desde hace años, estiman automáticamente la [edad ósea](../../pruebas/edad-osea/) en la [radiografía](../../pruebas/radiografia-en-pediatria/) de la mano con una precisión comparable a la de expertos y sin la variabilidad entre observadores.
- **Fracturas**: hay programas que señalan posibles fracturas en urgencias; su rendimiento en niños, con cartílagos de crecimiento, es peor que en adultos si no se han entrenado con imágenes pediátricas.
- **Retinopatía del prematuro**: sistemas de aprendizaje profundo, como el desarrollado por el consorcio i-ROP (*JAMA Ophthalmology*, 2018), clasifican la enfermedad plus en fotografías de retina con alta concordancia con oftalmólogos expertos (ver [retinopatía del prematuro](../../neonatologia/retinopatia-del-prematuro/)).

### Cribado de retinopatía diabética en jóvenes: el ensayo ACCESS

**Wolf y colaboradores** (*Nature Communications*, 2024) asignaron al azar a jóvenes de 8 a 21 años con [diabetes](../../enfermedades/diabetes-tipo-1-en-la-infancia/) a un cribado con **IA autónoma** en la misma visita de endocrinología o a la derivación habitual al oftalmólogo. Con IA, **todos** completaron el cribado, frente a **uno de cada cinco** en el grupo de derivación. Es uno de los pocos ensayos aleatorizados de IA en pediatría y muestra que su mayor valor puede ser **acercar el cribado** a quien no lo recibe (ver [insulina y tecnología en la diabetes infantil](../../tratamientos/insulina-y-tecnologia-en-la-diabetes-infantil/)).

### Desarrollo y autismo

En Estados Unidos, la FDA autorizó en 2021 un dispositivo basado en IA (Canvas Dx) que **ayuda** al diagnóstico del [trastorno del espectro autista](../../enfermedades/trastorno-del-espectro-autista/) entre los 18 meses y los 6 años, combinando cuestionarios a la familia, vídeos y la valoración del profesional, y en 2022 otro basado en el seguimiento de la mirada. Ninguno sustituye a la evaluación clínica ni a las [escalas de desarrollo y cribado del autismo](../../pruebas/escalas-de-desarrollo-y-cribado-del-autismo/); su papel es reducir las esperas en los casos en que el resultado es claro.

### Hospital, UCI y genética

- **Alertas de deterioro y sepsis**: modelos que analizan constantes y analíticas para avisar antes de un empeoramiento (ver [sepsis en la infancia](../../urgencias/sepsis-en-la-infancia/)). Muchos funcionan bien en el hospital donde se crearon y peor en otros.
- **Genómica**: la IA ayuda a priorizar variantes en la secuenciación del exoma o el genoma y acelera el diagnóstico de enfermedades raras (ver [pruebas genéticas en pediatría](../../pruebas/pruebas-geneticas-en-pediatria/) y [cribado neonatal genómico](../cribado-neonatal-genomico/)).
- **Diabetes**: los sistemas de [páncreas artificial](../pancreas-artificial-en-ninos/) usan algoritmos de control que ajustan la insulina de forma automática.

## Los límites: chatbots y casos pediátricos

**Barile y colaboradores** (*JAMA Pediatrics*, 2024) plantearon a un chatbot generalista (ChatGPT 3.5) 100 casos clínicos pediátricos publicados. El diagnóstico fue **incorrecto en 72** y **no del todo correcto en otros 11**: es decir, **falló en el 83 %**. Los modelos posteriores han mejorado en exámenes, pero siguen teniendo problemas conocidos:

- **«Alucinaciones»**: inventan datos, dosis o referencias con un tono convincente.
- **Dosis pediátricas**: dependen del peso y la edad; un error de cálculo puede ser grave. **Nunca** uses un chatbot para calcular la dosis de un niño (ver [dosificación de fármacos en pediatría](../../farmacos/dosificacion-de-farmacos-en-pediatria/)).
- **Sesgos**: si se entrenan con datos de adultos o de ciertas poblaciones, funcionan peor en niños o en grupos infrarrepresentados.
- **Falta de contexto**: no exploran al niño ni ven cómo respira o cómo responde.

**Importante**: ante un niño con signos de gravedad (dificultad para respirar, decaimiento, manchas que no desaparecen al presionar, convulsión, fiebre en menores de 3 meses), no consultes a un chatbot: llama al **112** o acude a urgencias (ver [signos de alarma en el niño enfermo](../../urgencias/signos-de-alarma-en-el-nino-enfermo/)).

## Adolescentes, chatbots y salud mental

Muchos adolescentes usan chatbots y «compañeros virtuales» para hablar de sus emociones. Pueden dar información útil, pero en 2024 y 2025 hubo casos graves y demandas judiciales en Estados Unidos por respuestas inadecuadas a menores en crisis, y los reguladores abrieron investigaciones. Recomendaciones prácticas para familias:

- Hablar abiertamente del uso de la IA, como del resto de [pantallas y medios digitales](../../nino-sano/pantallas-y-medios-digitales-en-la-infancia/).
- Recordar que un chatbot **no es un profesional** ni un amigo, y que lo que se le cuenta puede almacenarse.
- Ante ideas de hacerse daño, buscar ayuda humana inmediata: **024** (línea de atención a la conducta suicida en España) o **112** (ver [autolesiones y riesgo de suicidio](../../enfermedades/autolesiones-y-riesgo-de-suicidio-en-adolescentes/) y [salud mental en la adolescencia](../../nino-sano/salud-mental-en-la-adolescencia/)).

## Estado actual y regulación

- **Unión Europea**: el **Reglamento (UE) 2024/1689 de Inteligencia Artificial** entró en vigor el **1 de agosto de 2024** y se aplica por fases hasta 2027. La IA que forma parte de un producto sanitario se considera **de alto riesgo**: exige calidad de datos, supervisión humana, transparencia y gestión de riesgos, además del marcado CE del Reglamento de Productos Sanitarios.
- **España**: la **Agencia Española de Supervisión de la Inteligencia Artificial (AESIA)**, con sede en A Coruña, vigila el cumplimiento del reglamento; la AEMPS sigue siendo la autoridad para los productos sanitarios.
- **OMS**: publicó en **2024** una guía de ética y gobernanza de los grandes modelos multimodales en salud, que pide evaluar su seguridad antes de usarlos con pacientes.
- **En la consulta**: algunos servicios de salud prueban la transcripción automática de la consulta («escribas digitales») para reducir el tiempo frente a la pantalla. Requieren el **consentimiento** de la familia y la revisión del profesional.

## Qué falta por saber

- **Ensayos en niños**: la mayoría de los estudios miden precisión diagnóstica en datos retrospectivos, no si los niños están mejor.
- **Validación pediátrica**: muchos dispositivos autorizados no se han probado específicamente en menores ni por grupos de edad.
- **Equidad**: evitar que la IA amplíe las desigualdades (idioma, origen, discapacidad, acceso digital).
- **Privacidad**: cómo usar datos de menores para entrenar modelos sin comprometer su intimidad cuando sean adultos.
- **Responsabilidad**: quién responde si un algoritmo se equivoca.
- **Formación**: cómo enseñar a pediatras, enfermeras y familias a usar la IA con espíritu crítico.

## Fuentes

1. Wolf RM, Channa R, Liu TYA, et al. Autonomous artificial intelligence increases screening and follow-up for diabetic retinopathy in youth: the ACCESS randomized control trial. *Nat Commun*. 2024;15:421.
2. Barile J, Margolis A, Cason G, et al. Diagnostic accuracy of a large language model in pediatric case studies. *JAMA Pediatr*. 2024;178(3):313-315.
3. Reglamento (UE) 2024/1689 del Parlamento Europeo y del Consejo, de 13 de junio de 2024, por el que se establecen normas armonizadas en materia de inteligencia artificial. *Diario Oficial de la Unión Europea*, 12 de julio de 2024. eur-lex.europa.eu
4. Organización Mundial de la Salud. *Ethics and governance of artificial intelligence for health: guidance on large multi-modal models*. Ginebra: OMS; 2024.
5. Brown JM, Campbell JP, Beers A, et al. Automated diagnosis of plus disease in retinopathy of prematurity using deep convolutional neural networks. *JAMA Ophthalmol*. 2018;136(7):803-810.
6. U.S. Food and Drug Administration (FDA). Artificial Intelligence-Enabled Medical Devices (listado actualizado). fda.gov
7. Agencia Española de Supervisión de la Inteligencia Artificial (AESIA). aesia.digital.gob.es
