---
name: media-artes
description: >-
  Direção de artes estáticas, engenharia de prompts fotográficos e visuais com IA (anti-viés e
  controle de física/iluminação), criação de carrosséis de 6 slides para redes, consistência
  de marca e integração com image-generator, PhotoCraft e rembg.
---

# Artes, prompts e identidade visual (`media-artes`)

Fluxo para produzir imagens, capas, thumbnails, carrosséis e peças visuais coerentes com a identidade de marca, combinando prompts técnicos estruturados e ferramentas locais.

## Referências sob demanda

Consulte o módulo necessário para a entrega atual:
1. Prompts fotográficos, iluminação e controle anti-viés: [`references/image-prompts-and-anti-bias.md`](references/image-prompts-and-anti-bias.md).
2. Carrosséis de 6 slides e guia de marca: [`references/carousels-and-brand.md`](references/carousels-and-brand.md).

## Regras essenciais

1. Estruture todo prompt de imagem em cinco camadas explícitas (sujeito, ambiente, iluminação com direção e temperatura, câmera/lente e restrições negativas), evitando adjetivos vagos.
2. Em peças com pessoas ou contextos culturais, proíba clones faciais, texto inventado em placas e artefatos anatômicos com restrições negativas explícitas.
3. Em carrosséis verticais `9:16`, mantenha o DNA visual do slide 1 nos slides seguintes e deixe os 20% inferiores livres de texto para não colidir com controles da plataforma.

## Integração automática (Handoffs)

- **Geração de imagens**: delegar a geração ou edição visual ao subagente `image-generator` passando o prompt estruturado e proporção exata.
- **Remoção de fundo e pós-processamento**: usar `office-suite` (`rembg` via `uvx` ou `PhotoCraft`) para recortes e composição em documentos/slides.
- **Textos em tela e copy**: validar títulos e legendas com `human-writer`; quando o ativo virar vídeo ou postagem, encaminhar para `short-video-studio` ou `social-distribution`.
