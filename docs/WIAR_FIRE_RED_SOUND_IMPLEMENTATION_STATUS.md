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
