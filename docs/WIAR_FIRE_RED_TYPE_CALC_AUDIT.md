# WIAR — FireRed/CFRU: auditoria de cálculo de tipos e Hidden Power

Status: análise estática da branch `wiar-dev`. Nenhuma alteração no código principal e nenhum build/teste de ROM foram feitos.

## 1. Efetividade e dano

Em `src/damage_calc.c`, a rotina `TypeDamageModificationByDefTypes` consulta diretamente:

```c
gTypeEffectiveness[moveType][defType]
```

Ela calcula a efetividade contra até três slots de tipo do defensor, evitando multiplicar duas vezes quando os slots são iguais. Isso confirma que o tipo Som precisa de uma linha (quando ataca) e uma coluna (quando defende) na matriz, com índices válidos para todos os slots usados em batalha.

A tabela `src/Tables/type_tables.h` declara dimensões `NUMBER_OF_MON_TYPES × NUMBER_OF_MON_TYPES`. Atualmente o maior ID definido é Fairy `0x17`, e o tamanho é calculado como `TYPE_FAIRY + 1`. Um novo tipo com ID dentro do intervalo existente não exige necessariamente aumentar esse tamanho; um ID acima do maior exigiria rever o dimensionamento e todas as estruturas que dependem dele.

O cálculo também aplica modificadores de batalhas inversas e exceções de habilidades/imunidades em `ModulateDmgByType`. A matriz Som deve conter apenas as relações aprovadas; as exceções gerais existentes devem continuar funcionando.

## 2. STAB e tipos em batalha

No cálculo de dano, o STAB compara o tipo efetivo do golpe com `type1`, `type2` e `type3` do atacante. Assim, quando um Pokémon recebe Som como tipo e os campos de batalha são preenchidos com esse ID, o STAB deve seguir o caminho normal. Isso ainda precisa de teste no jogo, inclusive para Pokémon com três tipos temporários.

A função `IsOfType` em `src/battle_util.c` também compara os três slots. A macro `IS_BLANK_TYPE` em `src/defines_battle.h` considera especiais apenas Mystery, Roostless e Blank. Se `0x12` for confirmado como ID de Som, ele será tratado como tipo real por essa macro, sem precisar ser removido da lista de tipos válidos.

## 3. Hidden Power: cuidado com a faixa de tipos

O CFRU calcula Hidden Power em duas rotinas de `src/damage_calc.c`:
- A rotina para o Pokémon ativo durante a batalha.
- `CalcMonHiddenPowerType`, usada para calcular o tipo a partir dos IVs do Pokémon.

As duas usam a fórmula da geração 3 e depois incrementam o resultado quando ele alcança ou ultrapassa `TYPE_MYSTERY`, para pular o tipo Mystery. Isso produz a faixa de tipos de Hidden Power sem incluir Normal nem Mystery. O tipo Som não deve ser introduzido nessa fórmula automaticamente: a lista tradicional de Hidden Power tem 16 tipos e a tabela de tipos de WIAR não aprovou um Hidden Power de Som.

Portanto, a implementação deve preservar a fórmula e confirmar em testes que a inserção do novo tipo não muda os 16 resultados tradicionais.

## 4. Habilidades que mudam o tipo de golpes

`GetMoveTypeSpecial`, `GetMoveTypeSpecialPreAbility` e `GetMoveTypeSpecialPostAbility` centralizam mudanças dinâmicas de tipo em `src/damage_calc.c`.

Uma interação relevante já existe: Liquid Voice transforma golpes classificados como sonoros em golpes de Água por meio de `CheckSoundMove(move)`. Isso é uma habilidade oficial e deve continuar funcionando. Se um golpe WIAR for simultaneamente do tipo Som e estiver marcado como golpe sonoro, Liquid Voice deverá convertê-lo para Água, seguindo a regra do CFRU.

Importante: a classificação `gSoundMoves` não é o tipo elemental. Golpes de outros tipos podem ser sonoros, e a flag não deve ser usada para atribuir o tipo Som. As duas classificações precisam ser mantidas separadas.

Outras habilidades de mudança de tipo, como Normalize, Refrigerate, Pixilate, Aerilate e Galvanize, estão no mesmo fluxo. Não há motivo para alterar seus efeitos apenas por adicionar Som.

## 5. Candidato de ID para investigação — não aprovado ainda

Os cabeçalhos consultados definem:
- Dark = `0x11`
- Não há constante declarada para `0x12`
- Roostless = `0x13`
- Blank = `0x14`
- Fairy = `0x17`

Assim, `0x12` é um candidato natural para investigar como ID de Som: está dentro do tamanho atual da matriz, não desloca os IDs existentes e não entra na faixa de Hidden Power. Porém, a ausência de uma constante nesses dois cabeçalhos não prova que nenhum outro arquivo use o valor literal `0x12`, nem que não haja dependência externa. Não adotar esse ID até completar a busca global por referências numéricas, tabelas de gráficos, scripts e ferramentas de compilação.

## 6. Arquivos e rotinas examinados

- `src/damage_calc.c`: cálculo de efetividade, STAB, Hidden Power e mudanças de tipo por habilidades.
- `src/defines_battle.h`: `IS_BLANK_TYPE`.
- `src/battle_util.c`: `IsOfType` e `CheckSoundMove`.
- `src/Tables/type_tables.h`: matriz de efetividade.
- `include/constants/pokemon.h` e `include/pokemon.h`: IDs e tamanho da matriz.

## 7. Próxima verificação

Antes de decidir o ID, ainda é necessário examinar todas as referências a IDs numéricos e todos os consumidores de tabelas de tipos, incluindo:
- gráficos e paletas dos ícones;
- tela de resumo e menu de golpes;
- dados de espécies inseridos pelo DPE;
- scripts de golpes que alteram ou copiam tipos;
- IA e ferramentas de build que possam assumir a lista antiga.

Só depois dessa busca deve ser feita a primeira alteração de código. O próximo marco será um patch pequeno, revisável e isolado, seguido de compilação e testes quando houver uma ROM-base legalmente obtida e o ambiente de build configurado.
