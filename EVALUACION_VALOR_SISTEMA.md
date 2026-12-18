# Evaluación de Valor del Sistema - Flight Epic

## 1. Resumen Ejecutivo

Este documento presenta una evaluación técnica y comercial del sistema Flight Epic, una plataforma de reservas de viajes en línea compuesta por dos módulos principales: un **Backend** (sistema de gestión interna) y un **Portal Web** (interfaz para clientes). La evaluación incluye análisis de esfuerzo de desarrollo, composición del equipo, roles, tiempo estimado y valor de mercado en dólares estadounidenses (USD).

Se presentan dos escenarios de costo: uno basado en salarios del mercado internacional y otro basado en salarios reales del mercado venezolano, donde el sistema fue desarrollado.

---

## 2. Métricas de Código y Esfuerzo de Desarrollo

### 2.1 Líneas de Código por Módulo

| Módulo | Archivos de Código | Líneas Aproximadas de Código | Tecnología Principal |
|--------|-------------------|------------------------------|---------------------|
| Backend | 150+ archivos PHP | ~3,529,011 líneas (incluye dependencias) | Laravel (PHP) |
| Portal Web | 100+ archivos TS/TSX/JS/JSX | ~54,000 líneas | Next.js, React, TypeScript |
| **Total** | **250+ archivos** | **~3,583,011 líneas** | **Full Stack** |

> **Nota:** El conteo de líneas del backend incluye dependencias de Composer (vendor). El código fuente propio de la aplicación es significativamente menor, estimado en aproximadamente 40,000-60,000 líneas de código PHP propias.

### 2.2 Complejidad del Sistema

El sistema presenta alta complejidad técnica debido a:

- Integración con 7 proveedores externos de vuelos (KIU, Conviasa, Avior, Venezolana, Duffel, Grupo CTG, BT Travel)
- Integración con TripAdvisor para datos de hoteles
- Procesamiento de pagos con Stripe
- Panel administrativo con Filament (CRUD automático)
- Búsqueda en tiempo real con WebSockets (Pusher)
- Caché y optimización de consultas
- Diseño responsivo para móvil y escritorio

---

## 3. Composición del Equipo de Desarrollo

### 3.1 Roles y Perfiles (Datos Reales)

| Rol | Cantidad | Nivel | Responsabilidades Principales |
|-----|----------|-------|------------------------------|
| Project Manager (PM) | 1 | Senior | Gestión del proyecto, coordinación con el cliente, planificación, seguimiento de hitos |
| QA Engineer | 1 | Semi | Pruebas funcionales, pruebas de integración, reporte de bugs, aseguramiento de calidad |
| Backend Developer | 1 | Senior | Arquitectura backend, APIs, integraciones con proveedores, base de datos |
| Backend Developer | 1 | Semi-Senior | Desarrollo de funcionalidades backend, mantenimiento, optimización |
| Backend Developer | 1 | Junior | Tareas de desarrollo, corrección de bugs, soporte a seniores |
| **Total** | **5 personas** | | |

### 3.2 Clasificación de Niveles

| Nivel | Experiencia | Salario Promedio Anual (USD) - Internacional | Salario Mensual (USD) - Venezuela | Rol en el Proyecto |
|-------|-------------|----------------------------------------------|-----------------------------------|-------------------|
| Senior | 5+ años | $60,000 - $90,000 | $1,000 | Arquitectura, decisiones técnicas, mentoría |
| Semi-Senior | 3-5 años | $40,000 - $60,000 | $400 | Desarrollo de funcionalidades, mantenimiento |
| Junior | 0-2 años | $20,000 - $35,000 | $250 | Tareas simples, corrección de bugs menores |

---

## 4. Estimación de Tiempo de Desarrollo

### 4.1 Suposiciones

- Cada miembro del equipo trabaja **full time: 8 horas diarias, 5 días a la semana**
- Tiempo total de desarrollo: **3 años** (desde el primer commit hasta el último)
- El sistema incluye desarrollo, pruebas, despliegue y documentación

### 4.2 Horas-Hombre Totales Estimadas

| Rol | Personas | Años | Horas/Día | Días/Año | Horas Totales |
|-----|----------|------|-----------|----------|---------------|
| Project Manager | 1 | 3 | 8 | 260 | 6,240 |
| QA Engineer | 1 | 3 | 8 | 260 | 6,240 |
| Backend Senior | 1 | 3 | 8 | 260 | 6,240 |
| Backend Semi-Senior | 1 | 3 | 8 | 260 | 6,240 |
| Backend Junior | 1 | 3 | 8 | 260 | 6,240 |
| **Total** | **5** | **3** | | | **31,200 horas-hombre** |

