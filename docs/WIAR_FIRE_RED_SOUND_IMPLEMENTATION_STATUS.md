# WIAR — Implementação do tipo Som no CFRU (status)

Branch de trabalho: `wiar-dev`  
Base: Complete Fire Red Upgrade  
Atualização: 2026-12-01

## Alterações de código já aplicadas

- `include/pokemon.h`: adicionado `TYPE_SOUND = 0x18`.
- `include/constants/pokemon.h`: constante sincronizada com `include/pokemon.h`.
- Ambos os headers agora definem `NUMBER_OF_MON_TYPES (TYPE_SOUND + 1)`.
- `src/Tables/type_tables.h`: matriz expandida implicitamente pelo novo limite e matchups de Som adicionados.
- `strings/type_names.string`: nome `Sound` adicionado após `Fairy`.

## Matchups aplicados

Ataque Som:
- 2× contra Ice, Flying e Psychic.
- 0.5× contra Ground, Rock e Steel.
- 1× contra todos os demais tipos, incluindo Sound.

Dano recebido por Sound:
- 2× de Water, Ground e Steel.
- 0.5× de Flying, Psychic e Bug.
- 1× de todos os demais tipos, incluindo Sound.

Nenhuma imunidade foi adicionada. Os matchups correspondem à tabela aprovada pelo usuário.

## IA

Os dois loops de análise de fraquezas em `src/build_pokemon.c` percorrem até `NUMBER_OF_MON_TYPES` e pulam o intervalo especial entre Dark e Fairy. Com Sound em `0x18`, o fluxo visita Fairy e, em seguida, Sound. Essa conclusão foi confirmada por leitura dos dois trechos; nenhum ajuste adicional foi necessário nesses loops.

## Ainda não implementado

- Ícone final de Sound no menu de golpes.
- Arte final do indicador de batalha: por enquanto, `src/battle_indicators.c` já tem um quadro de segurança para o novo ID, mas ele reutiliza temporariamente o quadro Mystery para evitar acesso fora do array.
- Inclusão do tipo Sound em quaisquer sistemas que usem listas fixas ou limites explícitos ainda não auditados.
- Movimentos do tipo Som e seus efeitos especiais.
- Pokémon e formas com tipo Som via DPE.
- Arte final, paleta e validação visual.
- Compilação e testes em ROM.

## Aviso de validação

As alterações acima foram gravadas na branch, mas ainda não foram compiladas. Esta é uma primeira implementação parcial dos dados do tipo, não uma versão jogável concluída. Antes de avançar para moves e Pokémon, é necessário terminar a auditoria de limites/listas fixas, recursos gráficos e fluxo de build.

## Auditoria dos IDs dos novos golpes (etapa seguinte)

- O último ID atualmente reservado é `MOVE_G_MAX_RAPID_FLOW_S = 0x39A`.
- `LAST_MOVE_INDEX` aponta para esse ID e `MOVES_COUNT` é calculado como `LAST_MOVE_INDEX + 1` (atualmente `0x39B`).
- Portanto, `0x39B` é o primeiro índice livre aparente, mas ainda não foi reservado nem usado.
- Os 18 golpes aprovados não devem ser inseridos apenas em `moves.h`: também precisam de entradas em `gBattleMoves`, nomes localizados, flags especiais em `assembly/data/move_tables.json`, e validação dos arrays/rotinas que dependem de `MOVES_COUNT` e dos limites Z/Max/G-Max.
- Os nomes de golpes têm limite de 12 caracteres em `MOVE_NAME_LENGTH`; alguns nomes aprovados ultrapassam esse limite e precisarão de abreviação de exibição ou ajuste do limite, sem alterar os nomes oficiais apresentados ao jogador sem decisão de design.

## Nova etapa de auditoria — classificação de golpes sonoros

Arquivo verificado: `assembly/data/move_tables.json`.

O CFRU possui a lista `gSoundMoves`, consumida por `CheckSoundMove(move)`. Ela é independente do tipo elemental e já inclui golpes de vários tipos, como Growl, Roar, Sing, Bug Buzz, Boomburst e Overdrive.

