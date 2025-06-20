### Nueva escala

Story Point|Descripción
--|--
1| Tarea pequeña, poco esfuerzo.  
3| Esfuerzo moderado, requiere trabajo significativo.  
5| Esfuerzo moderado-alto, complejidad o incertidumbre considerable además de tiempo significativo.  
8| Esfuerzo muy alto, muy complejo o con mucha incertidumbre. 
11| Esfuerzo inviable, altamente complejo o mucha incertidumbre, debe dividirse.

<hr>

### **Justificación de la nueva escala**

Nos dimos cuenta a lo largo del proyecto que algunas HUs estimadas en 5 SP y 3 SP (p. ej. HUs 5 y 3) eran demasiado grandes: tuvimos que dividirlas en 5.1/5.2 y 3.1/3.2 para completarlas en plazo. Además, varias sub-HUs catalogadas como “3 SP” consumieron un esfuerzo cercano al nivel “5 SP”, debido al tiempo requerido e incerteza.  

Dicho esto, adoptamos la nueva escala **1 – 3 – 5 – 8 – 11**, que nos permite reflejar de manera más precisa el ritmo real y la dificultad asociada a cada HU, sin necesidad de dividirlas. 

<hr>
 
### Reestimación
A continuación, se incluye una **reestimación** ajustada a esta nueva escala para cada HU definida durante el semestre. Estas valoraciones fueron discutidas en equipo y acordadas conjuntamente como las más adecuadas. 

Cambios y justificaciones para cada HU:
- **HU1 – Notificaciones modificables para usuarios** se mantuvo en **8 SP**  
  La complejidad de personalizar notificaciones y gestionar plantillas ya había sido correctamente anticipada.

- **HU2 – Procesamiento de información** pasó de **5 SP** a **8 SP**  
  Debido a la integración de múltiples transformaciones de datos y su procesamiento.

- **HU3 – Visualización de datos e idiomas** se dividió en dos sub-HUs, cada una en **5 SP**:  
   - **HU3.1 – Crear y personalizar contenido** pasó a **5 SP**  
     Debido a la integración del editor WYSIWYG con plantillas y la gestión de contenido HTML.
   - **HU3.2 – Visualización de datos e idiomas** pasó a **5 SP**  
     Debido a la configuración de APIs de gráficas y la implementacion de traducción automática.


- **HU4 – Publicación y distribución** se mantuvo en **5 SP**  
  El alcance y la complejidad coincidieron con la estimación original.
- **HU5.1 – Asignación de roles y permisos de usuarios** pasó de **3 SP** a **5 SP**  
  Debido al aumento de validaciones necesarias para gestionar roles dinámicos y permisos en varias vistas de la página.

- **HU5.2 – Edición colaborativa con control de conflictos** pasó de **5 SP** a **11 SP**  
  Debido a la complejidad de implementar bloqueo, con merges en tiempo real y sincronización de borradores entre usuarios sin generar errores.

