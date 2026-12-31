# Crear un workflow de GitHub Actions

Un workflow automatiza tareas del repositorio, como compilar un paquete cuando se actualiza una rama o se abre un pull request. KebianOS usa workflows de GitHub Actions para compilar paquetes Debian en un contenedor Debian 13 y guardar los `.deb` como artefactos.

## 1. Crear el archivo

En el repositorio, crea `.github/workflows/build.yml`. GitHub detecta automáticamente los archivos YAML de esa carpeta. Un workflow básico declara cuándo se ejecuta (`on`), el trabajo (`jobs`) y sus pasos (`steps`):

```yaml
name: Debian 13 Build

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    name: Compilar en Debian 13
    runs-on: ubuntu-latest
    container:
      image: debian:13
    steps:
      - name: Descargar el repositorio
        uses: actions/checkout@v5

      - name: Preparar herramientas
        run: |
          apt-get update
          apt-get install -y build-essential devscripts debhelper curl jq

      - name: Compilar
        run: make build
```

`push` ejecuta el workflow al subir cambios a `main`; `pull_request` lo ejecuta al crear o actualizar un pull request dirigido a `main`; `workflow_dispatch` permite iniciarlo manualmente desde la pestaña **Actions**. Ajusta las herramientas y el comando de compilación a cada proyecto.

## 2. Guardar el webhook como secreto

No escribas la URL del webhook directamente en el YAML, el código ni los logs. En GitHub, abre **Settings → Secrets and variables → Actions → New repository secret** y crea:

- **Name:** `DISCORD_WORKFLOW_WEBHOOK`
- **Secret:** la URL privada del webhook de Discord

También se puede crear como secreto de organización, dando acceso explícito a los repositorios que lo necesitan. Un webhook es una credencial: no lo publiques ni lo incluyas en un commit. Los workflows de pull requests desde forks no reciben secretos; en ese caso el paso de notificación de abajo se omite.

## 3. Añadir la notificación de Discord

Agrega este paso **al final de `steps`**, después de compilar y subir artefactos. `if: always()` hace que GitHub intente enviar el aviso aunque falle un paso anterior. El estado exitoso usa verde; los demás estados usan rojo. Si el secreto no está configurado, la notificación se omite sin cambiar el resultado del build.

El contenedor Debian 13 debe tener `jq` y `curl` instalados en un paso anterior, como en el ejemplo de arriba.

```yaml
      - name: Avisar a Discord
        if: always()
        env:
          DISCORD_WEBHOOK: ${{ secrets.DISCORD_WORKFLOW_WEBHOOK }}
          STATUS: ${{ job.status }}
        run: |
          set -euo pipefail
          if [ -z "$DISCORD_WEBHOOK" ]; then
            echo "DISCORD_WORKFLOW_WEBHOOK no está configurado; se omite aviso"
            exit 0
          fi
          if [ "$STATUS" = "success" ]; then
            COLOR=3066993; ICON="✅"
          else
            COLOR=15158332; ICON="❌"
          fi
          jq -n \
            --arg title "$ICON $GITHUB_WORKFLOW" \
            --arg repo "$GITHUB_REPOSITORY" \
            --arg branch "$GITHUB_REF_NAME" \
            --arg actor "$GITHUB_ACTOR" \
            --arg url "$GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID" \
            --argjson color "$COLOR" \
            '{embeds: [{title: $title, url: $url, color: $color, fields: [
              {name: "Repo", value: $repo, inline: true},
              {name: "Rama", value: $branch, inline: true},
              {name: "Por", value: $actor, inline: true}
            ]}]}' \
          | curl --fail --silent --show-error \
              -H "Content-Type: application/json" \
              -d @- "$DISCORD_WEBHOOK"
```

`jq` construye el JSON sin insertar manualmente valores del workflow y `curl --fail` devuelve error si Discord rechaza la petición. El aviso incluye el repositorio, la rama, quién inició la ejecución y un enlace al run.

## 4. Probarlo

1. Guarda y sube el workflow a GitHub.
2. Abre la pestaña **Actions** del repositorio y selecciona `Debian 13 Build`.
3. Comprueba el resultado de compilación y el mensaje en el canal de Discord.
4. Si el aviso no aparece, confirma que el secreto está definido y que el workflow puede acceder a él. No imprimas el valor del secreto para depurarlo.

Si GitHub muestra `action_required`, la ejecución está pendiente de autorización o aprobación en la configuración de Actions; todavía no significa que la compilación haya pasado o fallado.

## Workflows actuales de KebianOS

Actualmente, este patrón se usa en los workflows de [calamares-settings-kebianos](https://github.com/KebianOS-Fundation/calamares-settings-kebianos/blob/main/.github/workflows/build.yml) y [kebianos-desktop-common](https://github.com/KebianOS-Fundation/kebianos-desktop-common/blob/main/.github/workflows/build.yml).