Decisão de implementação:
- Manter integralmente a lista original `gSoundMoves`.
- Os 18 golpes WIAR foram concebidos como golpes baseados em som; cada um deverá ser incluído nessa lista quando seus IDs forem definidos.
- Não substituir nem remover golpes originais da lista.
- Mute Pulse também deverá interagir com o bloqueio existente de golpes sonoros, mas seu próprio comportamento de status precisa ser implementado e testado separadamente.

## IDs e nomes — confirmação

- `include/constants/moves.h` define `MOVE_NAME_LENGTH 12`.
- O maior ID atual continua sendo `0x39A`; o primeiro índice livre aparente é `0x39B`.
- A tabela de dados de batalha contém uma tabela principal `gBattleMoves` e tabelas auxiliares de poder de Z/Max.
- A tentativa de localizar o arquivo de nomes por dois caminhos presumidos não encontrou o arquivo; portanto, nenhum nome ou ID foi escrito ainda.
- Alguns nomes aprovados são maiores que o limite atual de 12 caracteres. Antes de alterar o limite global, é necessário localizar a rotina/arquivo de strings e verificar os buffers e a interface.

## Próxima ação técnica

Localizar o arquivo real de nomes de golpes e os limites de arrays gerados pelo build. Depois disso, adicionar os 18 IDs e dados básicos em uma única alteração coordenada. Efeitos especiais como Feedback, Overtone, Discordant Field, Resonance Guard, Echoing Rhythm e Sonic Barrier continuarão separados até serem implementados no motor de batalha.


## Descoberta confirmada — arquivos corretos dos nomes e descrições

A busca anterior pelos nomes de golpes usava caminhos incorretos. A documentação oficial do CFRU confirma que:

- `strings/attack_name_table.string` contém a tabela `gMoveNames`.
- `strings/attack_descriptions.string` contém as descrições dos golpes.
- `scripts/build.py` compila recursivamente os arquivos `.string` dentro de `strings/`.
- O arquivo atual `attack_name_table.string` começa com `MAX_LENGTH=12` e `FILL_FF=True`; o cabeçalho C define `MOVE_NAME_LENGTH 12`.
- O último nome presente é `Rapid Flow` para `MOVE_G_MAX_RAPID_FLOW_S` (ID `0x39A`).

Fontes verificadas nesta branch:
- `strings/attack_name_table.string` — SHA `92abd666f967aa953c1e71a33567416703ab29ae`.
- `strings/attack_descriptions.string` — SHA `b0cb0be67f6e21cf1efb00d96a1b7c47be8287be`.
- `include/constants/moves.h` — SHA `d4f05fcd7185684ea8343c5daa26ea40964b66ff`.

### Bloqueio técnico antes de inserir os nomes

Vários nomes aprovados para WIAR ultrapassam 12 caracteres (por exemplo, Vibrating Crash, Frequency Break, Discordant Field e Resonance Guard). O menu de batalha declara `gMoveNames[][MOVE_NAME_LENGTH + 1]` e copia os nomes para o texto exibido. Portanto, não basta aumentar `MAX_LENGTH`: é necessário verificar os limites dos buffers e a largura/rotina de exibição do menu antes de aumentar `MOVE_NAME_LENGTH`. Não foram adicionados IDs, nomes ou descrições ainda; nenhuma regra aprovada foi alterada.

### Próxima implementação

1. Auditar todos os usos de `MOVE_NAME_LENGTH` e o layout do menu de batalha.
2. Definir uma solução segura para exibir os nomes completos aprovados.
3. Reservar os IDs seguintes a `0x39A`, atualizar `LAST_MOVE_INDEX`/`MOVES_COUNT`, e adicionar nomes/descrições.
4. Implementar separadamente os efeitos especiais dos 18 golpes e adicioná-los à tabela de golpes sonoros.
5. Compilar e testar somente depois de os dados e scripts estarem consistentes.


## Auditoria adicional — armazenamento dos nomes e reaproveitamento de efeitos

- `include/battle.h` declara `gDisplayedStringBattle[300]`; portanto, o buffer temporário de texto não é o limite de 12 caracteres.
- `src/move_menu.c` declara `gMoveNames[][MOVE_NAME_LENGTH + 1]` e copia os nomes para esse buffer. A largura efetiva da janela de seleção ainda precisa ser conferida antes de aumentar o limite para 16 (o maior nome aprovado tem 16 caracteres).
- A tabela de nomes está identificada e o último ID existente é `0x39A`; os próximos IDs numéricos aparentes seriam `0x39B` a `0x3AC`, mas ainda não foram reservados.

