# Lecciones Aprendidas (LESSONS.md)

## Lección 001: Ubicación del Workflow de GitHub Actions para APKs
- **Qué falló:** Los workflows de GitHub Actions dentro de subcarpetas (`workspace/apk-projects/.../.github/workflows/`) no se ejecutan automáticamente si el repo principal no los detecta en la raíz.
- **Arreglo:** Colocar siempre `build-apk.yml` en la raíz del repositorio principal (`.github/workflows/build-apk.yml`) usando `working-directory` para apuntar a la subcarpeta del proyecto Android.
- **Regla a seguir:** Mantener los workflows de CI/CD en la raíz del repositorio Git con su respectivo `working-directory`.
