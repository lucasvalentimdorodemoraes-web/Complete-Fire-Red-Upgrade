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
