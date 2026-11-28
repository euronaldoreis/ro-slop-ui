---
name: "ro-slop-ui"
description: "Use ao criar ou revisar UI (telas, componentes, apps mobile) para remover o visual genérico de IA: sem bordas pesadas, emojis, badges berrantes, fillers; com ritmo, hierarquia e acabamento."
---

# ro-slop UI

Guia para transformar uma UI "gerada por IA" (genérica, cheia de bordas, badges e enfeites) em uma interface limpa e com acabamento. Baseado na evolução de uma tela de Messages (iOS) em que cada passo removeu ruído e refinou um token por vez.

## Como trabalhar

1. **Diagnostique antes de mexer.** Liste o que é ruído: divisórias em toda linha, chips com borda azul, badges vermelhos, banners decorativos, emojis no lugar de ícones, avatares de iniciais.
2. **Refine por grupos de tokens, um de cada vez:** Spacing → Colour → Type → Glass/Superfícies → People/Conteúdo. Não misture grupos na mesma passada.
3. **Defina valores explícitos** (pt/px) para cada token e aplique de forma consistente. Mostre ao final uma tabela de tokens usados.
4. **Remova antes de adicionar.** Cada elemento precisa justificar sua existência; o que não informa, sai.

## Regras por grupo

### Spacing (ritmo)
- Troque divisórias por espaço: **dividers = 0**. A separação vem de gap + altura de linha.
- Linhas de lista generosas (~96–100pt) com gap interno ~14pt; gutter lateral ~24pt.
- Sem "filler" (barras, linhas, blocos de preenchimento): filler = 0.
- Alturas de controles consistentes (chips ~36pt) e **um único raio** dominante (~22pt) em cards, campos e chips.

### Colour (contenção)
- Canvas em cinza muito claro (off-white), não branco puro chapado; conteúdo se destaca por contraste suave, não por bordas.
- **Filtros/chips sem contorno colorido.** Estado inativo = pílula neutra clara; ativo = preenchimento cinza/tinted discreto, não azul saturado com borda.
- **Unread = um ponto azul pequeno** (e/ou nome em peso maior), nunca badge vermelho com contagem em cada linha.
- Uma única cor de acento, usada só onde há ação ou estado.
- Sem banners tintados decorativos (ex.: faixa "✨ AI smart replies"). Funcionalidade secundária vai para menu/ação contextual.

### Type (hierarquia)
- Uma família só (ex.: SF Pro / Inter). Hierarquia por **tamanho e peso**, não por cor.
- Escala de referência: **Title ~27pt bold**, **Names ~16pt semibold**, **Body ~14pt regular**.
- Título de tela grande, alinhado à esquerda (estilo large title), não centralizado e pequeno.
- Preview/corpo em cor secundária, mas com contraste legível; timestamp pequeno e discreto à direita.
- Remova inconsistência: mesmo estilo para mesmo papel em todas as linhas.

### Glass / superfícies
- Controles flutuantes (busca, filtros, botão de ação) usam material translúcido/glass: fundo claro semitransparente, borda de 1px quase invisível, sombra suave.
- Campo de busca em pílula com ícone nítido; botão de ação primário **circular, branco/glass, com ícone "+" simples**, não azul com emoji de lápis.
- Ícones de sistema (SF Symbols/linha fina), **nunca emojis** como ícones de UI.

### People / conteúdo
- **Retratos reais em vez de avatares de iniciais coloridas.** Círculo com borda sutil e leve sombra.
- Indicador de presença = ponto verde pequeno colado no avatar.
- Uma faixa horizontal de "círculo" (~4–9 pessoas próximas) no topo, com nome abaixo, quando fizer sentido para o produto.
- Conteúdo de exemplo crível (nomes e mensagens com personalidade), não "Lorem"/"User 1".

## Checklist final (antes de entregar)
- [ ] Nenhuma divisória entre itens de lista
- [ ] Nenhum badge vermelho numerado; unread é ponto/peso
- [ ] Chips sem contorno azul; um só accent
- [ ] Zero emojis como ícones
- [ ] Título grande, 3 níveis tipográficos no máximo
- [ ] Raio e gaps consistentes (mesmos valores em todo o app)
- [ ] Controles flutuantes com glass, botão primário circular
- [ ] Avatares com foto/retrato e presença
- [ ] Ao remover qualquer elemento, nada de informação essencial se perdeu

## Saída esperada
Após aplicar, resuma em uma tabela os tokens finais (Spacing, Colour, Type, Glass, People) e liste em 3–5 bullets o que foi removido e por quê.