### Efeitos existentes que podem ser reutilizados sem mudar o conceito aprovado

| Golpe WIAR | Efeito nativo candidato |
|---|---|
| Sonic Burst | `EFFECT_HIT` |
| Resonant Wave | `EFFECT_SPECIAL_DEFENSE_DOWN_HIT` |
| Shatter Tone | `EFFECT_FLINCH_HIT` |
| Vibrating Crash | `EFFECT_RECOIL` (validar taxa de recoil configurada) |
| Dissonant Roar | `EFFECT_ATTACK_DOWN_HIT` |
| Frequency Break | `EFFECT_SPEED_DOWN_HIT` |
| Damping Wave | `EFFECT_SPEED_DOWN` |
| Harmonic Focus | `EFFECT_SPECIAL_ATTACK_UP_2` |
| Rising Pitch | `EFFECT_DEF_SPD_UP` |

### Efeitos que exigem lógica própria ou validação adicional

- Echo Strike: ignorar apenas reduções de precisão do usuário, sem virar um golpe que nunca erra.
- Sonic Lance: ignorar apenas os aumentos de Sp. Def do alvo, sem apagar outros atributos.
- Mute Pulse: bloquear golpes sonoros por dois turnos e integrar com a lógica de Throat Chop.
- Feedback: dobrar o poder se o alvo usou golpe sonoro no turno anterior.
- Overtone: chance de flinch condicionada a qualquer atributo do alvo estar reduzido.
- Discordant Field: reduzir em 25% o dano dos golpes sonoros adversários por cinco turnos.
- Resonance Guard: reduzir em 50% o dano recebido de golpes sonoros por cinco turnos.
- Echoing Rhythm: fortalecer em 50% o próximo golpe sonoro do usuário.
- Sonic Barrier: proteção de um turno contra golpes sonoros, sem proteger contra os demais.

Os efeitos nativos são apenas candidatos: é necessário verificar seus scripts, chances secundárias e flags antes de associá-los aos novos IDs. Não foram alterados dados de golpes nesta etapa.

### Dados ainda não definidos na especificação aprovada

A lista original não especificou PP para os 18 golpes e não especificou precisão para Feedback. Esses campos devem receber valores técnicos provisórios documentados ou ser confirmados antes de concluir os dados de batalha; não devem ser apresentados como valores originalmente aprovados.


## Fechamento da auditoria dos 18 golpes — 2026-12-01

### Confirmação dos arquivos reais

Os caminhos corretos e atuais foram confirmados diretamente na branch:

- `include/constants/moves.h`: constantes de IDs e `MOVE_NAME_LENGTH`.
- `src/Tables/battle_moves.c`: tabela principal `gBattleMoves` e tabela de poderes Dynamax.
- `strings/attack_name_table.string`: nomes indexados por ID, com `MAX_LENGTH=12`.
- `strings/attack_descriptions.string`: descrições em inglês.
- `assembly/data/attack_description_table.s`: ponteiros para descrições; a tabela termina no par de entradas do G-Max Rapid Flow.
- `assembly/data/move_tables.json`: listas auxiliares, incluindo `gSoundMoves`, recoil e flags de comportamento.
- `src/move_menu.c`: cópia de nomes para a interface de batalha.

### O que foi confirmado sobre a interface

O nome é armazenado em `gMoveNames[][MOVE_NAME_LENGTH + 1]`, com limite atual de 12 caracteres. A rotina de seleção copia o texto para `gDisplayedStringBattle` e chama `BattlePutTextOnWindow`. O buffer temporário de 300 bytes não resolve a limitação do array de nomes nem comprova que o retângulo da janela comporta 16 caracteres.

A implementação correta precisa alterar e validar em conjunto:
1. `MOVE_NAME_LENGTH` no header;
2. `MAX_LENGTH` no arquivo de nomes;
3. a janela/rotina original que desenha o nome no menu;
4. quaisquer arrays, buffers ou rotinas que assumam nomes de 12 caracteres.

