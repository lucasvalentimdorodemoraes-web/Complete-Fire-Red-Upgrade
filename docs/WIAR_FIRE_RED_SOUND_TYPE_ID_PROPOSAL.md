# WIAR — FireRed Type Som: proposta de ID e integração (etapa 5)

Branch: `wiar-dev`  
Base analisada: Complete Fire Red Upgrade (CFRU)  
Status: proposta técnica baseada nos arquivos examinados; ainda não é patch de jogo.

## Proposta: usar TYPE_SOUND = 0x18

O ID `0x18` (24 decimal), imediatamente depois de Fairy (`0x17`), é atualmente a opção mais segura entre as posições examinadas.

### Por que não usar 0x12

- `src/build_pokemon.c` pula os IDs entre Dark e Fairy ao contar fraquezas de equipes da IA.
- `assembly/data/type_tables.s` tem os índices 19–23 ocupados pelos ícones informativos Type, Power, Accuracy, PP e Effect.
- O menu usa `moveType + 1` como índice da tabela de ícones. Portanto, Sound em `0x12` colidiria com o primeiro ícone informativo.

### Vantagens de 0x18

- Fairy permanece em `0x17`; nenhum ID existente precisa ser deslocado.
- O índice de ícone de Sound seria `0x18 + 1 = 25`, logo pode ser acrescentado depois do ícone Fairy (índice 24) na tabela `gMoveMenuInfoIcons`.
- A rotina da IA que pula `TYPE_DARK < type < TYPE_FAIRY` continua pulando apenas os slots reservados anteriores a Fairy. Sound, por estar depois de Fairy, será percorrido normalmente.
- As constantes podem ser sincronizadas nos dois cabeçalhos: `include/constants/pokemon.h` e `include/pokemon.h`.
- `NUMBER_OF_MON_TYPES` passaria de `TYPE_FAIRY + 1` para `TYPE_SOUND + 1` (25).

## Arquivos que precisariam mudar no patch de tipo

1. `include/constants/pokemon.h`: declarar `TYPE_SOUND 0x18` e atualizar `NUMBER_OF_MON_TYPES`.
2. `include/pokemon.h`: manter as mesmas definições sincronizadas e preservar `NUM_HIDDEN_POWER_TYPES 16`.
3. `src/Tables/type_tables.h`: acrescentar a linha e a coluna de Sound com a tabela de efetividade aprovada por WIAR. A matriz já usa `NUMBER_OF_MON_TYPES` nas duas dimensões.
4. `strings/type_names.string`: acrescentar o nome `Sound` após Fairy. O limite de nome atual é 6 caracteres.
5. `assembly/data/type_tables.s`: acrescentar a entrada do ícone Sound após Fairy, no índice 25; não mover os cinco ícones informativos existentes.
6. `src/build_pokemon.c`: revisar os dois laços de fraquezas de equipe. Com Sound após Fairy, o salto atual não exclui Sound, mas isso precisa ser confirmado em teste de IA.
7. Recursos gráficos: criar/adicionar o ícone Sound e confirmar tile, paleta, dimensões e carregamento do sprite. A tabela de offsets por si só não cria a arte.

## Compatibilidade e sistemas relacionados

- Hidden Power: `NUM_HIDDEN_POWER_TYPES` continua 16 e `CalcMonHiddenPowerType()` continua calculando somente os tipos tradicionais. Sound não deve ser introduzido no cálculo.
- STAB e efetividade: as rotinas consultam os tipos e a matriz de forma indexada; a nova linha/coluna deve ser completa.
- Sound move flag: `gSoundMoves` continua independente do tipo elemental. Só golpes que são realmente audíveis recebem essa flag.
- Color Change e Protean/Libero usam o tipo dinâmico do golpe e devem aceitar Sound por meio das rotinas genéricas já existentes.
- Arceus/Silvally: não adicionar Plate ou Memory de Sound sem decisão específica de design.
- Mimicry/terrenos: não adicionar terreno Sound sem decisão específica de design.
- Dados DPE: as espécies/formas aprovadas precisam ser gravadas com tipos Sound corretos em seus dados de espécie; isso é uma etapa separada do patch de tipos e golpes.

## Limitações da verificação

A busca de código integrada do GitHub não retornou resultados nesta sessão e cobre o branch padrão, não garantindo varredura de `wiar-dev`. Os arquivos acima foram examinados diretamente na branch de trabalho, mas ainda não foi feita uma varredura local integral de todos os fontes, scripts, tabelas e recursos. O valor `0x18` é, portanto, uma proposta fundamentada, não uma garantia de ausência de colisões em todo o projeto.

## Próximo passo

Antes de aplicar o patch:
- fazer varredura integral de usos numéricos e limites de tipo;
- confirmar a tabela gráfica e o carregamento dos ícones;
- então aplicar constantes, matriz, nome, ícone e ajustes da IA em um único conjunto revisável;
- compilar e testar batalhas, STAB, efetividade, menu, resumo, IA e Hidden Power.

Nenhum código de jogo foi alterado nesta etapa.
