# ProjetoF · Mecânicas e arquitetura do protótipo Python

Este documento descreve a versão em Python da pasta ProjetoF-main. A análise combina leitura dos arquivos em `src/` e `data/` com testes locais sem janela. As mudanças da versão Godot ficam fora deste documento.

O jogador escolhe um monstro, passa pelo Ninho e enfrenta três adversários em sequência. Entre as lutas, volta à cidade com o mesmo monstro e a vida que sobrou. **A decisão que mais afeta o combate é quando passar o turno.** O ataque básico pode ser repetido livremente, e os inimigos só respondem quando o jogador encerra sua vez.

## 1. Como uma partida acontece

| Etapa | Ação do jogador | O que o código faz |
|---|---|---|
| Entrada | Abrir o jogo | O menu cria um mundo com um jogador de teste e pula para a escolha inicial. |
| Escolha | Clicar no nome de uma das três criaturas | O jogo cria um exemplar da espécie e o coloca no primeiro Ninho. |
| Cidade | Clicar na construção de missão | A tela de aventura recupera a etapa atual da Caçada Inicial. |
| Aventura | Clicar em **Combat 1** | O jogo prepara os participantes, avança o índice da missão e abre a batalha. |
| Combate | Usar **Atacar** ou **Finalizar Turno** | O jogo aplica o dano e verifica se algum lado ficou sem combatentes aptos. |
| Retorno | Entrar novamente na missão pela cidade | A aventura abre na etapa seguinte, independentemente de vitória ou derrota. |

O nome do botão permanece **Combat 1** nas três etapas. O inimigo muda porque a missão guarda o índice da etapa em memória.

## 2. Monstros e escolha inicial

A escolha é fixa. [ChoosefmState](src/gamestates/choosefm_state.py) consulta os IDs 1, 2 e 3 e apresenta as imagens e os nomes. A tabela mostra o efeito dos atributos no combate atual.

| Monstro inicial | Vida | Voracidade | Dano por golpe | Média por golpe |
|---|---:|---:|---:|---:|
| Spider Turtle | 80 | 6 | 7–12 | 9,5 |
| Jacaré Cerberus | 60 | 5 | 6–11 | 8,5 |
| Tigre Mamute | 50 | 7 | 8–13 | 10,5 |

A Spider Turtle suporta mais dano. O Tigre Mamute precisa, em média, de menos golpes para vencer. O Jacaré Cerberus tem mais Resistência que os outros dois, mas a fórmula atual ignora a defesa. Por isso, ele começa com menos vida e menos dano que a Spider Turtle sem receber uma compensação mecânica pela Resistência.

### O que cada atributo faz

| Atributo | Uso no Python |
|---|---|
| Robustez | Define a vida máxima e a vida inicial. |
| Voracidade | Define a parte fixa do dano de cada ataque. |
| Resistência | Inicializa o campo `defesa`. A aplicação de dano desconta o valor integral do golpe. |
| Agilidade | Fica armazenada. A ordem dos lados é fixa e o jogador sempre começa. |
| Astúcia e Adaptabilidade | Ficam armazenadas. Nenhuma regra da batalha consulta esses valores. |

Cada [Monster](src/entities/monster.py) começa no nível 1, com condições vazias, seis bônus temporários zerados e os indicadores de ferimento e morte desligados. Existe um método para zerar bônus ao fim da luta, mas o fluxo de saída de combate não o chama. Não há ganho de experiência nem subida de nível.

O [catálogo](data/monsters.json) contém dez espécies, cada uma com duas habilidades descritas por nome, texto e tipo. O combate só executa o ataque básico. Por exemplo, **Punhos Incandescentes** menciona dano contínuo, mas nenhum efeito de queimadura é aplicado.

Quatro espécies têm imagem própria. Além das três iniciais, há o Pavão Tucano. Os IDs 6 a 10 apontam para imagens ausentes e o [carregador](src/utils/image_utils.py) prevê uma imagem substituta. Já a Miragem do Deserto, ID 5, não tem a chave `Imagem`, obrigatória no construtor. Instanciá-la falha antes de chegar ao carregador.

