# WIAR — FireRed Type Som: audit de IDs e interface (etapa 2)

Branch analisada: `wiar-dev`  
Base: Complete Fire Red Upgrade (CFRU)  
Status: auditoria estática; nenhum código de jogo foi alterado nesta etapa.

## Conclusão principal

O valor `0x12` não deve ser adotado como ID de Som de forma direta, apesar de não existir uma constante `TYPE_...` declarada para ele nos dois cabeçalhos de tipos.

A auditoria da interface encontrou posições reservadas que ocupam o intervalo entre `TYPE_DARK = 0x11` e `TYPE_FAIRY = 0x17`:

- Em `strings/type_names.string`, depois de Dark existem cinco entradas de alinhamento Fairy antes de `NAME_FAIRY`. Isso mostra que a tabela de nomes já foi organizada considerando posições intermediárias.
- Em `assembly/data/type_tables.s`, depois do ícone Dark aparecem cinco ícones de informação do menu de golpes: `-Type-`, `-Power-`, `-Accuracy-`, `-PP-` e `-Effect-`; o ícone Fairy vem depois deles.
- Portanto, inserir Som em `0x12` sem reorganizar essas tabelas pode fazer o jogo mostrar o ícone ou o nome errado em partes da interface. O ID não está livre para uso ingênuo.

## Arquivos confirmados

### IDs e dados de tipos
- `include/constants/pokemon.h`: IDs de tipos e `NUMBER_OF_MON_TYPES`.
- `include/pokemon.h`: declara novamente os IDs de tipos; ambos os cabeçalhos precisam permanecer sincronizados.
- `src/Tables/type_tables.h`: matriz C `gTypeEffectiveness[NUMBER_OF_MON_TYPES][NUMBER_OF_MON_TYPES]`.
- `src/defines_battle.h`: `IS_BLANK_TYPE` exclui Mystery, Roostless e Blank; Som não deve ser tratado como tipo vazio.
- `src/damage_calc.c`: cálculo consulta a matriz para os tipos do golpe e os tipos defensivos; STAB compara o tipo do golpe com os tipos do atacante.

### Interface
- `strings/type_names.string`: nomes de tipos, comprimento máximo 6; “Sound” cabe.
- `assembly/data/type_tables.s`: tabela `gMoveMenuInfoIcons`, com dimensões e offsets dos ícones do menu de golpes.
- `graphics/Other/Type_Icons/gritflags.txt`: configuração do processamento gráfico da pasta de ícones.
- `graphics/Other/Type_Icons/Type_Icons.bmp`, `SwSh_Type_Icons.bmp0` e `CamomonsTypeIcons*.bmp`: recursos gráficos existentes que precisam ser inspecionados antes de decidir como adicionar o ícone Som.
- `include/pokemon_summary_screen.h`: a estrutura da tela de resumo reserva `monTypes[2]` para os dois tipos exibidos e também armazena os tipos dos golpes. A estrutura por si só não impede um terceiro tipo no sistema; a rotina que preenche e desenha os campos precisa ser auditada.

### Dados de espécies e pipeline
- `assembly/data/species_tables.json`: tabela de flags especiais por espécie, processada pelo script de build.
- `include/new/species_tables.h`: estrutura de flags especiais das espécies.
- `src/Tables/pokemon_tables.c`: tabelas de formas e dados auxiliares; não é a tabela principal de tipos das espécies.
- `scripts/build.py`: processa JSONs de tabelas especiais, incluindo `species_tables.json` e `move_tables.json`. Isso não substitui a alteração dos dados de espécies inseridos pelo DPE.

## Decisões técnicas preservadas

1. A tabela de efetividade aprovada para WIAR deve ser inserida na matriz do CFRU sem alterar os demais matchups.
2. Hidden Power deve continuar limitado aos 16 tipos tradicionais; Som não será incluído automaticamente.
3. A flag `gSoundMoves` continua separada do tipo elemental. Golpes sonoros de outros tipos continuam sonoros.
4. Liquid Voice continua podendo converter golpes marcados como sonoros para Água, inclusive um golpe originalmente do tipo Som, conforme o comportamento atual do motor.
5. A lista aprovada de Pokémon e os 18 golpes Som não foram alterados.

## Pendências antes do primeiro patch de código

- Fazer busca completa de referências literais aos IDs `0x12`, `0x13`, `0x14`, `0x15` e `0x16` em C, headers, assembly, scripts e tabelas geradas. A busca de código do GitHub não retornou resultados nesta sessão; portanto, ainda não é possível declarar que não há uso de literais.
- Rastrear a rotina que desenha os ícones de tipo no menu de golpes e na tela de resumo, para confirmar como os índices são lidos.
- Verificar se a arte de ícones tem slots livres e qual é a origem/paleta usada no CFRU.
- Rastrear a leitura dos tipos primário/secundário nos dados de espécies que serão fornecidos pelo DPE.
- Auditar todas as rotinas que alteram tipos durante a batalha (Reflect Type, Camomons, Protean/Libero, Color Change, Multitype, RKS System, formas e movimentos que mudam tipo).
- Só então escolher um ID definitivo e preparar uma alteração coordenada de constantes, matriz, nomes, ícones e dados de espécies.

## Resultado desta etapa

Nenhuma alteração foi feita em arquivos de código, constantes ou gráficos. O ID `0x12` fica apenas como candidato histórico, não aprovado. O próximo passo é concluir a busca de referências e rastrear as rotinas de interface e mudança de tipo antes de implementar.
