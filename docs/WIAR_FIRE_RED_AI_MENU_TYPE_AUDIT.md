# WIAR — FireRed Type Som: auditoria de menu e IA (etapa 3)

Branch: `wiar-dev`  
Status: auditoria estática complementar. Nenhum código de jogo alterado.

## Novo bloqueio confirmado: IA ignora o intervalo 0x12–0x16

Em `src/build_pokemon.c`, na rotina que limita fraquezas ao montar equipes, o laço percorre `moveType` de 0 até `NUMBER_OF_MON_TYPES`, mas contém:

```c
if (moveType > TYPE_DARK && moveType < TYPE_FAIRY)
    moveType = TYPE_FAIRY; // Skip right to fairy
```

Isso pula todos os IDs entre Dark (`0x11`) e Fairy (`0x17`). Logo, se Sound receber `0x12`, o construtor de equipes da IA não contará as fraquezas a golpes Som nessa verificação. A rotina precisa ser alterada para reconhecer o novo tipo, ou o ID escolhido precisa ficar fora desse intervalo — respeitando também todas as outras tabelas e limites do motor.

## Menu de golpes: índice de ícone

Em `src/move_menu.c`:

- `MoveSelectionDisplayMoveType()` obtém o tipo real do golpe e chama `blit_move_info_icon(8, moveType + 1, 2, 3)`.
- A efetividade visual consulta o mesmo `moveType` e compara com `monType1`, `monType2` e `monType3` para identificar STAB.
- O menu usa `TryLoadTypeIcons()` para carregar os ícones de tipo.

Em `include/new/move_menu.h`, existem tags de sprite específicas para os ícones de tipo (`TYPE_ICON_TAG` e `TYPE_ICON_TAG_2`).

Consequência: a tabela `gMoveMenuInfoIcons`, o carregamento gráfico e os índices usados por `blit_move_info_icon` precisam ser ajustados juntos. Apenas inserir uma linha na tabela de nomes não é suficiente.

## Tipos em batalha e formas

- `src/battle_util.c:IsOfType()` compara o tipo consultado com os três campos do Pokémon em batalha e usa `IS_BLANK_TYPE` para ignorar campos vazios. Um novo tipo comum será reconhecido por essa função desde que não seja classificado como vazio.
- `src/form_change.c:DoFormChange()` recarrega os tipos da espécie após uma mudança de forma, ou chama `UpdateTypesForCamomons()` quando a batalha usa Camomons. Isso sugere que formas com Som precisam ter os tipos corretos nos dados de espécie que abastecem `gBaseStats`.
- `src/build_pokemon.c` também usa `NUMBER_OF_MON_TYPES` em arrays e cálculos de equipe; além do laço que pula os IDs intermediários, todos esses usos precisam ser revisados para o tipo novo.
- `src/move_menu.c` já suporta três tipos no Pokémon de batalha (`monType1/2/3`) para STAB e exibição, portanto não é necessário inventar um terceiro slot para os Pokémon de dois tipos aprovados.

## Impacto para a implementação WIAR

1. Não usar `0x12` sem corrigir o salto de IDs da IA e reorganizar os índices das tabelas de apresentação.
2. Rastrear a implementação de `TryLoadTypeIcons()` e `blit_move_info_icon()`, além da arte e paleta dos ícones.
3. Verificar se o índice Fairy e os cinco ícones informativos podem ser reorganizados sem quebrar o menu.
4. Conferir os dados de tipo que o DPE grava em `gBaseStats`, incluindo formas como Toxtricity e Meloetta.
5. Fazer a busca final de referências numéricas e rotinas de mudança de tipo antes de decidir o ID definitivo.

## Resultado

A auditoria identificou um efeito concreto de usar o ID `0x12`: a IA ignoraria suas fraquezas. O ID permanece não aprovado. Nenhuma alteração foi feita no motor ou nos dados de Pokémon.