## 3. Ninho e gerenciamento da cidade

O [mundo](src/entities/world.py) cria um jogador e um [Ninho](src/entities/nest.py) para cada par de nome e IP recebido. O Ninho mantém proprietários, dinheiro, comida, construções, coleção de monstros e uma lista separada de participantes da luta. A partida padrão usa apenas o primeiro Ninho.

Há duas construções clicáveis. Cada uma recebe o evento do mouse e verifica se o clique esquerdo atingiu sua área de 128 × 128 pixels.

- **Depósito de monstros** — [MonsterStorage](src/entities/constructions/monster_storage.py) recebe a coleção do Ninho e tenta abrir uma janela com imagens, nome, ID e paginação. A grade comporta quatro colunas e duas linhas por página. O campo de capacidade vale 10, mas adicionar um monstro não verifica esse limite. O clique em uma ficha não altera a equipe.
- **Saída para missão** — [GoToMission](src/entities/constructions/go_to_mission.py) chama a função de transição recebida da tela de gerenciamento. A escolha de quem vai lutar acontece depois, ao iniciar o encontro.

**Limitação verificada no depósito.** Ao abrir a janela com a Spider Turtle, [ItemGrid](src/view/ui_components/item_grid.py) tentou carregar apenas `spider_turtle.png` a partir da raiz e gerou `FileNotFoundError`. A escolha inicial e a batalha usam o caminho completo guardado em `image_file_path`.

Dinheiro e comida começam em zero. [Construction](src/entities/constructions/construction.py) já contém preço, nível, limite de nível e uma condição para melhoria. A casa de comida aparece na enumeração. O fluxo da cidade ainda não oferece produção, alimentação, compra ou melhoria. Os métodos de salvar e carregar monstros estão vazios.

## 4. Expedição e progressão

A única missão em [quests.json](data/quests.json) é `Cacada Inicial`. O [leitor de missões](src/routes/quest.py) exige exatamente três etapas para missões do tipo combate. Encontros e chefes precisam ter uma lista não vazia de IDs inteiros.

| Etapa | Tipo | Adversário | Vida | Dano por golpe |
|---|---|---|---:|---:|
| 1 | Encontro | Spider Turtle | 80 | 7–12 |
| 2 | Encontro | Jacaré Cerberus | 60 | 6–11 |
| 3 | Chefe | Tigre Mamute | 50 | 8–13 |

O chefe usa os atributos normais da espécie e as mesmas regras de ataque dos encontros. Não há multiplicador, fase especial ou recompensa por derrotá-lo.

### Como a etapa é resolvida

1. [QuestState](src/gamestates/quest_state.py) procura a missão pelo nome e cria um [QuestRuntime](src/entities/quest_runtime.py) apenas na primeira entrada.
2. Ao clicar no botão, [NodeCombatResolver](src/entities/node_combat_resolver.py) transforma cada ID da etapa em um inimigo novo, com vida cheia.
3. O primeiro monstro da coleção do primeiro Ninho entra na lista de combate. O código reutiliza o próprio objeto, preservando a vida e os ferimentos.
4. O mundo reúne os participantes. O método `advance_node()` incrementa o índice **antes de a batalha começar**.
5. Ao fim da luta, o jogador volta ao gerenciamento. A próxima visita lê o índice já incrementado.

A rota é linear. Cada etapa tem tipo e IDs de monstros, sem ligações para caminhos alternativos. O [README original](README.me) menciona cinco batalhas como ideia de aventura, mas o arquivo de dados e a validação implementam três.

**Depois do chefe**, o índice passa de 2 para 3. O método de avanço retorna falso e existe uma consulta `is_finished()`, mas a tela ignora ambos. Na visita seguinte, o jogo tenta acessar a quarta posição de uma lista de três elementos e gera `IndexError`. Também não há uma tela de conclusão ou reinício automático.

## 5. Combate por turnos

