Alpendre OS - Base Mint: a versão do Alpendre feita a partir do Linux Mint Cinnamon (decidida pelo Fernando em 23/12/2026), ao lado do Alpendre base Ubuntu, Debian e Pop.

Regras de trabalho
- Responder sempre em português, uma resposta por vez.
- Testes em VM só depois de juntar um lote razoável de alterações.
- O que for comum às versões do Alpendre vai para o alpendre-componentes; o que for da distribuição, em todas, respeitando as diferenças de base (veja CLAUDE.md).

Base
- Linux Mint 27 "Adrien" Cinnamon = Ubuntu 26.04 LTS (resolute) + o repositório do Mint.
- É a ISO oficial do Mint remontada (as outras versões do Alpendre são montadas do zero): a montagem baixa a ISO, confere o sha256 de config/alpendre.env, abre o sistema, aplica o Alpendre e fecha uma ISO nova.
- Boot da ISO igual ao do Mint, BIOS e UEFI, com o shim, o GRUB e o kernel assinados sem alteração.
- Nome e versão: nome próprio da distribuição + número do Mint (Alpendre OS Floresta 27). Nomes escolhidos pelo Fernando em 31/12/2026: Deserto (Ubuntu), Fogo (Debian), Estrelas (Pop) e Floresta (Mint). O nome é fixo e não muda de uma versão para outra. Substituem o "Arco" e a lista de codinomes de portais famosos (26/12/2026), que deixaram de ser usados. Em desenvolvimento: "Floresta 27 dev N" (pacotes 27~devN).
- Repositórios: alpendre-os-mint (este), alpendre-componentes e alpendre-os-apt (suíte mint-adrien: comum + o deste).
- os-release: NAME="Alpendre OS", ID=linuxmint e ID_LIKE="ubuntu debian", para as ferramentas do Mint.

Nomes internos do Mint que precisam ficar
- /etc/linuxmint/info: só o GRUB_TITLE e a DESCRIPTION levam o nome do Alpendre (/usr/lib/alpendre/nome-mint, do alpendre-release, com gatilho do dpkg). RELEASE, CODENAME e EDITION ficam.
- A classe "linuxmint" no menu do GRUB e o script adjust-grub-title: o instalador confere o GRUB por eles.
- GRUB_DISTRIBUTOR="Ubuntu": o GRUB assinado procura a configuração em EFI/ubuntu. O nome da entrada na placa-mãe vira "Alpendre OS Floresta" (escolhido pelo Fernando em 30/12/2026, para não levar a marca do Mint; antes "Alpendre OS (Mint)") no primeiro boot do sistema instalado (alpendre-efi-nome.service).
- A pasta pool/ da ISO: o instalador tira dela o GRUB e o shim.

Sistema
- Instalador do Mint (live-installer). Calamares fica como plano B.
- Sessão ao vivo: usuário alpendreos, senha alpendreos, nome "Alpendre OS", como nas outras versões. A tela não se tranca sozinha no pendrive, para não pedir senha no meio da instalação (26/12/2026). O atalho do instalador do Mint vai sempre para /home/mint/Desktop: quem o põe na área de trabalho é o Alpendre (hook 0850).
- Atualizações pelo Gerenciador de Atualizações do Mint.
- Firefox do Mint (.deb) como navegador padrão (desde 30/12/2026; Brave e Google Chrome são "Programas opcionais", baixados direto de cada empresa, porque os termos do Google não deixam distribuir o Chrome na ISO). Sublime como único editor e VLC como único player: saem o xed e o celluloid. A tela de boas-vindas não abre mais, mas o pacote mintwelcome fica: o mint-meta-core depende dele. LibreOffice e Thunderbird ficam.
- SourceForge (30/12/2026): https://sourceforge.net/p/alpendre-os/. O "Montar ISO" só envia para lá se a opção for marcada (vem desmarcada), pela chave SSH do segredo SOURCEFORGE_CHAVE. "Testar SourceForge" confere o acesso sem enviar nada.
- Firefox (30/12/2026): o original, sem nenhuma configuração do Alpendre; abre em português do Brasil pelo pacote de idioma (firefox-locale-pt, do Mint) e pelo idioma do sistema. As perguntas da primeira abertura ficam (Fernando): a regra de marcas da Mozilla exige autorização para distribuir o Firefox com configurações mudadas. Não criar /etc/firefox/policies.
- Os metapacotes mint-meta-* ficam, porque a troca de versão do Mint os usa. A montagem para se a retirada de um programa for levá-los junto.
- BTRFS: o instalador do Mint já cria @ e @home, o formato do Timeshift (conferido no código do instalador, 23/12/2026).
- Idiomas: a ISO traz vários e o instalador tira os que não são o escolhido. A sessão ao vivo abre em português do Brasil.
- O pendrive é achado pelo uuid= do menu, igual ao .disk/casper-uuid-generic: os dois ficam os do Mint.
- Sessão padrão do Cinnamon: X11, como no Mint. Wayland disponível.