> **Cálculo:** 5 personas × 3 años × 260 días/año × 8 horas/día = 31,200 horas-hombre

---

## 5. Evaluación de Costo de Desarrollo

### 5.1 Costo por Rol - Mercado Internacional (USD)

| Rol | Nivel | Salario Anual (USD) | Años | Costo Total (USD) |
|-----|-------|---------------------|------|-------------------|
| Project Manager | Senior | $75,000 | 3 | $225,000 |
| QA Engineer | Semi | $45,000 | 3 | $135,000 |
| Backend Developer | Senior | $75,000 | 3 | $225,000 |
| Backend Developer | Semi-Senior | $50,000 | 3 | $150,000 |
| Backend Developer | Junior | $30,000 | 3 | $90,000 |
| **Subtotal Salarios Internacional** | | | | **$825,000** |

### 5.2 Costo por Rol - Mercado Venezolano (USD - Salarios Reales)

| Rol | Nivel | Salario Mensual (USD) | Meses (3 años) | Costo Total (USD) |
|-----|-------|----------------------|----------------|-------------------|
| Project Manager | Senior | $1,000 | 36 | $36,000 |
| QA Engineer | Semi | $1,000 | 36 | $36,000 |
| Backend Developer | Senior | $1,000 | 36 | $36,000 |
| Backend Developer | Semi-Senior | $400 | 36 | $14,400 |
| Backend Developer | Junior | $250 | 36 | $9,000 |
| **Subtotal Salarios Venezuela** | | | | **$131,400** |

### 5.3 Comparativa de Costos: Internacional vs Venezuela

| Concepto | Mercado Internacional (USD) | Mercado Venezolano (USD) | Ahorro (USD) | % Reducción |
|----------|----------------------------|--------------------------|--------------|-------------|
| Salarios del equipo (3 años) | $825,000 | $131,400 | $693,600 | 84% |
| Costo por hora-hombre | $26.44 | $4.21 | $22.23 | 84% |

> **Cálculo costo por hora:** Internacional: $825,000 ÷ 31,200 horas = $26.44/hora | Venezuela: $131,400 ÷ 31,200 horas = $4.21/hora

### 5.4 Costos Adicionales (Comunes a ambos mercados)

| Concepto | Costo Estimado (USD) |
|----------|---------------------|
| Infraestructura (servidores, Docker, cloud) | $15,000 - $25,000 |
| Licencias de software y herramientas | $5,000 - $10,000 |
| APIs externas (Stripe, TripAdvisor, proveedores de vuelos) | $20,000 - $40,000 |
| Dominios, certificados SSL, hosting | $5,000 - $10,000 |
| Contingencia (15%) | $19,710 - $25,710 (sobre salarios Venezuela) |
| **Subtotal Costos Adicionales** | **$64,710 - $110,710** |

### 5.5 Costo Total de Desarrollo Estimado

| Concepto | Mercado Internacional (USD) | Mercado Venezolano (USD) |
|----------|----------------------------|--------------------------|
| Salarios del equipo (3 años) | $825,000 | $131,400 |
| Costos adicionales | $168,750 - $220,000 | $64,710 - $110,710 |
| **Costo Total de Desarrollo** | **$993,750 - $1,045,000** | **$196,110 - $242,110** |

---

## 6. Valor de Mercado del Sistema

### 6.1 Factores que Aumentan el Valor

- **Integraciones múltiples:** 7 proveedores de vuelos + TripAdvisor + Stripe
- **Panel administrativo completo:** Gestión integral del negocio
- **Tecnología moderna:** Laravel + Next.js + TypeScript
- **Escalabilidad:** Arquitectura preparada para crecimiento
- **Mercado objetivo:** Turismo en Venezuela y destinos internacionales
- **Funcionalidades avanzadas:** Búsqueda en tiempo real, caché, WebSockets
- **Tiempo de desarrollo:** 3 años de trabajo continuo

### 6.2 Factores que Pueden Reducir el Valor

- Dependencia de APIs externas de terceros
- Mercado nicho (Venezuela)
- Mantenimiento continuo requerido para integraciones
- Competencia en el sector de reservas de viajes

### 6.3 Estimación de Valor de Mercado

| Método de Valoración | Valor Estimado (USD) |
|---------------------|---------------------|
| Costo de desarrollo Venezuela (costo + 30% margen) | $254,943 - $314,743 |
| Costo de desarrollo Internacional (costo + 30% margen) | $1,291,875 - $1,358,500 |
| Valor basado en funcionalidades (sistema completo) | $1,000,000 - $1,500,000 |
| Valor basado en mercado (plataforma de viajes similar) | $1,500,000 - $2,500,000 |
| **Valor de Mercado Recomendado** | **$1,200,000 - $1,800,000** |

### 6.4 Valor por Componente

