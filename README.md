# Agente de Dropshipping (Colombia)

Embudo: producto ganador (DROPI) → video con IA (Higgsfield) → Meta Ads → Shopify → WhatsApp → pedido en DROPI → reporte.

## Instalación en Windows (D:\Documentos\DROPSHIPPING)
1. Instala la app de escritorio de Claude (claude.ai/download) y Git (git-scm.com).
2. En PowerShell:
   ```
   cd D:\Documentos
   git clone -b claude/elegant-planck-5hy6uy https://github.com/santiparraiaclaude-stack/DROPSHIPPING.git
   ```
3. Abre Claude → Claude Code → abrir carpeta `D:\Documentos\DROPSHIPPING`.
4. Configuración → Conectores: conecta DROPI y Higgsfield (y Canva).
5. Opcional para editar videos en el PC: Python (python.org, marcar "Add to PATH"), `winget install Gyan.FFmpeg`, `pip install pillow numpy edge-tts`.
6. Opcional: activa Claude in Chrome para revisar la Biblioteca de Anuncios de Meta y Mastershop.

## Agentes (.claude/agents)
| Agente | Para qué |
|---|---|
| buscador-productos | Productos ganadores en DROPI + tendencias + margen |
| creador-videos | Anuncios 9:16 con Higgsfield (Kling, ElevenLabs) y edición |
| meta-ads | Campañas, textos, reglas de escalado (nunca gasta sin aprobación) |
| shopify | Fichas de producto y CSV de importación |
| whatsapp-ventas | Guiones de venta, objeciones y confirmación de pedidos |

## Comandos (.claude/commands)
`/producto-ganador`, `/video-producto <producto>`, `/campana-meta <producto y presupuesto>`, `/reporte-ventas`

## Carpetas
- `productos/` estudios de mercado, catálogo DROPI con márgenes, referencias TikTok
- `anuncios/` videos finales
- `herramientas/` programas de voz y edición de video
- `shopify/`, `whatsapp/` salidas de esos agentes

## Actualizar
`git pull` para traer cambios; pídele a Claude "sube los cambios a GitHub" para guardar.
