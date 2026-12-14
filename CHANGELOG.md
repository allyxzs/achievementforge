# Changelog — AchievementForge

Todas as mudanças relevantes deste projeto serão documentadas neste arquivo.
O formato segue, de forma simplificada, a ideia do Keep a Changelog e do
versionamento semântico. A versão atual é a indicada no README.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar por teclado (`:focus-visible`) em botões, campos,
  seletores, áreas de texto, links e elementos focáveis, com contorno na cor
  de destaque do tema. Antes, a folha de estilos não definia nenhum estilo
  de foco.

## [1.0.0]

### Adicionado

- Editor de conquistas e troféus para jogos em arquivo único
  (`index.html`), zero dependências, em pt-BR, direto no navegador.
- Exemplo inicial “Conquistas de Aurel”, genérico, com 12 conquistas e
  390 pontos, cadeia de pré-requisitos, uma secreta e uma platina.
- Cadastro de conquistas com ícone 16×16 desenhado por código (16 ícones),
  categoria, raridade, pontos e condição estruturada (tipo de evento, alvo
  opcional e quantidade necessária); editar, duplicar e excluir na lista.
- Pré-requisitos, conquistas secretas e platina automática.
- Simulador de jogador com botões de evento nascidos das condições e
  evento genérico, progresso em barra X/Y, desbloqueio exatamente na
  quantidade, toast de troféu, pontos e percentual ao vivo, busca, filtros
  e reset.
- Estatísticas com total de pontos, distribuição por raridade e categoria,
  conquista mais difícil e validação do conjunto.
- Biblioteca de conjuntos, export/import em JSON próprio validado e
  autosave no navegador (localStorage).
- Verificação headless com `verify.py` (54/54 checks no README).

### Limites conhecidos

- Simulador local, sem integração com Steam, PSN ou Xbox.
- O JSON é formato próprio do AchievementForge, não de Godot, Unity ou
  outra engine; conjunto, biblioteca e simulação vivem no localStorage
  daquele navegador.
- Ícones são pixel art simples gerada por código, pensada para protótipo.