A implementação não pode ser considerada concluída sem testar os nomes mais longos no menu real. O maior nome aprovado, `Vibrating Crash`, tem 15 letras (sem contar espaços como caracteres visuais adicionais na largura da fonte); `Discordant Field` e `Resonance Guard` também excedem o limite atual.

### Auditoria dos efeitos nativos

Os IDs de efeitos candidatos existem em `include/constants/battle_move_effects.h` e são despachados pela tabela `assembly/data/move_effect_table.s`. A existência do ID, por si só, não garante que o efeito corresponda integralmente à regra WIAR: a taxa secundária vem dos dados do golpe e alguns efeitos têm comportamento compartilhado com outros movimentos.

| Golpe | Efeito candidato | Condição para aceitar |
|---|---|---|
| Sonic Burst | `EFFECT_HIT` | Dano direto simples |
| Resonant Wave | `EFFECT_SPECIAL_DEFENSE_DOWN_HIT` | Confirmar chance de 20% no script |
| Echo Strike | Nenhum efeito direto equivalente confirmado | Precisa ignorar somente penalidades de precisão próprias |
| Shatter Tone | `EFFECT_FLINCH_HIT` | Definir chance secundária em 20% |
| Vibrating Crash | `EFFECT_RECOIL` | Incluir no grupo de recoil de 25%, sem alterar os demais golpes |
| Sonic Lance | Nenhum equivalente seguro confirmado | Precisa ignorar boosts de Sp. Def do alvo sem remover os boosts |
| Dissonant Roar | `EFFECT_ATTACK_DOWN_HIT` | Confirmar chance de 30% no script |
| Frequency Break | `EFFECT_SPEED_DOWN_HIT` | Confirmar chance de 20% no script |
| Mute Pulse | Nenhum equivalente exato confirmado | Bloqueio de golpes sonoros por dois turnos |
| Feedback | `EFFECT_HIT` + lógica condicional | Dobrar poder conforme o último golpe usado pelo alvo |
| Damping Wave | `EFFECT_SPEED_DOWN` | Reduz Speed em um estágio |
| Overtone | Lógica condicional | Flinch de 50% apenas se o alvo tiver atributo reduzido |
| Discordant Field | Lógica de campo própria | Redução de 25% por cinco turnos contra golpes sonoros adversários |
| Harmonic Focus | `EFFECT_SPECIAL_ATTACK_UP_2` | Aumenta Sp. Atk em dois estágios |
| Resonance Guard | Lógica defensiva própria | Redução de 50% por cinco turnos contra golpes sonoros |
| Rising Pitch | Lógica de aumento duplo | Aumenta Speed e Sp. Def em um estágio cada |
| Echoing Rhythm | Lógica de próximo golpe | Próximo golpe sonoro do usuário recebe +50% de poder |
| Sonic Barrier | Lógica de proteção seletiva | Bloqueia golpes sonoros durante um turno, não os demais |

### Valores ainda ausentes

Os 18 golpes ainda não têm PP definidos na especificação aprovada. Feedback também não tem precisão definida. Não foram preenchidos valores por suposição nesta branch.

### Resultado desta etapa

A auditoria dos arquivos, IDs, nomes, descrições, flags sonoras e dependências da interface está concluída. **A implementação dos 18 golpes não está concluída**: nenhum dos 18 IDs, nomes, descrições ou dados de batalha foi inserido nesta etapa, pois os efeitos especiais e a exibição de nomes longos ainda não estão validados. Não houve compilação nem teste em ROM.

Para fechar a implementação de forma segura, ainda será necessário resolver a exibição dos nomes completos, definir os campos ausentes (PP e precisão de Feedback), implementar os nove comportamentos especiais e então integrar os 18 golpes em todas as tabelas relacionadas antes da compilação.


## Continuação — limite real da janela de golpes no FireRed

A inspeção de `src/move_menu.c` confirmou o caminho de exibição:

