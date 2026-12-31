# Alpendre OS — base Mint

Alpendre OS com o Cinnamon do Linux Mint, feito a partir da ISO oficial do Linux Mint 27 "Adrien".
Em desenvolvimento. A ISO de teste (27 dev 1) está na [página de downloads](https://github.com/1tbps/alpendre-os-mint/releases), em duas partes:
junte com `cat *.iso.parte* > alpendre-os-27-dev1-mint-cinnamon-amd64.iso` e confira com `sha256sum -c *.sha256`.

## Telas

Alpendre OS Floresta 27 dev 1 (telas de antes da troca do nome, ainda com "Arco"), na sessão ao vivo do pendrive (máquina virtual, 1920×1080).

| | |
|---|---|
| ![Área de trabalho](docs/telas/02-area-de-trabalho.png) | ![Menu](docs/telas/03-menu.png) |
| Área de trabalho | Menu |
| ![Arquivos (Nemo)](docs/telas/04-arquivos.png) | ![Terminal com o fastfetch](docs/telas/05-terminal.png) |
| Arquivos (Nemo) | Terminal com o fastfetch |
| ![Instalador](docs/telas/06-instalador.png) | ![Tela de inicialização](docs/telas/01-inicializacao.png) |
| Instalador | Tela de inicialização |

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `config/alpendre.env` | versão do Alpendre, ISO do Mint de partida e o sha256 dela |
| `config/pacotes/` | o que o Alpendre acrescenta ao Mint e o que tira dele |
| `config/hooks/` | scripts rodados dentro do sistema durante a montagem, em ordem numérica |
| `config/includes/` | arquivos copiados como estão para dentro do sistema |
| `config/edicoes/cinnamon/` | o que é da área de trabalho Cinnamon |
| `packages/alpendre-release` | nome do sistema e repositório de atualizações |
| `scripts/build.sh` | abre a ISO do Mint, aplica o Alpendre e fecha a ISO nova |
| `docs/decisoes.md` | decisões do projeto |

## Montar a ISO

No GitHub: aba **Actions** > **Montar ISO** > **Run workflow** ("Executar fluxo de trabalho").
Antes da primeira vez é preciso publicar o `alpendre-release` (**Actions** > **Publicar alpendre-release**).

## Licença

Alpendre OS Project, 2026. O que foi feito para o Alpendre OS neste repositório é software livre, sob a
[GNU GPL versão 3](LICENSE) ou, se preferir, qualquer versão posterior: qualquer pessoa pode usar,
estudar, modificar e distribuir; quem distribuir uma versão modificada mantém o código aberto.

Os programas de terceiros que a ISO instala, e as partes de outros projetos usadas aqui, continuam com a
licença de cada um.