A classe [Battle](src/entities/battle.py) controla o turno por **lado**. Ela recebe uma lista de grupos aliados, um por Ninho, e uma lista de inimigos. As consultas de combatentes aptos excluem quem estiver ferido ou morto. A [interface](src/view/combat/combat_view.py) desenha aliados à esquerda, inimigos à direita e o valor de vida de cada participante.

### Ataque do jogador

O jogador começa. **Atacar** usa o primeiro aliado apto contra o primeiro inimigo apto. Os métodos de seleção já existem, mas escolhem automaticamente a primeira posição. O jogador ainda não aponta atacante e alvo com o mouse.

```text
dano = Voracidade do atacante + inteiro aleatório entre 1 e 6
vida restante = vida anterior do alvo − dano
```

Cada golpe sorteia um novo valor. Não há teste de acerto, crítico, redução por armadura, custo de energia ou limite de ações. O ataque registra uma mensagem em `Battle.log` e mantém o turno do jogador.

**Exemplo.** Um Tigre Mamute com Voracidade 7 tira 4 no dado. A Spider Turtle perde 11 pontos e cai de 80 para 69. A Resistência 7 da defensora não reduz o dano. Se o jogador clicar em Atacar de novo, o Tigre desfere outro golpe imediatamente.

### Resposta inimiga

**Finalizar Turno** transfere o controle aos inimigos, mesmo se o jogador ainda não atacou. Cada inimigo apto escolhe um aliado aleatório e usa a mesma fórmula de dano uma vez. Ao final da sequência, o controle volta ao jogador. A Agilidade não interfere na ordem.

Há uma diferença importante para grupos maiores. A lista de alvos é montada no início da resposta inimiga. Durante essa resposta, o código só remove quem está morto. Um aliado recém-ferido ainda pode receber outro golpe na mesma sequência.

### Ferimento, morte e fim de batalha

| Situação | Resultado |
|---|---|
| Primeiro golpe que reduz a vida a zero ou menos | `kill()` fixa a vida em zero e ativa `ferido`. |
| Novo golpe fatal em um monstro já ferido | `kill()` ativa `morto`. |
| Nenhum aliado apto | Vitória dos inimigos. |
| Nenhum inimigo apto e pelo menos um aliado apto | Vitória do jogador. |
| Uso direto de `heal()` | Restaura a vida e limpa condições, mas conserva os indicadores de ferimento e morte. |

Nos duelos da missão, o primeiro ferimento já decide a luta. O [estado de combate](src/gamestates/combat_state.py) verifica o vencedor após as ações, imprime o resultado no terminal e pede a volta ao Ninho. Ao sair, descarta a batalha e limpa as listas de combate do mundo. A coleção continua existindo.

Uma derrota deixa o único aliado ferido. A próxima missão escolhe esse mesmo exemplar, e a batalha o exclui dos participantes aptos. A cidade não oferece tratamento. Mesmo chamar `heal()` diretamente não o torna apto.

**Esc** pede a volta ao menu. Como a atualização do menu cria outro mundo automaticamente, o jogador retorna à escolha inicial. O estado persistente da missão pode conservar o índice anterior, pois recriar o mundo não recria o controlador de estados.

## 6. Arquitetura e decisões de design

### Máquina de estados

[main.py](src/main.py) cria [Game](src/game.py), que inicializa Pygame, a interface, os dados e o controlador. A janela usa 1366 × 768, com limite configurado de 60 FPS. O laço lê eventos, acumula tempo para atualizações, desenha o estado ativo, sobrepõe a interface e a grade de depuração e apresenta o quadro.

O padrão **State** separa as telas. Cada estado recebe eventos, atualiza a lógica e desenha sua parte. Ao solicitar uma mudança, ele registra o destino. O [StateController](src/controllers/state_control.py) processa o pedido depois da atualização, chama `on_exit()`, troca a instância e executa `on_enter()`.

```text
MENU → CHOOSEFM → MANAGEMENT → QUEST → COMBAT
                      ↑                   │
                      └───────────────────┘
```

A duração dos objetos explica o que se mantém de uma tela para outra.

