<p align="center"><img src="img/icon.png" width="96" alt=""></p>
<h1 align="center">Exílio</h1>
<p align="center">Build assistant, price checker and overlay for <b>Path of Exile 2</b>.<br>Assistente de builds, preços e overlay para <b>Path of Exile 2</b>.</p>
<p align="center"><a href="https://github.com/beardox/exilio/releases/latest/download/Exilio.exe"><b>Download Exilio.exe</b></a><br>Windows 10 / 11, 64-bit. Free, no installation. Grátis, sem instalar.</p>
<p align="center"><a href="#english">English</a> | <a href="#português">Português</a></p>

![Overview](img/overview.png)

## English

Exílio compares your character with a build you want to reach and shows **what to change first**. Every suggestion is a full simulation of your character with the engine of **[Path of Building](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)**, running inside the app.

> [!WARNING]
> **Early version.** Exílio has been tested with only a few builds, not with every class, skill and item in the game. You may run into bugs or wrong numbers, so check in Path of Building or in game before spending a lot of currency. If something looks off, [open an issue](https://github.com/beardox/exilio/issues) with the link of your build and what you expected to see.

### What it does

- **Upgrade order.** Slot by slot, the gain in damage, effective life, Spirit and resistances, with today's prices.
- **Price check with Ctrl+D.** Hover an item in game and see the cheapest similar listings. The mods that matter come ticked, and you adjust them on the spot.
- **Is it an upgrade? Ctrl+S.** A small window on top of the game says whether the item is better or worse for your build.
- **Crafting, step by step. Ctrl+G.** Press it on the item you are crafting, and again after each orb: what to use, in which order, the chance of the next orb and when to stop.
- **Waystones and Desecration. Ctrl+W.** Which mods are dangerous for you, and which option to take at the Well of Souls.
- **Quick or pinned.** The answer disappears when you move the mouse. Add Alt to any shortcut, such as Ctrl+Alt+D, and it stays until you close it.
- **Shortcuts are yours.** Change or turn off each one in Options. Repeat the shortcut on the same item, or press Esc, to close the window.
- **Gems.** Which supports work, which to swap, what you gain and lose, and the price, with or without lineages.
- **Budget planner.** Say how much you have and get the best set that fits without breaking resistances or requirements.
- **Passive tree, jewels, minions, loot filter and map journal.**

| Price check | Crafting |
|---|---|
| ![Price check](img/price-en.png) | ![Crafting](img/crafting-en.png) |

<sub>Example listings. Results depend on what is for sale at the moment.</sub>

### Getting started

1. Download [Exilio.exe](https://github.com/beardox/exilio/releases/latest/download/Exilio.exe) and open it.
2. Import your character and the build you want to reach, as explained [below](#importing-a-build).
3. In **Live**, turn on the overlay. In game, use Windowed Fullscreen.

### Importing a build

Everything starts in the **Builds** screen, which has two sides: **Your character** is where you are, and **Target build** is where you want to get to, such as the character of a player you follow or the build of a guide.

![Builds screen](img/builds-en.png)

On each side, paste one of these and choose **Import**:

| What to paste | Where to get it |
|---|---|
| **poe.ninja link** (easiest) | Open the character's page on [poe.ninja](https://poe.ninja/poe2/builds) and copy the address. To use your own, your characters must be public in your Path of Exile account and appear on poe.ninja. |
| **Path of Building code** | In Path of Building, open *Import/Export Build*, generate the code and copy it. |
| **Shared build link** | Links from pobb.in, maxroll.gg/poe2/pob and poe2db.tw. |
| **`.build` file** | Choose **Open file**. The game's own files bring only the tree and gems, without items. |

With both sides filled, **Overview** shows what to change first. Changed your gear? Import your character again so the numbers follow.

**No character yet?** Import only the target build and enter your level: the app puts together a guide to get there from scratch.

The app speaks English and Portuguese, and reads items copied from the game in both languages. Change it in **Options**.

**Updates.** When a new version is out, an **Update** button appears next to the app name. One click downloads it, checks the file and reopens the app. Version 1.7.0 does not have this button yet, so download the new one from this page.

**Windows says it does not know the app?** The file is not digitally signed, so SmartScreen may show a warning. Choose *More info* and then *Run anyway* only if you downloaded it from this page. You can check the file with the SHA-256 published in each release.

**WebView2.** It comes with Windows 11 and most Windows 10 computers. If it is missing, the app offers to install it from Microsoft.

### Built on Path of Building

Exílio exists thanks to **[Path of Building for Path of Exile 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)**, the free, open-source build planner made by the Path of Building Community. Its engine runs inside the app and calculates the damage, life and resistances behind every suggestion. You do not need to install it to use Exílio.

To plan a build in detail, or to check a number you see here, use Path of Building itself. Exílio is an independent project, not affiliated with or endorsed by the Path of Building Community. Errors in the suggestions are ours: please report them here, not to them.

### What it does not do

It does not read the game's memory, change its files or play for you. The only key it sends is the item copy, once per shortcut, and you can turn them off. The shortcut key itself never reaches the game: a Windows keyboard hook handles that, active only while the game is in the foreground, and it does not store or send what you type. Your builds stay on your computer. It connects to poe.ninja (prices and builds), to the trade site when you ask for a price, to GitHub to check for updates, and downloads item pictures.

Grinding Gear Games does not officially approve third-party tools, so no tool can promise zero risk.

### Support

Exílio is free and complete. If it helped you, use **Buy me a coffee** in the app, or:

- **Bitcoin** (Bitcoin network): `3MPTifnrk9Q21G32ZiJHzfGoX1ujauNFKJ`
- **Ethereum** (Ethereum network): `0x0100aee5cab547ad0972d2f31c833f59e5ee415d`
- **Pix** (Brazil): `c5ad40f3-401d-4dce-bb72-c282d3ed633b`

Found a problem or have an idea? [Open an issue](https://github.com/beardox/exilio/issues).

## Português

O Exílio compara o seu personagem com a build que você quer alcançar e mostra **o que trocar primeiro**. Cada sugestão é uma simulação completa do seu personagem com o motor do **[Path of Building](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)**, que roda dentro do app.

> [!WARNING]
> **Versão inicial.** O Exílio foi testado com poucas builds, não com todas as classes, skills e itens do jogo. Podem aparecer bugs ou números errados, então confira no Path of Building ou no jogo antes de gastar muita moeda. Se algo parecer estranho, [abra uma issue](https://github.com/beardox/exilio/issues) com o link da sua build e o que você esperava ver.

![Visão geral](img/overview-pt.png)

### O que ele faz

- **Ordem de evolução.** Peça por peça, o ganho em dano, vida efetiva, Spirit e resistências, com os preços de hoje.
- **Preço com Ctrl+D.** Passe o mouse sobre um item no jogo e veja os anúncios parecidos mais baratos. Os mods que importam já vêm marcados, e você ajusta ali mesmo.
- **Vale a pena trocar? Ctrl+S.** Uma janelinha por cima do jogo diz se o item melhora ou piora a sua build.
- **Crafting passo a passo. Ctrl+G.** Aperte na peça que está craftando, e de novo depois de cada orb: o que usar, em que ordem, a chance do próximo orb e a hora de parar.
- **Waystones e Desecration. Ctrl+W.** Quais mods são perigosos para você e qual opção pegar no Well of Souls.
- **Rápido ou fixo.** A resposta some quando você mexe o mouse. Junte Alt a qualquer atalho, como Ctrl+Alt+D, e ela fica até você fechar.
- **Os atalhos são seus.** Troque ou desligue cada um em Opções. Repita o atalho no mesmo item, ou aperte Esc, para fechar a janelinha.
- **Gemas.** Quais supports rendem, quais trocar, o que você ganha e perde e quanto custa, com ou sem linhagens.
- **Planejador por orçamento.** Diga quanto você tem e receba o melhor conjunto que cabe nele, sem quebrar resistência ou requisito.
- **Árvore de passivas, joias, minions, filtro de loot e diário de mapas.**

| Preço | Crafting |
|---|---|
| ![Preço](img/price-pt.png) | ![Crafting](img/crafting-pt.png) |

<sub>Anúncios de exemplo. O resultado depende do que está à venda na hora.</sub>

### Como começar

1. Baixe o [Exilio.exe](https://github.com/beardox/exilio/releases/latest/download/Exilio.exe) e abra.
2. Importe o seu personagem e a build que você quer alcançar, como explicado [abaixo](#importar-uma-build).
3. Em **Ao vivo**, ligue o overlay. No jogo, use Windowed Fullscreen.

### Importar uma build

Tudo começa na tela **Builds**, que tem dois lados: **Seu personagem** é onde você está, e **Build alvo** é aonde você quer chegar, como o personagem de um jogador que você acompanha ou a build de um guia.

![Tela Builds](img/builds-pt.png)

Em cada lado, cole uma destas opções e escolha **Importar**:

| O que colar | Onde conseguir |
|---|---|
| **Link do poe.ninja** (mais fácil) | Abra a página do personagem no [poe.ninja](https://poe.ninja/poe2/builds) e copie o endereço. Para usar o seu, os seus personagens precisam estar públicos na conta do Path of Exile e aparecer no poe.ninja. |
| **Código do Path of Building** | No Path of Building, abra *Import/Export Build*, gere o código e copie. |
| **Link de build compartilhada** | Links do pobb.in, maxroll.gg/poe2/pob e poe2db.tw. |
| **Arquivo `.build`** | Escolha **Abrir arquivo**. Os arquivos do próprio jogo trazem só árvore e gemas, sem itens. |

Com os dois lados preenchidos, a **Visão geral** mostra o que trocar primeiro. Mudou de equipamento? Importe o seu personagem de novo para os números acompanharem.

**Ainda não tem personagem?** Importe só a build alvo e informe o seu nível: o app monta um guia para chegar lá do zero.

O app está em português e inglês, e lê itens copiados do jogo nos dois idiomas. Mude em **Opções**.

**Atualizações.** Quando sai uma versão nova, aparece o botão **Atualizar** ao lado do nome do app. Um clique baixa, confere o arquivo e reabre o app. A versão 1.7.0 ainda não tem esse botão: baixe a nova por esta página.

**O Windows disse que não conhece o app?** O arquivo não tem assinatura digital, então o SmartScreen pode mostrar um aviso. Escolha *Mais informações* e *Executar assim mesmo* só se você baixou desta página. Dá para conferir o arquivo com o SHA-256 publicado em cada versão.

**WebView2.** Já vem no Windows 11 e na maioria dos Windows 10. Se faltar, o app oferece a instalação oficial da Microsoft.

### Feito com o Path of Building

O Exílio existe graças ao **[Path of Building para Path of Exile 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)**, o planejador de builds gratuito e de código aberto da Path of Building Community. O motor dele roda dentro do app e calcula o dano, a vida e as resistências por trás de cada sugestão. Você não precisa instalá-lo para usar o Exílio.

Para planejar uma build em detalhe, ou conferir um número que viu aqui, use o próprio Path of Building. O Exílio é um projeto independente, sem vínculo com a Path of Building Community nem aprovação dela. Erros nas sugestões são nossos: avise aqui, não a eles.

### O que ele não faz

Não lê a memória do jogo, não altera arquivos dele e não joga por você. A única tecla que ele envia é a cópia do item, uma vez a cada atalho, e você pode desligá-los. A tecla do atalho não chega ao jogo: para isso, um gancho de teclado do Windows fica ligado só com o jogo em primeiro plano, sem guardar nem enviar o que é digitado. As suas builds ficam no seu computador. Ele se conecta ao poe.ninja (preços e builds), ao site do trade quando você pede um preço, ao GitHub para ver se há versão nova, e baixa as imagens dos itens.

A Grinding Gear Games não aprova oficialmente ferramentas de terceiros, então nenhuma pode prometer risco zero.

### Apoie

O Exílio é gratuito e completo. Se ele te ajudou, use o **Buy me a coffee** dentro do app, ou:

- **Pix**: `c5ad40f3-401d-4dce-bb72-c282d3ed633b`
- **Bitcoin** (rede Bitcoin): `3MPTifnrk9Q21G32ZiJHzfGoX1ujauNFKJ`
- **Ethereum** (rede Ethereum): `0x0100aee5cab547ad0972d2f31c833f59e5ee415d`

Achou um problema ou tem uma ideia? [Abra uma issue](https://github.com/beardox/exilio/issues).

---

Not affiliated with or endorsed by Grinding Gear Games. Não é afiliado à Grinding Gear Games nem aprovado por ela. [License / Licença](LICENSE.md) | [Third-party notices / Avisos de terceiros](THIRD-PARTY.md)
