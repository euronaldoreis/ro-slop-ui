# ro-slop-ui

Skill para o Claude que ajuda a remover o visual genérico de IA ("slop") de interfaces: menos bordas, badges e emojis; mais ritmo de espaçamento, hierarquia tipográfica, cor contida e acabamento.

Baseada na evolução de uma tela de Messages (iOS), refinada token por token: **Spacing → Colour → Type → Glass → People**.

## Antes e depois

![Antes e depois com a skill ro-slop-ui](docs/antes-depois.png)

Tela de mensagens de exemplo: à esquerda o visual genérico de IA (divisórias, chips com borda azul, badges vermelhos, emoji como ícone, banner decorativo, avatares de iniciais); à direita o resultado aplicando a skill.

## O que ela faz

- Troca divisórias por espaço (dividers = 0, linhas ~98pt, gap 14pt, gutter 24pt, raio único 22pt)
- Cor contida: canvas cinza claro, chips sem contorno azul, não lido como ponto azul (sem badge vermelho), um único accent
- Tipografia em 3 níveis (título ~27pt, nomes ~16pt, corpo ~14pt) com título grande à esquerda
- Controles flutuantes em glass, botão primário circular, ícones de sistema (nunca emojis)
- Retratos reais no lugar de avatares de iniciais, presença e faixa de círculo
- Checklist final antes de entregar

## Instalação

**Claude Code** (todas as sessões):

```bash
git clone https://github.com/euronaldoreis/ro-slop-ui.git
mkdir -p ~/.claude/skills
cp -r ro-slop-ui/ro-slop-ui ~/.claude/skills/
```

**Só em um projeto:** copie a pasta `ro-slop-ui/` para `.claude/skills/` dentro do repositório.

**Claude.ai / app:** compacte a pasta `ro-slop-ui/` em `.zip` e envie em Configurações → Capacidades → Skills.

## Uso

Peça ao Claude algo como "revise essa tela com a skill ro-slop-ui" ou "crie essa UI aplicando ro-slop-ui". Ela também é acionada automaticamente ao criar ou revisar telas.

## Licença

MIT