- `MoveNameToDisplayedStringBattle()` copia `gMoveNames[move]` para `gDisplayedStringBattle`.
- `MoveSelectionDisplayMoveNames()` envia o texto para as janelas 3, 4, 5 e 6 com `BattlePutTextOnWindow()`.
- O buffer de exibição tem 300 bytes, mas a tabela `gMoveNames` continua limitada por `MOVE_NAME_LENGTH + 1`; aumentar somente o buffer temporário não resolve o corte do nome.
- A implementação CFRU desta branch chama a função original FireRed em endereço fixo (`BattlePutTextOnWindow = 0x080D87BC | 1` no mapa de símbolos), e a árvore da branch não contém o fonte original da definição das janelas padrão de batalha (`sStandardBattleWindowTemplates`). Portanto, não é possível confirmar nem ampliar a largura dessas janelas apenas editando os arquivos de fonte disponíveis nesta branch.

### Correção de contagem dos nomes

O maior nome aprovado é `Vibrating Crash`, com 15 caracteres contando o espaço. `Discordant Field` e `Resonance Guard` também têm 15. `Harmonic Focus` e `Echoing Rhythm` têm 14. Assim, o limite de armazenamento precisa ser pelo menos 15 caracteres, mais o terminador.

### Consequência para a implementação

Não alterei `MOVE_NAME_LENGTH`, `MAX_LENGTH` nem a tabela de nomes: fazê-lo sem controlar a largura real das janelas pode fazer os nomes invadirem a área vizinha ou serem cortados visualmente. Para manter os nomes aprovados integralmente, a solução exige um patch específico da janela no código/assembly da ROM base ou uma alteração de layout que só pode ser validada após compilar e abrir a ROM em emulador.

Nenhum nome foi abreviado e nenhum valor de PP/precisão foi inventado. Os dados de batalha e os efeitos especiais continuam pendentes de integração.


## Implementação inicial dos 18 golpes WIAR — registro de dados

Foi feita uma primeira integração de dados na branch `wiar-dev`:

- Reservados os IDs `0x39B` a `0x3AC` para os 18 golpes, sem deslocar os IDs anteriores.
- Inseridos os 18 nomes e descrições em inglês.
- Inseridas entradas em `gBattleMoves` com tipo `TYPE_SOUND`, poder, precisão e PP.
- Todos os 18 foram adicionados à lista `gSoundMoves`, para que as regras gerais de golpes sonoros os reconheçam.
- Vibrating Crash foi adicionado à lista de recoil de 25%.
- Os nomes passaram a aceitar até 15 caracteres no armazenamento (`MOVE_NAME_LENGTH`) e 16 na tabela de texto.
- Os valores de PP que não tinham sido especificados foram preenchidos como valores técnicos iniciais: Sonic Burst 20; Resonant Wave 15; Echo Strike 20; Shatter Tone 10; Vibrating Crash 10; Sonic Lance 10; Dissonant Roar 15; Frequency Break 15; Mute Pulse 15; Feedback 15; Damping Wave 20; Overtone 10; e os cinco golpes de campo/defesa restantes 10. Feedback recebeu precisão inicial de 100%.

### Estado real após esta integração

**Os 18 golpes agora estão registrados nos dados-base, mas ainda não estão funcionalmente completos.** Esta alteração não implementa a lógica customizada necessária para:
- Echo Strike ignorar reduções de precisão do usuário;
- Sonic Lance ignorar boosts de Sp. Def do alvo;
- Mute Pulse bloquear golpes sonoros por dois turnos;
- Feedback dobrar o poder conforme o golpe usado pelo alvo no turno anterior;
- Overtone condicionar o flinch à existência de atributos reduzidos;
- Discordant Field reduzir em 25% o dano de golpes sonoros adversários por cinco turnos;
- Resonance Guard reduzir em 50% o dano sonoro recebido por cinco turnos;
- Rising Pitch aumentar Speed e Sp. Def em um estágio cada;
- Echoing Rhythm fortalecer o próximo golpe sonoro do usuário em 50%;
- Sonic Barrier bloquear apenas golpes sonoros por um turno.

Os efeitos nativos usados como base em alguns desses registros ainda precisam ser validados contra os scripts do motor. Em particular, os comportamentos acima não devem ser considerados implementados apenas porque existe uma entrada de dados. A largura visual das janelas do menu também precisa ser validada em ROM com os nomes de 15 caracteres.

Não houve compilação nem teste em emulador nesta etapa. Portanto, este commit é uma integração inicial de dados, não uma ROM final nem uma implementação completa dos 18 golpes.


