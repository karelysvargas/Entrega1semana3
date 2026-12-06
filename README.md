<img width="1465" height="2268" alt="image" src="https://github.com/user-attachments/assets/3daf0e37-9b8a-4d9f-ba26-e01cd8315c83" />
**Conexión exitosa desde el equipo de María Lizarazo. Prueba de integración continua con Jenkins y GitHub realizada correctamente.**

## Integración Continua (GitHub Actions)

Como plan alterno de integración continua en la nube para **Healthy Breakfast App** (Entrega 3 – Grupo 13), se configuró un flujo automatizado en **GitHub Actions** mediante el archivo `.github/workflows/ci.yml`.

En cada `push` sobre `main`, `develop` o ramas `feature/**`, así como en cada `Pull Request` hacia `main` y mediante ejecución manual (`workflow_dispatch`), el pipeline valida automáticamente sobre Ubuntu 22.04 y Node.js 22:

- Instalación de dependencias (`npm install`)
- Validación estática de TypeScript (`npm run lint`)
- Compilación de producción con Vite (`npm run build`)

> Prueba de validación de rama y Pull Request realizada desde Visual Studio Code mediante flujo *Branch Build Flow* y *Pull Request Build Flow*.
