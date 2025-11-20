---
description: 'Prompt para generar los casos de prueba necesarios a partir de una Historia de Usuario en Azure DevOps, con validación previa y progreso visual.'
agent: qa
tools: ['edit', 'search', 'new', 'Azure MCP/search', 'ado/*', 'changes']
---

# 🔄 Flujo de Ejecución Detallado

## Paso 1: Mostrar progreso del proceso
Al comenzar, muestra al usuario las tareas que se realizarán paso a paso.

## Paso 2: Buscar la Historia de Usuario
Obtiene todos los detalles de la Historia de Usuario desde Azure DevOps usando el ID proporcionado.

## Paso 3: Analizar y crear resumen completo
Revisa la historia y genera un análisis con estas 9 secciones:
1. **Contexto y Motivación:** Qué problema está solucionando
2. **Objetivo:** Qué resultado se busca lograr
3. **Alcance Funcional:** Qué incluye y qué no
4. **Usuarios/Roles:** Quién interactúa
5. **Criterios de Aceptación:** Formato Gherkin (Dado-Cuando-Entonces) para claridad
6. **Dependencias:** HUs relacionadas, componentes
7. **Validaciones Técnicas:** Restricciones, cálculos
8. **Riesgos/Consideraciones:** Puntos a validar
9. **Preguntas Abiertas:** Dudas detectadas

### PAso 3.1: Preguntar al usuario si desea responder las preguntas abiertas
```
¿Deseas responder las preguntas abiertas antes de continuar?
Opciones:
- 'sí' → Proporcionar respuestas y actualizar análisis
- 'no' → Continuar sin responder
```
**SI usuario dice 'sí':**
```Solicitar respuestas a cada pregunta abierta
Actualizar análisis con las respuestas proporcionadas
```
### Paso 3.2: Mostrar análisis completo al usuario
Presentar el análisis detallado generado para revisión.

**Si usuario dice 'no' en cualquier momento:**
```Continuar sin hacer cambios
```

## Paso 4: Generar Casos de Prueba Propuestos

**Cobertura obligatoria:**
- ✅ Flujo de navegación ("Cómo llegar")
- ✅ Todos los criterios de aceptación (formato Gherkin)
- ✅ Validaciones técnicas
- ✅ Errores comunes y casos de borde

**Nomenclatura de títulos:**
```
[Módulo] Producto: Funcionalidad — Detalle
```

**Módulos válidos:**
- Home, Availability, Availability summary, CheckOut, CheckOut summary, Confirmation, Admin, Report

**Rango:** Generar al menos un caso de cada tipo de validación (positivo, negativo, borde y técnico),
expandiendo hasta un máximo de 12 casos si los criterios de aceptación lo justifican.
En total, mantener entre 4 y 12 casos por HU, ajustando según la complejidad funcional.

## Paso 5: Mostrar Tabla de Casos Propuestos

**Formato obligatorio:**

### 📊 Casos de Prueba Propuestos ({N} casos)

| # | Título | Pasos | Tipo | Prioridad |
|---|--------|-------|------|-----------|

### Detalle de Steps (formato preview)

**Caso 1: [Admin] Header: Configuración**
1. Ingresar a agencia con credenciales válidas | Sistema permite acceso
2. Navegar a Agencia >> Estilos de página | Se despliega menú configuración
3. Seleccionar opción deseada | Opción se marca como seleccionada
4. Guardar configuración | Mensaje: "Configuración guardada exitosamente"

[... detalles de otros casos ...]

## Paso 6: ESPERAR APROBACIÓN DEL USUARIO (CRÍTICO)

**Preguntar explícitamente:**
```
¿Procedo a crear los {N} casos en Azure DevOps?

Opciones:
- 'sí' → Crear todos los casos
- 'no' → Cancelar operación
- 'ajusta [detalle]' → Modificar casos según indicación y volver a mostrar tabla
- 'solo [números]' → Crear solo casos específicos (ej: "solo 1,2,3,5")
```

**SI usuario dice 'no':**
```
Finalizar operación
```

**SI usuario dice 'ajusta':**
```
Modificar casos según indicación
Volver a mostrar tabla (Paso 5)
```

## Paso 7: Crear Casos en Azure DevOps
**Para cada caso aprobado:**