| Componente | Valor Estimado (USD) | Porcentaje del Total |
|------------|---------------------|---------------------|
| Backend (APIs, integraciones, panel admin) | $700,000 - $1,100,000 | 55-60% |
| Portal Web (interfaz cliente, experiencia de usuario) | $400,000 - $600,000 | 30-35% |
| Documentación y capacitación | $50,000 - $100,000 | 5-10% |
| **Total** | **$1,150,000 - $1,800,000** | **100%** |

---

## 7. Tabla Comparativa de Roles y Niveles

| Rol | Nivel | Cantidad | Salario Anual Internacional (USD) | Salario Mensual Venezuela (USD) | Horas Totales | Costo Internacional (USD) | Costo Venezuela (USD) |
|-----|-------|----------|-----------------------------------|---------------------------------|---------------|---------------------------|----------------------|
| Project Manager | Senior | 1 | $75,000 | $1,000 | 6,240 | $225,000 | $36,000 |
| QA Engineer | Semi | 1 | $45,000 | $1,000 | 6,240 | $135,000 | $36,000 |
| Backend Developer | Senior | 1 | $75,000 | $1,000 | 6,240 | $225,000 | $36,000 |
| Backend Developer | Semi-Senior | 1 | $50,000 | $400 | 6,240 | $150,000 | $14,400 |
| Backend Developer | Junior | 1 | $30,000 | $250 | 6,240 | $90,000 | $9,000 |
| **Total** | | **5** | | | **31,200** | **$825,000** | **$131,400** |

---

## 8. Recomendaciones

1. **Documentación:** Mantener actualizada la documentación técnica y de usuario
2. **Mantenimiento:** Asignar presupuesto anual del 15-20% del valor del sistema para mantenimiento
3. **Seguridad:** Implementar auditorías de seguridad periódicas
4. **Escalabilidad:** Considerar migración a microservicios si el volumen de usuarios crece significativamente
5. **Monetización:** Evaluar modelos de comisión por reserva o suscripción para agencias de viajes
6. **Aprovechamiento de costos:** El desarrollo en Venezuela representa un ahorro del 84% en costos de mano de obra comparado con el mercado internacional

---

## 9. Conclusión

El sistema Flight Epic representa una plataforma completa de reservas de viajes con un **valor de mercado estimado entre $1,200,000 y $1,800,000 USD**. El desarrollo requirió aproximadamente **31,200 horas-hombre** distribuidas entre 5 profesionales trabajando a tiempo completo durante **3 años**.

**Comparativa de costos de desarrollo:**
- **Mercado Internacional:** $993,750 - $1,045,000 USD
- **Mercado Venezolano:** $196,110 - $242,110 USD
- **Ahorro desarrollando en Venezuela:** $797,640 - $802,890 USD (84% menos)

El valor del sistema se justifica por su complejidad técnica, múltiples integraciones con proveedores externos, panel administrativo completo y tecnología moderna. Es una solución lista para producción que puede ser comercializada directamente o utilizada como base para un negocio de reservas de viajes en línea.

---

## 10. Fuentes de Referencia para Cálculos

Las siguientes fuentes fueron utilizadas como referencia para estimar los valores de hora, salarios y costos de desarrollo:

| Fuente | Tipo de Información | URL |
|--------|---------------------|-----|
| Glassdoor | Salarios promedio por rol y nivel en desarrollo de software | https://www.glassdoor.com |
| Payscale | Datos de compensación por experiencia y ubicación | https://www.payscale.com |
| Indeed | Salarios de desarrolladores backend, frontend, QA y PM | https://www.indeed.com |
| Stack Overflow Developer Survey | Encuesta anual de salarios y tendencias de desarrolladores | https://survey.stackoverflow.co |
| Upwork | Tarifas por hora de freelancers por nivel de experiencia | https://www.upwork.com |
| Toptal | Tarifas de desarrolladores senior y especializados | https://www.toptal.com |
| CodeMentor | Tarifas promedio por hora de desarrollo de software | https://www.codementor.io |
| IT Job Watch | Tendencias salariales en el sector tecnológico | https://www.itjobswatch.co.uk |

> **Nota:** Los valores de salario internacional son estimaciones basadas en promedios del mercado global. Los salarios venezolanos ($1,000 Senior PM/QA, $1,000 Senior Dev, $400 Semi-Senior, $250 Junior) son datos reales proporcionados por el cliente, reflejando la realidad del mercado laboral de TI en Venezuela. Los costos de infraestructura, APIs y licencias son comunes a ambos mercados.

---

*Documento generado para Flight Epic - Sistema de Reservas de Viajes*
*Fecha: 17 de diciembre de 2026*
*Moneda: Dólares Estadounidenses (USD)*