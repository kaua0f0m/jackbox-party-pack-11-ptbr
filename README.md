# The Jackbox Party Pack 11 — Tradução PT-BR 🇧🇷

Tradução **não oficial**, feita por fã, do **The Jackbox Party Pack 11** (versão Steam/PC) para o português do Brasil, com instalador e desinstalador.

> Você precisa ter o jogo original. Este repositório tem só os textos traduzidos: nenhum áudio, imagem ou executável da Jackbox Games. Projeto sem vínculo com a Jackbox Games.

## O que está traduzido

| Jogo | Situação |
|---|---|
| **Legends of Trivia** | Perguntas (todas as modalidades), respostas, listas, charadas, monstros, itens, classes e interface |
| **Suspectives** | Crimes, provas, questionários, interrogatórios e interface |
| **Doominate** | Frases, finais, rodadas e interface |
| **Hear Say** | Pedidos de som, títulos dos vídeos, minijogos e interface |
| **Cookie Haus** | Clientes, pedidos, temas da semana e interface |
| **Menu do pacote** | Menu principal, menu de pausa, configurações e textos gerais |

**Conteúdo abrasileirado:** perguntas, trocadilhos e referências americanas demais foram trocados por equivalentes brasileiros, no mesmo tom de humor da Jackbox. No Legends of Trivia, quando uma resposta foi traduzida, a resposta original em inglês continua sendo aceita.

**Limitações:**
- A **voz do narrador e as músicas continuam em inglês**, com **legendas em português**.
- Imagens com texto embutido **na tela do jogo** (logos, fotos do Image Trivia e alguns gráficos) continuam em inglês.
- **No controle do celular**, as poucas imagens com texto (placas do Suspectives, selo do Doominate e placar do Cookie Haus) foram refeitas com IA, então algumas ficaram menos bonitas que as originais.

## Instalação

1. Feche o jogo.
2. Escolha **uma** das opções:
   - **Mais fácil:** baixe `Instalar-Traducao-PTBR.exe` na página de [**Releases**](../../releases) e dê dois cliques.
   - **Com Python:** baixe este repositório (**Code → Download ZIP**), extraia e dê dois cliques em `instalar.bat`. Requer [Python 3](https://www.python.org/downloads/).
3. Escolha **1) Instalar**.

O instalador acha o jogo sozinho em todas as bibliotecas da Steam. Se não achar, ele pede o caminho da pasta `The Jackbox Party Pack 11`.

Antes de copiar a tradução, ele guarda os arquivos originais (em inglês) em `The Jackbox Party Pack 11\_backup_ptbr\`. Só são alterados arquivos de texto (`.json`/`.jet`).

> Se aparecer erro de permissão, clique com o botão direito no instalador e escolha **Executar como administrador**.
> O Windows SmartScreen ou o antivírus pode reclamar do `.exe` por ele não ser assinado. Se preferir, use a opção com Python, que tem o código aberto em `instalar.py`.

## Desinstalação (voltar ao inglês)

Rode o instalador de novo e escolha **2) Desinstalar**. Os arquivos originais são restaurados a partir do `_backup_ptbr`, e a pasta de backup é removida.

Outra opção é usar, na Steam, **Propriedades → Arquivos instalados → Verificar integridade dos arquivos**.

> Atualizações do jogo ou a verificação de integridade da Steam podem desfazer a tradução. Nesse caso, é só instalar de novo.

## Celulares (controle) em português

A tela do jogo continua mostrando **jackbox.tv** de propósito. Para ver o **controle no celular em português**, os jogadores devem entrar em:

### 👉 **[kaua0f0m.github.io/jackbox-lol](https://kaua0f0m.github.io/jackbox-lol)**

e digitar o código da sala normalmente. Quem entrar pelo jackbox.tv também joga, mas vê o controle em inglês.

## Linha de comando

```
python instalar.py --instalar
python instalar.py --desinstalar
python instalar.py --pasta "C:\Program Files (x86)\Steam\steamapps\common\The Jackbox Party Pack 11" --instalar
```

O `.exe` aceita as mesmas opções.

## Estrutura

- `files/`: arquivos traduzidos, na mesma estrutura de pastas do jogo
- `instalar.py`: instalador/desinstalador
- `instalar.bat`: atalho que roda o `instalar.py`