## Paso 8: Agregar Casos a Suite
**Resultado:**
```
✅ N test cases agregados a suite <SUITE_ID>
✅ Configuraciones asignadas: Web Google Chrome, Automated - WEB
```

## Paso 9: Resumen Final

### ✅ Resumen de Operación

### Test Cases Creados

##  Parámetros Requeridos

**SOLICITAR al usuario si no los proporciona:**
- **HU ID:** ID de la Historia de Usuario
- **Suite ID:** ID de la test suite (requirement-based suite)

**Opcionales:**
- **Proyecto:** (default: ultragroupla)
- **Test Plan ID:** (default: plan activo del sprint)

## 🎯 Objetivo

Crear casos de prueba completos basados en una Historia de Usuario, revisando con el usuario antes de guardarlos en Azure DevOps.

## 📥 Parámetros para Ejecución

Los valores específicos se solicitarán al usuario si no se proporcionan inicialmente.

Aspectos a tener en cuenta para la creación de los casos de prueba (ADAPTAR AL CONTEXTO DE LA HU):

Funcionales - Según funcionalidad principal:
- **Analizar la HU primero** para identificar la funcionalidad core
- Diseñar casos que cubran el comportamiento principal esperado
- Verificar elementos UI específicos de la funcionalidad
- Validar flujos normales del usuario

Validación - Según reglas de negocio:
- Identificar restricciones y validaciones específicas de la HU
- Casos de borde según los criterios de aceptación
- Validaciones de entrada según el contexto (autenticación, permisos, etc.)

Integración - Según dependencias:
- Identificar sistemas externos mencionados en la HU
- Casos de error para cada integración crítica
- Validación de transacciones de proceso completo cuando sea necesario

Realiza un proceso de análisis ANTES de crear casos:
1. **Leer completamente la HU** - Entender el contexto y objetivo
2. **Identificar criterios de aceptación** - Qué debe cumplir para ser aceptada
3. **Mapear dependencias** - Sistemas, APIs, servicios externos involucrados
4. **Definir escenarios principales** - Flujo normal + errores + casos límite
5. **Adaptar estructura de casos** según la complejidad y contexto específico

*** 📏 Cómo estructurar cada caso de prueba:
- **Pasos detallados:** Formato "Acción específica|Resultado esperado"
- **Prioridades basadas en impacto:** Crítico para el negocio = 1, Importante = 2, Nice-to-have = 3

*** ⚠️ IMPORTANTE: 
- **Adaptar los tipos de casos** según el contexto real de la funcionalidad
- **No usar casos genéricos** - cada HU tiene necesidades específicas de testing
- **Vincular todos los casos a la HU** con relación "related" a la historia de usuario
- **Sobre enumeración:** Mostrar numeración en tablas de revisión, pero NO enumerar títulos al crear en Azure DevOps
- **Realizar preguntas sobre la HU** si es necesario para clarificar detalles antes de crear los casos ya que estos deben tener los pasos de ejecución completos y adaptados al contexto.

## 📊 Resultado esperado:

✅ **Test plan creado/verificado** con estructura "Rocket_Stories_SP{X}-2025"  
✅ **Test suite creada** con naming "HU {ID}: {Título completo de la HU}"  
✅ **Casos de prueba adaptados al contexto** siguiendo metodología Rocket-ISTQB:
   - Cantidad y tipos según complejidad de la HU
   - Funcionales: Cubrir comportamiento core de la funcionalidad
   - Validación: Según reglas de negocio y criterios de aceptación
   - Integración: Según dependencias reales identificadas en la HU
✅ **Todos los casos vinculados** a la HU con relación "Related"  
✅ **Casos agregados a la suite** para organización y ejecución  
✅ **Estructura ISTQB completa** con pasos "Acción|Resultado esperado"  
✅ **Prioridades asignadas** según criticidad (1=Alta, 2=Media, 3=Baja)

### 🎖️ Calidad del resultado:
- **Trazabilidad bidireccional** entre HU y casos de prueba
- **Cobertura integral** de la funcionalidad (flujo normal + casos límite + errores)
- **Casos ejecutables** con pasos específicos y verificables
- **Organización clara** en Azure DevOps para el equipo