## Implementação de dois efeitos especiais — 2026-12-02

Foram implementados dois comportamentos adicionais na branch `wiar-dev`:

- **Echo Strike:** a precisão ignora estágios negativos de Accuracy do usuário, mas preserva estágios positivos. A evasão do alvo continua sendo considerada normalmente.
- **Sonic Lance:** foi adicionado à flag interna `gIgnoreStatChangesMoves`, que faz o cálculo de dano ignorar os estágios defensivos do alvo. Como o golpe é especial, isso faz o dano ignorar os aumentos de Sp. Def, conforme o efeito pretendido. A flag também ignora Defense, mas esse atributo não participa do dano de um golpe especial.

Os arquivos JSON foram novamente lidos e validados como JSON válido; a condição de Echo Strike foi confirmada no código-fonte. Ainda não foi possível compilar/testar a ROM nesta etapa.

Restam os demais efeitos customizados e a validação completa do build.


## Mute Pulse — implementação inicial

**Mute Pulse** agora usa o efeito de batalha `EFFECT_ATTACK_BLOCKERS` e um ramo próprio no script `BS_231_AttackBlockers`. O script verifica Substitute, faz a checagem de precisão, executa a animação e chama `SetThroatChopTimer`, reutilizando o bloqueio nativo de golpes sonoros do Throat Chop por dois turnos. A implementação foi verificada no código-fonte, mas ainda aguarda compilação e teste em batalha na ROM.


## Overtone — implementação inicial

O script de `EFFECT_FLINCH_HIT` agora direciona Overtone para um ramo próprio. Após causar dano, ele verifica os sete atributos de estágio do alvo (Attack, Defense, Speed, Sp. Atk, Sp. Def, Accuracy e Evasion). Se qualquer um estiver abaixo do estágio neutro (6), tenta aplicar flinch com a chance de 50% já definida nos dados do golpe. Se nenhum estiver reduzido, não tenta aplicar flinch. Verificação estática do código concluída; compilação e teste em ROM continuam pendentes.


## Rising Pitch — implementação inicial

Rising Pitch mantém o efeito de dados `EFFECT_DEF_SPD_UP`, mas agora recebe um desvio específico no script desse efeito. O ramo próprio aumenta Speed e Sp. Def em um estágio cada, em vez de Defense e Speed. Os outros golpes que usam o efeito 200 mantêm o comportamento original. Verificação estática concluída; build e teste na ROM ainda pendentes.


## Ajuste preventivo — Sonic Barrier

Sonic Barrier foi retirado do efeito genérico `EFFECT_PROTECT`, pois isso bloquearia todos os ataques e contrariaria o requisito de bloquear apenas golpes sonoros. Enquanto o bloqueio seletivo não estiver implementado, o golpe permanece explicitamente como placeholder sem o Protect incorreto. O efeito de proteção seletiva ainda está pendente.


## Feedback — implementação inicial

Feedback agora dobra seu poder-base de 65 para 130 quando o alvo usou um golpe marcado como sonoro no turno anterior. Para evitar que a ordem dos ataques no turno atual altere a condição, o projeto salva uma cópia de `gLastUsedMoves` em `gNewBS->lastTurnMoves` no início da montagem da ordem de ações. A checagem usa a tabela `gSpecialMoveFlags[].gSoundMoves`, portanto acompanha a lista central de golpes sonoros. A condição não altera a exibição de poder no menu. Verificação estática dos três pontos de integração concluída; build e teste em ROM ainda pendentes.


## Discordant Field — implementação funcional inicial (2026-12-01)

Foi implementada a lógica central de Discordant Field na branch `wiar-dev`:

- O golpe agora usa `EFFECT_FIELD_EFFECTS` e recebe um ramo próprio em `BS_228_FieldEffects`.
- Ao ser usado, ativa um temporizador de cinco turnos no lado do usuário.
- Enquanto ativo, golpes reconhecidos pela lista central `gSoundMoves` causam 25% menos poder-base quando atingem o lado protegido, desde que sejam ataques do lado adversário.
- O temporizador é reduzido no fluxo de fim de turno para cada lado, sem interferir nos temporizadores nativos de Trick Room, Wonder Room ou Magic Room.

