---
name: spacetime-theme
description: Ajuda a instalar, aplicar, verificar e remover o tema Antigravity Spacetime, e a diagnosticar por que ele não aparece ou não anima no Google Antigravity.
---

# Antigravity Spacetime

Use esta skill quando o usuário pedir ajuda com o tema Spacetime
(instalar, aplicar, trocar de volta, ou diagnosticar).

## O que o tema é

Um tema escuro animado para o Google Antigravity: funil de espaço-tempo
ciano-para-violeta, vórtices, partículas de luz e asteroides à deriva,
entregue só por SVG e CSS. Ele não acessa mensagens, entrada do usuário
nem estado de processamento, não coleta dados e não faz requisições de rede.

## Verificações rápidas

- A pasta do plugin se chama exatamente `antigravity-spacetime` e fica no
  diretório global de plugins do Antigravity.
- Dentro dela existem `plugin.json`, `themes/antigravity-spacetime.json`
  e os SVGs em `assets/` (`home-spacetime.svg`, `chat-spacetime.svg`,
  `logo.svg`).
- O plugin está habilitado em **Plugins > Installed** e o tema foi
  aplicado em **Themes > Apply** (ou **Settings > Appearance > Preset**).
- Se o tema não aparecer logo após instalar, atualize a interface ou
  reinicie o Antigravity — o cache da UI pode demorar a enxergar o plugin.
- Se a animação parecer parada, verifique a preferência de movimento
  reduzido do sistema: com ela ligada, a animação SVG pausa de propósito.
- Para voltar ao padrão: **Settings > Appearance > Preset > Default**.

## Limites honestos

- A interface de temas do Antigravity carrega paleta, cores de sintaxe e
  wallpapers; o tema não controla layout nem comportamento do app.
- Em janelas estreitas, as laterais dos wallpapers 1344 × 756 são cortadas
  (crop central), o que é esperado.
