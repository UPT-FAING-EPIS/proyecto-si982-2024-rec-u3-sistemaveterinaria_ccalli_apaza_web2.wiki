# Sistema Web de Gestión Veterinaria para Mascotas

## 1. Introducción

### 1.1 Antecedentes
El sistema de gestión veterinaria surge como una necesidad ante las deficiencias en el manejo de historiales clínicos, control de inventarios y administración de citas en clínicas veterinarias. La falta de digitalización y la gestión manual generan errores, retrasos y pérdida de información. Este proyecto busca optimizar la administración de las clínicas veterinarias mediante un software eficiente y automatizado.

### 1.2 Planteamiento del Problema
#### a. Problema
Las clínicas veterinarias enfrentan dificultades en la organización de historiales médicos, control de productos y notificación de citas a clientes. La ausencia de un sistema centralizado dificulta la eficiencia operativa y el seguimiento adecuado de los pacientes.

#### b. Justificación
Implementar un sistema de gestión permitirá mejorar la calidad del servicio veterinario, reduciendo tiempos administrativos, evitando pérdida de información y optimizando la relación con los clientes.

#### c. Alcance
El sistema abarcará:
- Gestión de historiales clínicos.
- Administración de inventarios.
- Control de citas y programación.
- Notificaciones automáticas por correo electrónico.
- Generación de reportes en PDF.

_No incluirá telemedicina ni facturación electrónica en esta primera fase._

---

## 2. Objetivos

### 2.1 Objetivo General
Desarrollar un sistema de gestión veterinaria que optimice la administración de clínicas veterinarias y mejore la experiencia del cliente.

### 2.2 Objetivos Específicos
- Digitalizar los historiales clínicos de los pacientes.
- Implementar un sistema de control de productos veterinarios.
- Automatizar las notificaciones de citas y recordatorios.
- Generar reportes en formato PDF para análisis de gestión.

---

## 3. Marco Teórico
- Conceptos y fundamentos de la gestión veterinaria.
- Aplicaciones de tecnologías de la información en el ámbito veterinario.
- Seguridad y normativas aplicadas al software de gestión clínica.

---

## 4. Desarrollo de la Solución

### 4.1 Análisis de Factibilidad
- **Evaluación técnica:** Tecnologías y recursos disponibles.
- **Evaluación económica:** Costos de desarrollo y mantenimiento.
- **Evaluación operativa:** Beneficios y eficiencia operativa esperada.
- **Evaluación social:** Impacto en la comunidad veterinaria.
- **Evaluación legal:** Cumplimiento de normativas sobre datos clínicos.
- **Evaluación ambiental:** Uso responsable de recursos digitales.

### 4.2 Tecnología de Desarrollo
- **Lenguajes de programación:** ASP.NET y SQL Server para backend.
- **Base de datos:** SQL Server para almacenamiento de información.
- **Infraestructura:** Implementación en la nube para accesibilidad y seguridad.

### 4.3 Metodología de Implementación
- Uso de metodologías ágiles (_Scrum_) para desarrollo iterativo.
- Creación de documentos de **Visión**, **SRS** y **SAD** como referencia técnica.

---

## 5. Cronograma
- Planificación detallada de actividades mediante **diagrama de Gantt**.
- Fases de análisis, diseño, desarrollo, pruebas e implementación.

---

## 6. Presupuesto

### Estimación de costos en desarrollo de software

#### Costos Generales
| Elemento               | Costo (S/.) |
|------------------------|-------------|
| Dominio y hosting     | 800         |
| Licencias de software | 600         |
| Equipos adicionales   | 1,200       |

#### Costos Operativos Durante el Desarrollo
| Elemento        | Costo Mensual (S/.) |
|----------------|------------------|
| Servicios básicos | 300              |
| Internet          | 150              |

#### Costos de Personal
| Rol                  | Cantidad | Salario Mensual (S/.) | Duración (Meses) | Costo Total (S/.) |
|----------------------|----------|-------------------|-----------------|----------------|
| Desarrollador Backend | 1        | 1,200             | 2               | 2,400          |
| Desarrollador Frontend | 1        | 1,200             | 2               | 2,400          |

#### Costos Totales
| Categoría           | Costo Total (S/.) |
|--------------------|----------------|
| Costos Generales  | 2,600          |
| Costos Operativos | 900            |
| Costos de Personal | 4,800          |
| **Total**         | **8,300**      |

---

## 7. Conclusiones
- Beneficios esperados en la administración de clínicas veterinarias.
- Impacto positivo en la eficiencia y reducción de errores administrativos.
- Potencial de escalabilidad y mejoras futuras.

---

## 8. Recomendaciones
- Sugerencias para la optimización del sistema a largo plazo.
- Evaluación periódica de la funcionalidad y rendimiento.

---

## 9. Bibliografía
- Smith, J. (2020). *Veterinary Management Systems: A Digital Approach*. Springer. DOI: 10.1007/s00134-020-06134
- Brown, L. & White, K. (2019). *Technological Advancements in Animal Healthcare*. Elsevier. DOI: 10.1016/j.vet.2019.05.012
- World Health Organization (2021). *Digital Innovations in Veterinary Practice*. WHO Press. Available at: WHO Publications

---

## 10. Anexos

### Anexo 01: Informe de Factibilidad
#### Factibilidad Económica

### Anexo 02: Documento de Visión
**Propósito:**
El presente documento describe la planificación y visión del _"Sistema Web de Gestión Veterinaria para Mascotas"_. Este proyecto busca detallar las oportunidades de negocio, las necesidades de los usuarios y las características clave del producto.

**Alcance:**
- Registro de usuarios y mascotas.
- Programación y gestión de citas veterinarias.
- Notificaciones automáticas de recordatorio.
- Almacenamiento y consulta de historiales médicos de mascotas.

### Anexo 03: Documento SRS
#### Diagrama de Casos de Uso

**Escenario de Caso de Uso: Registrar Usuario**
| Caso de Uso       | Registrar Usuario |
|------------------|-----------------|
| Actor Principal  | Usuario         |
| Precondición    | No estar registrado |
| Flujo Principal | 1. El usuario ingresa datos <br> 2. El sistema valida <br> 3. Se confirma registro |
| Flujo Alternativo | Si falta información, se muestra error |
| Postcondición   | Usuario registrado |

---