| Objeto | Duração | Consequência |
|---|---|---|
| `Game.world` | Até o menu criar outro mundo | O jogador, o Ninho e o exemplar escolhido sobrevivem às trocas normais de tela. |
| `QuestState` e seu `QuestRuntime` | O controlador reutiliza a mesma instância | O índice da missão permanece entre as batalhas. |
| `MenuState`, `ChoosefmState`, `ManagementState` e `CombatState` | Uma instância por entrada | As telas e seus controles são reconstruídos. |
| `Battle` | Uma luta | A vez atual e o histórico de golpes deixam de existir ao sair. |

Essa persistência dura apenas enquanto o processo está aberto. O programa lê os catálogos em JSON e não grava a partida em disco.

### Separação de responsabilidades

| Pasta | Responsabilidade | Exemplo |
|---|---|---|
| [entities](src/entities/) | Regras e dados em memória | `Battle` calcula dano, `Monster` controla ferimentos e `QuestRuntime` guarda o progresso. |
| [gamestates](src/gamestates/) | Coordenação das ações e telas | `CombatState` recebe o clique, consulta a seleção, executa a regra e decide a transição. |
| [view](src/view/) | Apresentação e controles | `CombatView` mantém imagens e rótulos de vida. `DisplayGrid` pagina a coleção. |
| [controllers](src/controllers/) | Coordenação de estados e acesso à rede | `StateController` troca telas e `LanControl` encaminha pedidos de conexão. |
| [routes](src/routes/) | Leitura e busca nos catálogos locais | `GameDatabase` reúne monstros, missões, itens e habilidades. |
| [network](src/network/) | Comunicação local | `GameHost` e `GameClient` trocam mensagens via ZeroMQ. |
| [utils](src/utils/) | Recursos usados em várias telas | Caminhos de imagem, redimensionamento e grade de posicionamento. |

A separação é parcial. O cálculo de dano pode ser testado diretamente sem abrir a tela. Já as construções carregam imagens, tratam cliques e desenham a si mesmas. A seleção automática dos combatentes também está na camada visual.

### Dados e rede

O [GameDatabase](src/routes/routeControl.py) agrupa leitores de arquivos locais. [MonstersDB](src/routes/monsters.py) distingue o registro da espécie do exemplar em jogo. Consultar um ID com `get_monster_by_id()` cria um novo objeto. Por isso, dois Tigres Mamutes em lados opostos têm vidas independentes. [items.json](data/items.json) e [skills.json](data/skills.json) contêm listas vazias. As descrições de habilidades estão nos próprios registros das espécies.

A rede usa ZeroMQ via TCP na porta 5555. O anfitrião usa um socket `ROUTER`, registra identidades e envia confirmações. O cliente usa `DEALER`. Existem telas para criar sala, conectar por IP e listar participantes. Na execução padrão, [MenuState.update()](src/gamestates/menu_state.py) força `skip_menu = True` e inicia o mundo de teste. As mensagens de rede não sincronizam escolhas, missões, vida ou turnos.

## 7. Verificações feitas no Python

Os testes usaram Pygame com vídeo e áudio virtuais, eventos de botão simulados e chamadas diretas às classes. Eles verificam a lógica descrita, sem avaliar o acabamento visual ou uma sessão entre computadores.

| Verificação | Resultado observado |
|---|---|
| Escolher Tigre Mamute e repetir Atacar sem finalizar o turno | Vitória nos três encontros, com os 50 pontos de vida iniciais preservados. |
| Reabrir a missão após o terceiro combate | `IndexError` ao consultar a etapa seguinte. |
| Abrir o depósito com Spider Turtle a partir da raiz do projeto | `FileNotFoundError` ao carregar a imagem pelo nome isolado. |
| Passar os turnos até a derrota da Spider Turtle e chamar `heal()` | A vida voltou a 80, mas a criatura continuou ferida e fora da lista de aliados aptos. |

O protótipo já conecta escolha inicial, cidade, missão e combate. Para interpretar o alcance dessa versão, vale distinguir as **regras executadas** das estruturas reservadas para expansão. Caminhos ramificados, recompensas, habilidades acionáveis, tratamento no Ninho, salvamento e partidas sincronizadas ainda não fazem parte do ciclo Python.