Teclado e instalador (23/12/2026, pedidos do Fernando)
- Dois teclados de fábrica: ABNT2 (primeiro) e EUA internacional com teclas mortas. Alt+Shift troca, como nas outras versões (no Cinnamon vai na opção xkb-options do alpendre-cinnamon-tema); Super+Espaço, do Mint, continua valendo.
- Instalando em português do Brasil, o instalador não pergunta o teclado. Em outro idioma, pergunta.
- ª e º no EUA internacional (23/12/2026, pedido do Fernando): Alt da direita + 9 e Alt da direita + 0, como no Mac, no lugar das aspas simples curvas. É o pacote alpendre-teclado, do alpendre-componentes, igual em todas as versões; ele refaz o ajuste a cada atualização do xkb-data.
- ' + c dá ç nos dois teclados (arquivo XCompose do Alpendre). Conferido no Cinnamon, no EUA internacional, em programas GTK 3, GTK 4, Qt 6 e no Firefox.
- Tela "Programas opcionais" no instalador, entre as opções avançadas e o resumo, com as mesmas escolhas do Calamares das outras versões. Sem internet, o que ficou de fora é lembrado no primeiro login.
- Idioma português e fuso de São Paulo já escolhidos, mesmo sem o serviço de localização. A zram não aparece na lista de discos.
- As mudanças no instalador ficam no hook 0870 e no alpendre_instalador.py. Cada troca confere o texto original do Mint: se o instalador mudar, a montagem para e avisa.
- Menu do pendrive em BIOS com o fundo do Alpendre (config/boot/isolinux) e margem menor, para os textos em português não saírem cortados.

Visual (23/12/2026; pacote alpendre-cinnamon-tema, do alpendre-componentes)
- Dois temas, como nas outras versões: Alpendre Escuro (padrão, fundo #0f1b2d, como no Pop) e Alpendre Claro, os dois com o azul do Alpendre. Aparecem em Configurações > Temas, no estilo "Alpendre". Os temas do Mint continuam lá.
- Os temas são feitos no computador a partir dos Mint-Y instalados, trocando só as cores, e refeitos quando o mint-themes é atualizado: assim acompanham as mudanças do Cinnamon.
- Ícones Mint-Y (pastas azuis) e cursor Bibata, os do Mint.
- Porta do Alpendre no botão do menu. Os logos do Mint nos ícones do sistema são trocados pelo 16-alpendre-logos.overwrite, no mecanismo do próprio mintsystem.
- Papéis de parede do Alpendre na lista do Cinnamon, montada a partir do que o alpendre-papeis-de-parede traz: os novos aparecem sozinhos.
- Tela de login (slick-greeter) com o tema e o fundo do Alpendre e o teclado numérico ligado (numlockx).
- As frases do instalador citam a área de trabalho (Alpendre OS Cinnamon), não a base; vale para todas as versões (Fernando, 23/12/2026).
- Papel de parede padrão: Túnel subterrâneo antigo (pedido do Fernando em 26/12/2026), também na tela de login e no pendrive, sem sorteio. Fica no alpendre-cinnamon-tema. Na apresentação do instalador os papéis continuam em ordem sorteada (hook 0860). A apresentação depende de toda imagem ter o mesmo nome, 5120x2880.jpg (a resolução real; padrão pedido pelo Fernando em 23/12/2026).
- Instalador do Mint com a porta do Alpendre, as cores do Alpendre e a primeira tela em português (no Mint ela é sempre em inglês).
- Computador, pasta pessoal e lixeira na área de trabalho.
- Etiqueta no papel de parede: a mesma do COSMIC (conky), agora também no X11. Entra pelos "Programas opcionais".

A conferir
- Instalação completa e Secure Boot, em VM e máquina real.
