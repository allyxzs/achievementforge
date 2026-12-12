# 🏆 AchievementForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/achievementforge/actions/workflows/ci.yml/badge.svg)

**Editor de conquistas e troféus para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça de recompensas da família Forge — a QuestForge escreve a missão, o BossForge monta o chefe… e o AchievementForge define **o que o jogador ganha por vencer**: condições por evento, raridade e pontos, pré-requisitos, conquistas secretas, platina automática e um **simulador de jogador** para testar cada desbloqueio antes de codar no jogo.

👉 **Use agora:** https://allyxzs.github.io/achievementforge/

![Demonstração: abrindo as Conquistas de Aurel, desbloqueando o Caçador de Slimes com toast de troféu, revelando a secreta e completando tudo até a platina](assets/demo.gif)

## Capturas

![Lista de conquistas do conjunto com ícones 16×16, raridade, pontos, condição e pré-requisito](assets/print-editor.png)

![Simulador de jogador: Caçador de Slimes desbloqueado 10/10 com toast de troféu no canto](assets/print-simulador.png)

![Estatísticas do conjunto: distribuição por raridade e categoria, mais difícil e validação](assets/print-estatisticas.png)

## Como usar

1. **Comece pelo exemplo** — **Conquistas de Aurel** (genérico, para brincar sem medo): 12 conquistas, 390 pontos, com cadeia de pré-requisitos, uma secreta e uma platina. Ou crie um **novo conjunto**, guarde conjuntos na **biblioteca** e exporte/importe em JSON.
2. **Crie conquistas** ✏️ — nome, descrição, **ícone 16×16 desenhado por código** (16 ícones: troféu, espada, escudo, estrela, coração, moeda, chave, mapa, coroa, gema, chama, caveira, pena, relógio, poção e alvo), categoria (história, combate, exploração, coleção, desafio ou secreta), raridade e a **condição estruturada**: tipo de evento + alvo opcional + quantidade necessária. Editar, duplicar e excluir direto na lista.
3. **Teste no simulador** 🎮 — os botões de evento nascem das condições cadastradas ("Derrotou: slime", "Ganhou ouro (+100)"…), ou dispare um **evento genérico** (tipo + alvo + quantidade). O progresso avança em barra **X/Y**, a conquista cai **exatamente na quantidade** com **toast de troféu** no canto da tela, e pontos e % de conclusão atualizam ao vivo. Busca e filtros por categoria, raridade e status ajudam a conferir o conjunto; **resetar** zera a simulação.
4. **Confira as estatísticas** 📊 — total de pontos, distribuição por raridade e categoria, a conquista **mais difícil** (maior quantidade) e a **validação do conjunto** (sem platina, nomes repetidos, secreta não oculta, pré-requisito apontando para a platina, grind exagerado…).
5. **Exporte** ⬇ o JSON do conjunto para usar no seu jogo ou guardar de backup. Tudo (conjunto, biblioteca e simulação) fica salvo automaticamente no navegador.

## As regras, sem mistério

- **Pontos por raridade:** 🥉 bronze **10** · 🥈 prata **25** · 🥇 ouro **50** · 💎 platina **100**.
- **Condição por evento:** derrotar inimigo, coletar item, visitar local, completar missão, acumular ouro, tempo jogado (min), morrer ou evento customizado — com **alvo opcional** (vazio = qualquer alvo conta) e **quantidade** (progresso X/Y, sem passar do teto).
- **Pré-requisito:** a conquista só começa a progredir depois que a anterior desbloqueia — inclusive o evento que desbloqueia o anterior **não** conta para a dependente. **Ciclo de pré-requisitos** (A pede B, B pede A) é **recusado ao salvar e ao importar**, com mensagem nomeando o ciclo.
- **Secreta/oculta:** marcada como oculta, aparece como **???** no simulador (nome, descrição e condição escondidos — nem a busca encontra pelo nome) e só se revela ao desbloquear. No editor ela continua visível, para você conseguir editá-la.
- **Platina automática:** conquista de raridade platina **desbloqueia sozinha** quando todas as não-platina caem. A condição cadastrada nela é especial e **ignorada** pelo simulador — disparar o evento dela antes não adianta nada.

## Limites honestos

- **Simulador local, sem integração com plataformas:** nada aqui conversa com Steam, PSN ou Xbox — os desbloqueios acontecem só nesta página, para você validar o desenho das conquistas. Levar para uma plataforma exige cadastrar as conquistas lá e disparar os eventos no código do jogo.
- **JSON próprio:** o export/import usa o formato do AchievementForge (`{app: "achievementforge", version, name, achievements}`), validado na importação (outro app, não-JSON, ciclo e pré-requisito inexistente são recusados). **Não é** formato de Godot, Unity ou de nenhuma engine — serve como fonte de dados para você adaptar no seu projeto.
- **localStorage:** conjunto, biblioteca e simulação vivem naquele navegador — limpar os dados do site apaga tudo. Exporte o que for importante.
- **Ícones por código:** os 16 ícones são desenhos 16×16 gerados no próprio arquivo (sem imagens externas) — pixel art simples, pensada para protótipo; arte final é com você.
- O exemplo "Conquistas de Aurel" é **genérico, não-cânone**: um conjunto inventado para demonstrar a ferramenta.

## Desenvolvimento

Arquivo único `index.html`, sem build e sem dependências — abra no navegador e pronto. A verificação headless (`verify.py`, Playwright) cobre preset, CRUD pela UI, progresso exato na quantidade, pré-requisito bloqueando, ciclo recusado ao salvar e no import, secreta oculta e revelada, platina automática, pontos e percentual, reset, export/import com rejeições, biblioteca, autosave e responsivo a 390px — **54/54 checks**.