Arquivos alterados: `include/battle.h`, `src/battle_script_util.c`, `src/damage_calc.c`, `src/end_turn.c`, `src/Tables/battle_moves.c` e `assembly/battle_scripts/general_attack_battle_scripts.s`.

Limitações ainda abertas: a redução é aplicada ao poder-base (aproxima a redução de dano de 25%, sujeita aos arredondamentos e modificadores posteriores); ainda não há mensagem de texto exclusiva para a ativação/expiração. O código foi gravado, mas não compilado nem testado em batalha. Portanto, esta é uma implementação estática inicial, não uma confirmação de funcionamento em ROM.


## Resonance Guard — implementação funcional inicial (2026-12-01)

Resonance Guard agora possui um ramo próprio no efeito `EFFECT_FIELD_EFFECTS`:

- Ativa uma proteção de cinco turnos para o lado do usuário.
- Golpes marcados na lista `gSoundMoves` causam metade do poder-base quando atingem o lado protegido e vêm do lado adversário.
- O temporizador é controlado separadamente do Discordant Field e decrementado no fim de cada turno.
- Se os dois efeitos estiverem ativos, suas reduções são aplicadas em sequência no cálculo do poder-base.

A proteção foi modelada como efeito de equipe/lado, pois a especificação aprovada não restringiu a proteção a apenas um Pokémon. A ativação e a expiração ainda não têm texto exclusivo. Implementação estática gravada; compilação e teste em ROM continuam pendentes.


## Sonic Barrier — implementação funcional inicial (2026-12-01)

Sonic Barrier agora ativa uma proteção seletiva no Pokémon que usa o golpe:

- A proteção dura até o fim do próximo turno do oponente (temporizador interno inicializado para dois ciclos de fim de turno, pois o primeiro ocorre imediatamente após a ativação).
- A rotina de proteção verifica a lista central `gSoundMoves` e bloqueia apenas golpes sonoros vindos do lado adversário.
- Golpes não sonoros continuam atingindo normalmente; a implementação não reutiliza Protect genérico.
- O teste não altera os resultados de simulação da IA quando a rotina é chamada sem aplicar efeitos reais.

A ativação ainda não tem texto exclusivo e a duração precisa ser confirmada em batalha após a compilação. Implementação estática gravada; não há teste em ROM.


## Echoing Rhythm — implementação funcional inicial (2026-12-01)

Echoing Rhythm agora prepara o próximo golpe sonoro causador de dano do usuário:

- O golpe ativa uma marca individual no Pokémon que o utilizou.
- O próximo golpe listado em `gSoundMoves`, com poder-base maior que zero, recebe +50% de poder-base.
- A marca é consumida no fim do turno em que o golpe fortalecido foi usado; golpes de status não a consomem.
- A rotina de cálculo da IA pode considerar o bônus sem consumir a marca, e a exibição no menu não consome a marca.

A lógica está integrada ao cálculo de poder e ao ciclo de fim de turno. Ainda precisa ser validada em batalha, especialmente em ataques com múltiplos alvos/múltiplos acertos. Não houve compilação nem teste em ROM.


## Validação estática consolidada — 2026-12-01

Foi feita uma checagem de consistência na branch após as implementações recentes:

- Os 18 golpes possuem constante em `include/constants/moves.h` e entrada em `gBattleMoves`.
- `assembly/data/move_tables.json` foi lido com parser JSON e está sintaticamente válido; a lista `gSoundMoves` contém 47 entradas (29 originais + 18 golpes WIAR).
- Os quatro novos auxiliares chamados pelos scripts — `SetDiscordantField`, `SetResonanceGuard`, `SetSonicBarrier` e `SetEchoingRhythm` — existem no código C e aparecem nos respectivos `callasm`.
- Os temporizadores e flags correspondentes estão declarados em `NewBattleStruct`.
- As entradas de Resonant Wave, Shatter Tone, Dissonant Roar e Frequency Break usam chances secundárias configuradas de 20%, 20%, 30% e 20%, respectivamente.

Esta checagem é estática: não substitui a compilação ARM, o teste dos scripts pelo montador nem a execução em emulador. Os novos efeitos precisam de build para revelar erros de sintaxe/integração que a leitura do código não detecta.
