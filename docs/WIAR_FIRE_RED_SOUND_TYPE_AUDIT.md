# WIAR — FireRed/CFRU: auditoria do tipo Som

Status: análise estática da branch `wiar-dev`. Nenhum código de jogo foi alterado nesta etapa e nenhuma ROM foi compilada.

## 1. IDs de tipos: há dois cabeçalhos que precisam permanecer sincronizados

Foram encontrados os IDs em:
- `include/constants/pokemon.h`
- `include/pokemon.h`

Os dois definem os tipos e `NUMBER_OF_MON_TYPES`. A sequência não é simplesmente 0–18: Mystery ocupa `0x09`, Roostless `0x13`, Blank `0x14` e Fairy `0x17`. Portanto, não escolher um número presumidamente livre nem copiar o ID usado no projeto Emerald. A escolha do ID Som depende de uma auditoria completa dos usos e das tabelas indexadas por tipo.

A matriz `gTypeEffectiveness` em `src/Tables/type_tables.h` é declarada com dimensões `[NUMBER_OF_MON_TYPES][NUMBER_OF_MON_TYPES]` e usa inicializadores designados. A tabela aprovada de WIAR pode ser representada nela, mas o novo índice precisa estar dentro do tamanho correto e as duas orientações (ataque e defesa) precisam ser adicionadas.

## 2. Nome exibido

`strings/type_names.string` declara `MAX_LENGTH=6`. O nome inglês `Sound` cabe nesse limite. É necessário adicionar a entrada no local correspondente à ordem dos IDs e validar a compilação da tabela de strings.

## 3. Ícone do tipo

`assembly/data/type_tables.s` contém `gMoveMenuInfoIcons`, com entradas indexadas para os tipos e offsets de gráficos. Há entrada de Fairy, mas não há entrada própria de Som.

Não se deve apontar Som para o ícone Mystery como solução final. Isso pode servir apenas como placeholder temporário de teste, nunca como arte definitiva. A implementação final precisa de gráfico próprio, offset correto e verificação das telas que consomem essa tabela.

## 4. Tela de resumo

`include/pokemon_summary_screen.h` define `monTypes[2]` no estado da tela de resumo, além de `moveTypes[5]` para os tipos dos golpes exibidos. Isso indica suporte estrutural a dois tipos de Pokémon, mas não prova que todos os recursos gráficos e rotinas de desenho aceitam automaticamente um novo tipo. A implementação deve conferir a rotina real que preenche e desenha esses campos, incluindo a exibição do tipo dos golpes.

## 5. Lógica de batalha

`src/battle_util.c` contém `IsOfType`, que compara os três campos de tipo do Pokémon em batalha e usa `IS_BLANK_TYPE` para ignorar slots vazios/especiais. Isso é um bom ponto central para reconhecer Som sem criar uma exceção isolada, desde que todos os caminhos de batalha obtenham os tipos corretos.

O mesmo arquivo também possui verificações específicas de tipos para mecânicas como Magnet Rise e Pixie Battle. Elas não devem ser alteradas automaticamente para Som: cada habilidade/mecânica precisa manter seu comportamento original, salvo decisão explícita de design de WIAR.

## 6. Som de golpe não é o tipo Som

A flag `gSoundMoves` e a função `CheckSoundMove` classificam golpes audíveis, independentemente do tipo elemental. Um golpe de outro tipo pode continuar sendo sonoro, e nem todo golpe do tipo Som precisa necessariamente receber essa flag. Para os golpes aprovados de WIAR, a classificação de audibilidade deve ser decidida individualmente e adicionada à tabela de flags sem substituir as entradas existentes.

## 7. Próximas etapas antes de editar o código principal

1. Localizar e auditar todas as rotinas que leem tipos de Pokémon e de golpes, incluindo cálculos de dano, Hidden Power, mudanças de tipo, habilidades, IA e telas.
2. Confirmar a ordem real de indexação usada pelas tabelas de strings e ícones.
3. Escolher um ID Som sem colisões e sincronizar os dois cabeçalhos.
4. Adicionar a matriz de efetividade exatamente conforme a tabela aprovada pelo usuário.
5. Implementar e testar os recursos gráficos de Som nas telas de golpes, resumo e batalha.
6. Só então inserir os tipos dos Pokémon aprovados e os 18 golpes de WIAR, respeitando as dependências do DPE/CFRU.

## Arquivos verificados nesta etapa

- `include/constants/pokemon.h`
- `include/pokemon.h`
- `src/Tables/type_tables.h`
- `strings/type_names.string`
- `assembly/data/type_tables.s`
- `include/pokemon_summary_screen.h`
- `src/battle_util.c`
- `include/new/species_tables.h`

## Limitações desta auditoria

A leitura foi estática via arquivos do repositório. Ainda não foi feito build, teste em emulador, inserção DPE, importação de ROM ou validação visual dentro do jogo. A localização de todas as rotinas de interface e de todos os consumidores de IDs permanece em aberto; portanto, este documento é uma auditoria parcial, não uma confirmação de implementação pronta.
