# Gaming Community — Catálogo de Projetos

Repositório público com ferramentas, conteúdo e modificações voltadas à comunidade de King Arthur's Gold (KAG).

## Projetos e recursos

| Projeto | Descrição baseada nos arquivos | Estágio / observações |
|---|---|---|
| **KAGBrasilRanking** | Página de ranking com kills, deaths e KDR, atualização em tempo real e Firebase Realtime Database. | **Demonstração publicada**: [abrir ranking](https://wellyngtonmolinari.github.io/KAGBrasilRanking/). |
| **KAG-TCPR-DeathKill-Tracker** | Ferramenta Python que conecta ao protocolo TCPR de um servidor KAG, interpreta eventos de abates/mortes e atualiza estatísticas no Firebase para alimentar o ranking. | **Ferramenta complementar ao KAGBrasilRanking**; depende de servidor, credencial Firebase e configuração local. |
| **GuiaKAGmods** | Website estático com orientações e recursos para mods de KAG. | **Guia publicado**: [abrir tutorial](https://wellyngtonmolinari.github.io/GuiaKAGmods/). |
| **Mod-Cavaleiro-Sanguinario** | Mod que altera/buffa a classe Cavaleiro. | Mod para instalação no ambiente do jogo; instruções no README. |
| **XDZombiesKAGMOD** | Conteúdo de mod com entidades, mapas, regras e scripts para modo Zombies. | Conteúdo de jogo; requer instalação e teste no KAG. |
| **Zombies_RebornBR** | Conjunto de entidades, mapas, regras e carregadores de mapa para modo Zombies. | Conteúdo de jogo; requer instalação e teste no KAG. |
| **MapasBR** | Coleção de mapas e configuração de mapcycle para servidor KAG. | Recursos de servidor; validar compatibilidade com a versão do jogo. |
| **KillsTracker** | Diretório de regras/scripts relacionado ao acompanhamento de kills. | Requer inspeção e teste dentro do servidor. |
| **kagbrasil-emotes** | Coleção de emotes para uso na comunidade/jogo. | Pacote de recursos; validar instalação no cliente/servidor. |

## Tecnologias e formatos

- HTML, CSS e JavaScript para páginas de apoio.
- Firebase Realtime Database para sincronização do ranking.
- Scripts, regras, mapas, entidades e recursos próprios do ambiente King Arthur's Gold.

## Observações

- A demonstração do ranking é pública; o código-fonte e os demais projetos permanecem neste repositório público.
- Mods, mapas e regras não são aplicações web independentes: precisam ser instalados e testados no ambiente do jogo.
