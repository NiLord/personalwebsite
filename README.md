# Sitio personal fernandogonzalez.dev

Este repositorio cuenta con la información necesaria para generar mi website personal.

## Despliegue en Raspberry Pi (`edge-net`)

El contenedor `web-fernando` no expone puertos al host: se conecta a la red Docker compartida **`edge-net`**, donde `edge-proxy` (gestionado en `valvis-pi`) enruta `fernandogonzalez.dev` y `www.fernandogonzalez.dev` con TLS de Cloudflare.

Para desplegar una nueva versión en la Pi, crea y publica un tag semántico (`vX.Y.Z`, por ejemplo `v1.0.0`): el workflow `.github/workflows/deploy-tag.yml` valida el compose y ejecuta `valvis-git-deploy personalwebsite` en el runner self-hosted.
