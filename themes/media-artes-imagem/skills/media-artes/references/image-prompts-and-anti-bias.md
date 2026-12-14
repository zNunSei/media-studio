# Prompts fotográficos e controle anti-viés para imagem com IA

Use esta estrutura para traduzir briefings abstratos em instruções precisas para o subagente `image-generator` ou geradores externos.

## 1. Arquitetura do prompt em cinco camadas

1. Sujeito e ação: descreva foco principal, expressão, postura, materiais, texturas e proporção no quadro.
2. Ambiente e contexto: defina local (estúdio, urbano, obra, escritório), clima, hora do dia e tratamento de fundo (limpo, contextual ou desfocado).
3. Iluminação coerente: especifique fonte (luz natural dourada, softbox, luz de recorte), direção (frontal, lateral, Rembrandt, contraluz), dureza e temperatura de cor, mantendo sombra coerente com a direção da luz.
4. Linguagem de câmera: use termos técnicos reais em vez de descrições genéricas (ex.: `lente 50mm, f/1.8, profundidade de campo rasa` em vez de "fundo borrado"), além de proporção (`1:1`, `4:5`, `9:16`, `16:9`).
5. Restrições negativas: bloqueie texto ilegível em fundos/quadros, marcas d'água, iluminação artificial supersaturada e distorções anatômicas.

## 2. Regras de autenticidade visual

Ao retratar pessoas ou equipes em cenários reais, evite rostos clonados no fundo (especifique variação de idade, fisionomia e vestimenta), proíba textos ou logotipos aleatórios gerados pelo modelo em placas/telas e mantenha física plausível de roupas, objetos e contato com o solo.
