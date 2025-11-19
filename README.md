# Creación de Casos de Prueba con MCP Azure DevOps

<div align="center">
  <img src="https://img.icons8.com/fluency/96/artificial-intelligence.png" alt="AI Icon" width="64" height="64">
</div>

Herramientas para crear casos de prueba automáticamente desde tus Historias de Usuario usando GitHub Copilot y Azure DevOps.

## ¿Qué hace esto?

Te ayuda a crear casos de prueba de forma rápida y organizada. Solo necesitas darle el ID de una Historia de Usuario y automáticamente:

- Lee y analiza tu Historia de Usuario
- Crea casos de prueba completos con pasos detallados
- Los guarda directamente en Azure DevOps
- Los organiza en tu Test Suite
- Los vincula con la Historia de Usuario

## ¿Qué obtienes?

- Casos de prueba listos para ejecutar
- Pasos detallados en cada caso
- Todo organizado en Azure DevOps
- Menos tiempo creando casos manualmente
- Cobertura completa de la funcionalidad

## Cómo instalarlo

**Importante:** Debes descargar toda la carpeta, no archivos sueltos.

### Si no sabes usar Git (más fácil):

1. Ve a la página del proyecto en GitHub
2. Haz clic en el botón verde "Code"
3. Selecciona "Download ZIP"
4. Descomprime el archivo
5. Copia la carpeta `.github` a tu proyecto de VS Code

### Si ya usas Git:

```bash
git clone <URL-del-repositorio>
cd copilotQA
cp -r .github ../tu-proyecto/
```

## Cómo usarlo

1. Abre GitHub Copilot Chat en VS Code
2. Escribe algo como: "Crear casos de prueba para HU 12345"
3. Copilot analizará la Historia de Usuario
4. Te mostrará los casos propuestos
5. Si te gustan, dile "sí" y los creará en Azure DevOps

## Qué necesitas tener

- VS Code con GitHub Copilot activado
- Acceso a Azure DevOps
- **MCP de Azure DevOps instalado** (importante)

## Instalar MCP de Azure DevOps

Esto es necesario para que Copilot pueda conectarse con Azure DevOps:

**Guía de instalación:** https://github.com/mcp/microsoft/azure-devops-mcp

**Video tutorial:** https://www.youtube.com/watch?v=EUmFM6qXoYk

Una vez instalado el MCP, ya puedes usar las herramientas para crear casos de prueba automáticamente.