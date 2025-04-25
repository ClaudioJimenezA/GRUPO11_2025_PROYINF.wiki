### Historia de Usuario con Mayor Prioridad

**HU Prioritaria:** HU3.1 - Generación de boletines

---

### Justificación

HU3.1 se considera la historia de usuario con mayor prioridad ya que corresponde directamente al núcleo funcional del proyecto: la **generación de boletines**. Esta historia es fundamental, pues permite establecer la base sobre la cual se construirán otras funcionalidades críticas, como:

- Notificación de nuevos boletines a los usuarios,
- Inserción de gráficos y tablas con información analizada,
- Exportación del contenido a distintos formatos,
- Publicación y distribución en distintos canales.

Además, sin la posibilidad de seleccionar una plantilla ni editar contenido visualmente, no es posible avanzar en el flujo de trabajo editorial ni en la personalización de la información que se desea compartir. Por tanto, esta historia desbloquea múltiples funcionalidades dependientes y habilita el cumplimiento del requerimiento central del sistema.

---

### Descomposición en Tareas

#### 1. Crear estructura básica de la vista “Nuevo boletín”
- Diseñar el layout del formulario de creación.
- Incluir botones funcionales de: `Guardar`, `Vista previa` y `Publicar`.

#### 2. Implementar selector de plantilla predefinida
- Crear al menos **3 plantillas base** con distintas estructuras.
- Mostrar opciones con miniaturas o nombres representativos.
- Permitir aplicar una plantilla al boletín en edición.

#### 3. Integrar personalización de plantilla
- Permitir **cambio de logotipo** mediante subida de imagen.
- Permitir **modificación de colores** a través de una paleta visual.
- Habilitar la **modificación de la estructura** general: columnas, secciones, orden de los bloques.

#### 4. Integrar editor WYSIWYG (como TinyMCE)
- Añadir el componente `django-tinymce` o uno equivalente al formulario.
- Configurar funcionalidades básicas: negrita, cursiva, listas, enlaces, imágenes.
- Habilitar edición visual y directa en el cuerpo del boletín.

#### 5. Guardar contenido personalizado del boletín en la base de datos
- Adaptar el modelo de datos para almacenar:
  - Contenido en formato HTML.
  - Metadatos asociados a la plantilla utilizada.
  - Archivos cargados (logotipos, imágenes incrustadas).

#### 6. Validar datos antes de guardar
- Verificar que los campos requeridos (como el título y cuerpo del boletín) no estén vacíos.
- Mostrar mensajes de error claros y específicos cuando se omita información obligatoria.

---
