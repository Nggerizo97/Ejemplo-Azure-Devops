# 🚀 Ejemplo Azure DevOps - CI/CD Simplificado

Este es un ejemplo simplificado de un proyecto NestJS con CI/CD en Azure DevOps.

## 📋 Características

- ✅ Pipeline de CI/CD con Azure Pipelines
- ✅ Build automático con tests
- ✅ Deploy automático a Kubernetes
- ✅ Integración con Pull Requests
- ✅ Dockerfile optimizado
- ✅ Health checks

## 🏗️ Estructura del Pipeline

### Build Stage
- Instala dependencias
- Compila TypeScript
- Ejecuta tests unitarios
- Genera reportes de cobertura
- Construye imagen Docker

### Deploy Stage
- Se ejecuta solo en la rama `trunk`
- Publica imagen Docker
- Despliega en Kubernetes
- Valida el deployment

## 🔀 Flujo de Trabajo con Ramas

### 1. Crear una rama feature
```bash
git checkout -b feature/nueva-funcionalidad
# Hacer cambios
git add .
git commit -m "feat: añadir nueva funcionalidad"
git push origin feature/nueva-funcionalidad
```

### 2. Crear Pull Request
- Ve a Azure DevOps
- Crea un PR de `feature/nueva-funcionalidad` → `trunk`
- El pipeline se ejecutará automáticamente
- Revisa los resultados del build

### 3. Merge a trunk
- Una vez aprobado el PR, hacer merge
- Se ejecutará el pipeline completo incluyendo deploy
- La aplicación se desplegará automáticamente

## 🚀 Ejecutar Localmente

```bash
# Instalar dependencias
npm install

# Desarrollo
npm run start

# Build
npm run build

# Tests
npm test

# Docker
docker build -t ejemplo-azure-devops .
docker run -p 3000:3000 ejemplo-azure-devops
```

## 📊 Endpoints

- `GET /` - Mensaje de bienvenida
- `GET /health` - Health check

## 🔧 Configuración en Azure DevOps

### Requisitos
1. Crear un proyecto en Azure DevOps
2. Conectar el repositorio
3. Crear Service Connections para:
   - Docker Registry (ACR)
   - Kubernetes Cluster
4. Crear environment "desarrollo"

### Variables del Pipeline
- `component-name`: Nombre del componente
- `nodejs-version`: Versión de Node.js

## 📝 Notas

Este es un ejemplo educativo que demuestra:
- Configuración básica de pipelines de Azure DevOps
- Integración CI/CD
- Gestión de ramas y merges
- Deploy automatizado

Para producción, considera agregar:
- Tests más robustos
- Múltiples ambientes (dev, qa, prod)
- Aprobaciones manuales
- Rollback automático
- Monitoreo y logging
```

## 🎯 Diferencias con el Repositorio Original

### ❌ Eliminado del original:
- Múltiples módulos complejos (application, debugger, graph, merge, node, etc.)
- Configuración de Secret Manager
- Múltiples guards y decoradores
- Configuración de múltiples bases de datos
- Tests de aceptación y smoke tests (Gradle)
- Configuración compleja de Artifactory
- Múltiples archivos de Kubernetes
- Dependencias AWS (DynamoDB, Lambda, S3)
- Configuración de autenticación Azure AD

### ✅ Mantenido:
- Estructura básica de NestJS
- Pipeline de Azure DevOps con build y deploy
- Dockerfile
- Configuración de Kubernetes básica
- Tests unitarios
- Cobertura de código
- Gestión de ramas (trunk/feature)

## 🔄 Configurar en Azure DevOps

### Paso 1: Crear el repositorio
```powershell
cd $HOME\OneDrive\Escritorio\ejemplo-azure-devops
git init
git add .
git commit -m "Initial commit: ejemplo simplificado"
```

### Paso 2: Conectar con Azure DevOps
1. Ve a Azure DevOps → Repos → Files
2. Copia la URL del repositorio remoto
3. Ejecuta:
```powershell
git remote add origin <URL-DEL-REPO>
git push -u origin main
```

### Paso 3: Configurar el Pipeline
1. Ve a Pipelines → New Pipeline
2. Selecciona "Azure Repos Git"
3. Selecciona tu repositorio
4. Selecciona "Existing Azure Pipelines YAML file"
5. Elige `/azure-pipelines.yml`
6. Haz clic en "Run"

### Paso 4: Probar el flujo de trabajo
```powershell
# Crear rama feature
git checkout -b feature/test
echo "# Test" >> README.md
git add .
git commit -m "test: probar pipeline"
git push origin feature/test
```

En Azure DevOps:
1. Ve a Repos → Pull Requests
2. Crea un nuevo PR de `feature/test` → `main`
3. Observa que el pipeline se ejecuta automáticamente
4. Una vez completado, aprueba y haz merge
5. Verifica que se ejecuta el deploy automático

## 📊 Resultado Final

El repositorio simplificado tendrá aproximadamente:
- **~10 archivos** (vs ~100+ del original)
- **~500 líneas de código** (vs ~10,000+ del original)
- **Tiempo de build: ~2-3 min** (vs ~10-15 min del original)
- **Fácil de entender y demostrar**

## 💡 Casos de Uso del Ejemplo

Este ejemplo es perfecto para:
- 📚 Demos y presentaciones de Azure DevOps
- 🎓 Formación y capacitación de equipos
- 🧪 Pruebas de concepto (POC)
- 📖 Documentación y tutoriales
- 🔍 Debugging de pipelines

## 🎓 Conceptos Demostrados

✅ **CI/CD**
- Build automático
- Tests automáticos
- Deploy automático

✅ **Gestión de Ramas**
- Feature branches
- Pull Requests
- Merge a trunk

✅ **Stages y Jobs**
- Build stage
- Deploy stage
- Condicionales

✅ **Artifacts**
- Publicación de resultados
- Cobertura de código
- Imágenes Docker

✅ **Kubernetes**
- Deployments
- Services
- Health checks

---

## 🚀 ¡Listo para usar!

Con esta estructura simplificada, tendrás un ejemplo completo y funcional que demuestra todos los conceptos clave de Azure DevOps sin la complejidad del proyecto original.