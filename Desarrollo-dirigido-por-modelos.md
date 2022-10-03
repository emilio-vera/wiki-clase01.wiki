Temas a revisar: El ciclo de vida dirigido por modelos; Orígenes de MDD y Beneficios de MDD



# El desarrollo de software dirigido por modelos (MDD)
El desarrollo de software dirigido por modelos, Model Driven Development (MDD), es un paradigma de construcción de software motivado principalmente en la independencia de los productores de software a través de estandarizaciones y la portabilidad de los sistemas de software.
MDD promete mejorar el proceso de construcción de software basándose en un proceso guiado por modelos y soportado por potentes herramientas, y, a diferencia del MBD (desarrollo basado en modelos) MDD asigna a todos sus modelos un rol activo y central, haciendolos tan importantes como el mismo código fuente.
Los puntos claves de la iniciativa MDD fueron identificados de la siguiente forma:
1. El uso de un mayor nivel de abstracción en la especificación tanto del problema a resolver como de la solución correspondiente, en relación con los métodos tradicionales de desarrollo de software.
2. El aumento de confianza en la automatización asistida por computadora para soportar el análisis, el diseño y la ejecución.
3. El uso de estándares industriales como medio para facilitar las comunicaciones, la interacción entre diferentes aplicaciones y productos, y la especialización tecnológica.

![image](https://user-images.githubusercontent.com/112999994/193423614-25ee685a-6afe-4c6e-8f93-2f67f3cf33d4.png)

## El ciclo de vida dirigido por modelos
El ciclo de vida de desarrollo usando MDD se asemeja al ciclo de vida tradicional, incluso comparten las mismas fases. Se diferencia por los artefactos que se crean durante cada fase del desarrollo, que pueden ser interpretados formalmente por un computador.
MDD identifica modelos:
* CIM (Computational Independent Model)
* PIM (Platform Independent Model)
* PSM (Platform Specific Model)
* IM (Implementation Model)
Otra diferencia importante entre MDD y el proceso de desarrollo tradicional radica en que, para las transformaciones entre un modelo y otro, dentro del proceso tradicional de desarrollo, se requiere intervención humana, mientras que MDD utiliza herramientas para su transformación.

![image](https://user-images.githubusercontent.com/112999994/193423463-3bdef3cd-852e-407f-81cc-90864b79b886.png)

## Orígenes del MDD
MDD no supone una nueva idea para los procesos de ingenieria de software, por lo contrario, reformula y asocia ideas ya existentes, agrega transformaciones automáticas entre modelos, lo cual enriquece y permite que el proceso de ingeniería de software evolucione.
MDD tiene su orígen en el concepto de abstracción y refinamiento sucesivo, siendo este refinamiento sucesivo parte de la esencia del MDD, pues se toma un modelo formal y lo transforma en un nuevo modelo formal pudiendo llevar el modelo nuevo a un lenguaje diferente.

## Beneficios del MDD
MDD permite:
* Incrementar la productividad, reduciendo costos gracias a la generación automática de código.
* Adaptarnos a cambios tecnológicos, gracias a su arquitectura fácil de mantener, la misma que, permite migrar a nuevas tecnologías.
* Adaptarnos a cambios en los requisitos, debido a las tareas de automatización que se hayan establecido con los requisitos originales.
* Consistencia, reduciendo los errores generados durante la codificación, debido nuevamente gracias a la automatización de tareas.
* Re-uso, permitiendo tomar modelos de transformaciones usados en desarrollos anteriores, y llevarlos a nuevos proyectos
* Mejora la comunicación con los usuarios y desarrolladores, al implementar modelos sencillos, confiables y de fácil actualización, facilitan el entendimiento del comportamiento del sistema reduciendo la brecha de entendimiento con los usuarios, y mejorando la comunicación en el equipo de desarrollo

