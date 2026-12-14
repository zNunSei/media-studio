# Media Studio (`media-studio`)

Suíte modular de produção visual, vídeo e distribuição multiplataforma para o Google Antigravity, dividida em três plugins temáticos sob `themes/` para ativação manual por tipo de entrega.

## Módulos temáticos (`themes/`)

| Módulo (`plugin.json`) | Nome exibido na UI | Skills incluídas | Foco principal |
|---|---|---|---|
| `media-artes-imagem` | `Mídia — Artes, Prompts & Marca` | `media-artes` | Engenharia de prompts fotográficos (anti-viés e física realista), integração com `image-generator`, carrosséis de 6 slides, identidade de marca e remoção de fundo (`rembg`/PhotoCraft) |
| `media-video` | `Mídia — Produção de Vídeo` | `video-director`, `short-video-studio` | Vídeos programáticos (Lemo-Opuscar 99 estilos, Manim, áudio), storyboard, linguagem de câmera e produção vertical 9:16 com FFmpeg/Remotion |
| `media-distribuicao` | `Mídia — Distribuição & Redes` | `social-distribution` | Otimização para YouTube, Instagram, TikTok e Shorts (CTR, thumbnails, capítulos, grade de 9 posts e legendas nativas) com gate de aprovação |

## Instalação

### Como submódulo do `agent-toolkit` (recomendado)

```powershell
git clone --recurse-submodules https://github.com/zNunSei/agent-toolkit.git C:\Agentes\agent-toolkit
cd C:\Agentes\agent-toolkit
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

O `setup.ps1` registra automaticamente cada subplugin de `plugins/media-studio/themes/` em `~/.gemini/config/plugins.json` com `"disabled": true` por padrão para ativação manual na UI do Antigravity.

### Uso independente

Clone `https://github.com/zNunSei/media-studio.git` e registre os diretórios de `themes/` em `~/.gemini/config/plugins.json`.

## Licença

Distribuído sob as licenças MIT e Apache-2.0, preservando as licenças originais dos recursos incluídos em `video-director/LICENSES/`.
