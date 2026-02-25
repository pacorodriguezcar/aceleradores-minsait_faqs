# FAQs de Minsait

Esta receta instala un sistema completo de preguntas frecuentes (FAQs) para sitios web Drupal, proporcionando un tipo de contenido especializado y herramientas para gestionar preguntas y respuestas de manera eficiente.

## 📋 Descripción

La receta **FAQs de Minsait** crea un tipo de contenido `faqs` completamente configurado con campos especializados para gestionar preguntas frecuentes. Incluye funcionalidades avanzadas de filtrado y organización para mejorar la experiencia del usuario.

## 🚀 Características

### Tipo de Contenido
- **Type:** `faqs` (FAQS)
- **Descripción:** Contenido de preguntas frecuentes
- **Revisiones:** Habilitadas por defecto
- **Vista previa:** Habilitada
- **Menú principal:** Disponible

### Campos Incluidos

| Campo | Descripción | Tipo |
|-------|-------------|------|
| `field_faq` | Campo principal FAQ (pregunta y respuesta) | faqfield |
| `field_faq_answer_auxiliar` | Respuesta auxiliar adicional | texto |
| `field_faq_position` | Posición/orden de la FAQ | numérico |
| `field_faq_section` | Sección/categoría de la FAQ | referencia a taxonomía |
| `field_faq_show_in_home` | Mostrar en página principal | booleano |

### Taxonomía
- **Vocabulario:** `faq_section` - Para categorizar las FAQs por secciones

### Displays Configurados
- **Formulario:** Display de edición optimizado
- **Vista completa:** Display para mostrar la FAQ completa
- **Teaser:** Vista resumida para listados
- **Configuración multiidioma:** Preparado para contenido en español

## 📦 Módulos Instalados

La receta instala automáticamente los siguientes módulos:

- **`faqfield`** - Proporciona el tipo de campo especializado para FAQs
- **`better_exposed_filters`** - Mejora los filtros de búsqueda y navegación

## ⚙️ Instalación

### Requisitos Previos
- Drupal 10+ o Drupal CMS
- Composer para gestión de dependencias

### Comando de Instalación

```bash
# Instalación inicial
ddev drush recipe ../recipes/minsait_faqs --verbose

# Para reinstalación (si ya existe)
ddev drush recipe ../recipes/minsait_faqs --force --verbose
```

### Post-Instalación

1. **Configurar permisos:** Asigna permisos apropiados para crear y editar contenido FAQs
2. **Configurar menús:** Añade enlaces a la lista de FAQs en tus menús
3. **Personalizar displays:** Ajusta los displays según tus necesidades de diseño

## 📝 Uso

### Crear una FAQ

1. Ve a **Contenido > Añadir contenido > FAQS**
2. Completa los campos:
   - **Título:** Pregunta principal
   - **FAQ:** Pregunta y respuesta detallada (campo faqfield)
   - **Respuesta auxiliar:** Información adicional si necesaria
   - **Sección:** Selecciona la categoría apropiada
   - **Posición:** Define el orden de visualización
   - **Mostrar en home:** Marca si debe aparecer en la página principal

### Gestión de Secciones

1. Ve a **Estructura > Taxonomía > Sección FAQ**
2. Crea términos para organizar tus FAQs (ej: "Productos", "Soporte", "Facturación")

### Vista Administrativa

La receta incluye una vista administrativa para gestionar todas las FAQs de manera eficiente con filtros y opciones de ordenamiento.

## 🎨 Personalización

### Modificar Displays

Puedes personalizar la apariencia de las FAQs en:
- **Estructura > Tipos de contenido > FAQS > Gestionar visualización**
- Configura diferentes modos de vista (completo, teaser, etc.)

### Campos Adicionales

Para añadir campos extra:
1. Ve a **Estructura > Tipos de contenido > FAQS > Gestionar campos**
2. Añade los campos necesarios
3. Configura los displays correspondientes

## 🔍 Búsqueda y Filtrado

Gracias al módulo **Better Exposed Filters**, los usuarios pueden:
- Filtrar FAQs por sección
- Buscar por palabras clave
- Ordenar por relevancia o posición

## 📊 Estructura de Archivos

```
minsait_faqs/
├── recipe.yml                           # Configuración principal de la receta
├── README.md                            # Esta documentación
├── composer.json                        # Dependencias de la receta
└── config/                              # Configuraciones exportadas
    ├── field.storage.node.field_*.yml   # Storage de campos
    ├── field.field.node.faqs.*.yml     # Configuración de campos
    ├── node.type.faqs.yml               # Tipo de contenido
    ├── taxonomy.vocabulary.*.yml        # Vocabulario de taxonomía
    ├── core.entity_*.yml                # Displays de formulario y vista
    └── views.view.*.yml                 # Vistas administrativas
```

## 🚨 Reinstalaciones

**⚠️ Importante:** Para evitar errores en reinstalaciones, usa siempre la flag `--force`:

```bash
ddev drush recipe ../recipes/minsait_faqs --force --verbose
```

Esto permite sobreescribir configuraciones existentes sin conflictos.

## 🤝 Contribuciones

Esta receta es parte del proyecto Minsait y puede ser adaptada según las necesidades específicas del proyecto.

---

**Desarrollado por:** Minsait  
**Compatibilidad:** Drupal CMS / Drupal 10+  
**Licencia:** Consultar archivo LICENSE