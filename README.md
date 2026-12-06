# Rotas GPS

Interface gráfica em **GTK3**, no estilo Google Maps, para o *Sistema de Gerenciamento de Rotas GPS Simplificado*. Ela reúne em uma única janela as 15 funções do menu de terminal original: grafo de cidades e estradas com matriz e lista de adjacência, BFS, DFS, análise de ciclos, menor caminho (Dijkstra) e leitura/gravação de arquivos.

O mapa é **estilizado e funciona offline** (litoral aproximado do Ceará, sem imagens de satélite ou ruas reais).

## Downloads

| Arquivo | Conteúdo |
| --- | --- |
| [Rotas-GPS-windows.zip](./Rotas-GPS-windows.zip) | Pasta pronta para Windows 10/11 de 64 bits. Contém `Rotas-GPS.exe` e todas as DLLs do GTK. |
| [Rotas-GPS-fonte.zip](./Rotas-GPS-fonte.zip) | Código-fonte em C, scripts de compilação, testes e os arquivos de dados originais. |

## Como executar (Windows)

1. Baixe e extraia `Rotas-GPS-windows.zip`.
2. Abra a pasta `Rotas-GPS` e dê dois cliques em **`Rotas-GPS.exe`**. Não precisa instalar nada.

> **Importante:** não mova só o `.exe`. Ele precisa das DLLs e das pastas `share`, `lib` e `etc` que estão ao lado dele.
>
> O `.exe` não tem assinatura digital. Se o SmartScreen avisar "publicador desconhecido", clique em *Mais informações* e depois em *Executar assim mesmo*.

Ao iniciar, o programa carrega o `rotas.txt` que estiver ao lado do `.exe`. Se ele não existir, usa a rede padrão embutida (17 cidades do Ceará).

## Funções do menu original e onde encontrá-las

| Nº | Função | Na interface |
| --- | --- | --- |
| 1 | Cadastrar cidade | Aba **Rede** > *Nova cidade*, botão direito no mapa ou duplo clique no mapa |
| 2 | Cadastrar estrada | Aba **Rede** > *Nova estrada* ou cartão da cidade > *+ Estrada* (mão dupla opcional) |
| 3 | Matriz de adjacência | Aba **Dados** > Matriz |
| 4 | Lista de adjacência | Aba **Dados** > Lista de adjacência |
| 5 | BFS (lista e matriz) | Aba **Explorar** (animada no mapa) |
| 6 | DFS recursiva | Aba **Explorar** (entrada/saída e pilha de chamadas) |
| 7 | Comparar matriz × lista | Aba **Análise** > Comparar |
| 8 | Graus, grupos de alcance e ciclos | Aba **Análise** > Conectividade, graus e ciclos |
| 9 | Menor distância (Dijkstra) | Aba **Rotas** > Calcular rota, ou duplo clique em A e depois em B no mapa |
| 10 | Salvar | *Salvar* / *Salvar como…* (Ctrl+S) |
| 11 | Carregar arquivo | *Abrir* (Ctrl+O) ou menu *Exemplos* (arquivos `teste_*.txt` embutidos) |
| 12 | Listagem de cidades e estradas | Aba **Dados** > Cidades e estradas, ou tabelas da aba **Rede** |
| 13 | Comparar caminho BFS × DFS | Aba **Rotas** > Comparar BFS × DFS |
| 14 | Remover estrada | Aba **Rede** > *Remover estrada…* ou botão direito sobre a estrada |
| 15 | Remover cidade | Aba **Rede** > *Remover cidade…* ou botão direito sobre a cidade |

## Uso do mapa

| Ação | Efeito |
| --- | --- |
| Arrastar o fundo | Move o mapa |
| Roda do mouse | Zoom |
| Clique em uma cidade | Seleciona e abre o cartão da cidade |
| Arrastar uma cidade | Muda a posição dela |
| Duplo clique em duas cidades | Define origem e destino e calcula a rota |
| Duplo clique em área vazia | Cria uma cidade ali |
| Botão direito | Menu com origem, destino, BFS, DFS, nova estrada e remoção |
| Chips *Distâncias / Sentidos / Nomes* | Mostram ou escondem camadas |

## Formato do arquivo de dados

Texto separado por `;`, compatível com o programa de terminal original:

```text
C;Cidade;latitude;longitude     (latitude e longitude são opcionais)
E;Origem;Destino;km             (um sentido; para mão dupla, grave as duas linhas)
# comentário
```

Regras mantidas do original:

- até 100 cidades;
- nomes únicos, sem `;`;
- distância maior que zero;
- sem auto-laços;
- vizinhos visitados em ordem crescente do número da cidade;
- linhas inválidas são ignoradas e contadas ao carregar.

Cidades conhecidas do Ceará são posicionadas automaticamente. As demais são posicionadas por vizinhança e podem ser arrastadas. As posições ficam gravadas no arquivo ao salvar.

## Compilar

### Linux

```bash
sudo apt install build-essential libgtk-3-dev
make
./rotas-gps
```

### Windows (MSYS2, terminal UCRT64)

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-gtk3
windres res/app.rc -O coff -o res/app_res.o
gcc -std=gnu11 -O2 -mwindows src/main.c src/grafo.c src/geo.c src/mapa.c res/app_res.o \
    -o Rotas-GPS.exe $(pkg-config --cflags --libs gtk+-3.0) -lm
```

Para distribuir, copie as DLLs de `ucrt64/bin` e as pastas `share/glib-2.0/schemas` (compilada), `share/icons` e `lib/gdk-pixbuf-2.0` para junto do `.exe`.

### Cross-compilação (Linux para Windows)

O `.exe` do release foi gerado com `./build_windows.sh`, que usa `mingw-w64` e o GTK3 `win-64` do conda-forge (via `micromamba`). O script monta a pasta `dist/Rotas-GPS` com as DLLs necessárias, calculadas por dependência.

## Estrutura do código-fonte

```text
src/grafo.c/.h        Núcleo: matriz + lista, BFS, DFS, Dijkstra, ciclos, arquivos, relatórios (sem GTK)
src/geo.c/.h          Coordenadas de cidades do Ceará e posicionamento automático
src/mapa.c/.h         Widget do mapa em Cairo (desenho, zoom, arrastar, animações)
src/main.c            Janela, abas, diálogos e menus
src/dados_embutidos.h rotas.txt e arquivos de teste embutidos no programa
res/                  Ícone, manifesto e recurso do Windows
teste_estresse.c      Testes do núcleo (remoção/renumeração, limite de 100, arquivos, UTF-8/Latin-1)
dados-originais/      Arquivos .txt do projeto de terminal original
```

## Testes realizados

- O núcleo foi comparado com o `main.c` original usando os mesmos dados. Dijkstra (508 km de Fortaleza a Juazeiro do Norte), BFS, DFS, grupos de alcance e detecção de ciclo deram resultados idênticos. Os arquivos `teste_*.txt` também.
- O núcleo e a interface (versão Linux) foram executados com AddressSanitizer e UBSan, sem erros restantes.
- O pacote Windows foi cross-compilado e tem todas as DLLs resolvidas, **mas o `.exe` ainda não foi executado em um Windows real**. Se algo falhar, abra uma *issue* descrevendo a mensagem ou o comportamento.

## Licença

O projeto original é licenciado sob **Apache 2.0** (arquivo `LICENSE` do repositório de origem). As DLLs distribuídas no `.zip` do Windows (GTK, GLib, Cairo, Pango e outras) vêm do conda-forge e têm licenças próprias, em sua maioria LGPL.
