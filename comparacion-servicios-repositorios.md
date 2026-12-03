# Comparación de servicios de repositorios y CI/CD

## GitHub (GitHub Actions)

GitHub es el servicio de repositorios más usado. Su herramienta de automatización es GitHub Actions, que viene integrada en el mismo sitio. Los workflows se escriben en YAML dentro de la carpeta .github/workflows/ y se ejecutan en máquinas que ofrece GitHub o en una computadora propia.

## GitLab (GitLab CI/CD)

GitLab es un servicio de repositorios muy parecido a GitHub. Su herramienta es GitLab CI/CD y también viene integrada. La configuración se escribe en YAML en un solo archivo llamado .gitlab-ci.yml en la raíz del proyecto. Las tareas se ejecutan con GitLab Runner. Una ventaja es que GitLab se puede instalar en un servidor propio, por lo que lo usan empresas y escuelas que quieren tener todo en casa.

## Azure DevOps (Azure Pipelines)

Azure DevOps es la plataforma de Microsoft. Guarda repositorios con Azure Repos y automatiza con Azure Pipelines. La configuración se escribe en YAML en un archivo llamado azure-pipelines.yml, aunque también tiene un editor visual. Azure Pipelines puede trabajar con repositorios de GitHub, no solo con los de Azure. Actualmente Microsoft recomienda mover los repositorios a GitHub y seguir usando Azure Pipelines si se necesita.

## CircleCI

CircleCI no guarda repositorios; solo es un servicio de automatización en la nube. Se conecta a un repositorio de GitHub, GitLab o Bitbucket y se ejecuta cada vez que hay cambios. La configuración se escribe en YAML en el archivo .circleci/config.yml. Tiene piezas reutilizables llamadas orbs, parecidas a las actions de GitHub.

## Jenkins

Jenkins tampoco guarda repositorios. Es un programa gratuito y de código abierto que se instala y se mantiene en un servidor propio. Es la herramienta más antigua de esta lista y era la forma habitual de hacer CI antes de que existiera GitHub Actions. La tubería se escribe en un archivo llamado Jenkinsfile usando Groovy, no YAML. Se le agregan funciones con plugins. Da mucho control, pero hay que configurarlo y actualizarlo a mano.

## Tabla comparativa

| Servicio | ¿Guarda repositorios? | Herramienta de CI/CD | Archivo de configuración | Lenguaje | ¿Dónde se ejecuta? |
|----------|----------------------|----------------------|--------------------------|----------|--------------------|
| **GitHub** | Sí | GitHub Actions | .github/workflows/*.yml | YAML | Nube de GitHub o computadora propia |
| **GitLab** | Sí | GitLab CI/CD | .gitlab-ci.yml | YAML | Nube de GitLab o servidor propio |
| **Azure DevOps** | Sí (Azure Repos) | Azure Pipelines | azure-pipelines.yml | YAML o editor visual | Nube de Microsoft o computadora propia |
| **CircleCI** | No | CircleCI | .circleci/config.yml | YAML | Nube de CircleCI o computadora propia |
| **Jenkins** | No | Jenkins | Jenkinsfile | Groovy | Servidor propio |

## Equivalencia de conceptos

| GitHub Actions | GitLab CI/CD | Azure Pipelines | CircleCI | Jenkins |
|----------------|--------------|-----------------|----------|---------|
| **Workflow** | Pipeline | Pipeline | Workflow | Pipeline |
| **Job** | Job | Job | Job | Stage |
| **Step** | Script | Step | Step | Step |
| **Runner** | Runner | Agent | Executor | Agent |
| **Action** | Template / Component | Task | Orb | Plugin |
