# Soc_Project
# Mini-SOC: Automatizado de Triaje y Respuesta (SOAR)

Laboratorio práctico desarrollado desde cero para simular y automatizar las tareas de triaje inicial (Nivel 1) de un Centro de Operaciones de Seguridad (SOC). 

El objetivo del proyecto es reducir la fatiga de alertas y el tiempo de respuesta (MTTR) ante correos sospechosos e indicadores de compromiso (IoCs), combinando procesamiento local seguro en Python, orquestación de flujos con **n8n** y aislamiento de red mediante **Docker**.

---

## Planteamiento y Arquitectura

La infraestructura está diseñada bajo principios de mínimo privilegio y aislamiento de red, evitando exponer servicios internos directamente a internet o subir archivos confidenciales a plataformas públicas:

1. **Red Virtual Aislada (`soc-network`):** Red bridge dedicada en Docker (`172.18.0.0/16`) que funciona como una LAN interna para que los contenedores se comuniquen entre sí sin abrir puertos en el router ni exponer el puerto de administración de `n8n` (`5678`) en el host.
2. **Orquestación SOAR (`n8n-soc`):** Contenedor encargado de recibir las alertas, extraer indicadores (hashes, URLs, IPs), consultar fuentes de Threat Intelligence (como VirusTotal API) y estructurar un veredicto técnico.
3. **Acceso Seguro (`cloudflared-tunnel`):** Contenedor con Cloudflare Tunnel que establece una conexión saliente cifrada para recibir tráfico HTTPS (webhooks) hacia `n8n-soc` sin necesidad de reglas de port-forwarding.
4. **Ingesta y Triaje Local (`Python`):** Scripts locales encargados de calcular hashes **SHA-256** de archivos adjuntos antes de realizar consultas externas, garantizando que ningún archivo crudo ni dato sensible salga del entorno.

```text
[ Archivo / Correo Sospechoso ]
               │
               ▼
   [ Script Local en Python ] ──► Extrae IoCs y calcula SHA-256 (sin subir el archivo)
               │
               ▼ (HTTPS vía Cloudflare Tunnel)
   ┌─────────────────────── soc-network (Docker LAN) ───────────────────────┐
   │                                                                        │
   │   [ cloudflared-tunnel ] ──────► [ n8n-soc (Orquestación SOAR) ]       │
   │                                         │                              │
   └─────────────────────────────────────────┼──────────────────────────────┘
                                             ▼ (Consulta saliente HTTPS)
                              [ Threat Intelligence (VirusTotal) ]
                                             │
                                             ▼
                              [ Veredicto y Alerta Estructurada ]
