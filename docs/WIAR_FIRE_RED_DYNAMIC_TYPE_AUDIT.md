# WIAR — FireRed Type Som: auditoria de habilidades e mudanças dinâmicas (etapa 4)

Branch: `wiar-dev`  
Status: auditoria estática complementar. Nenhum código de jogo alterado.

## Mudanças dinâmicas que já aceitam um novo tipo genericamente

- `ABILITY_COLORCHANGE` em `src/ability_battle_effects.c` usa o tipo efetivo do golpe recebido e chama `SET_BATTLER_TYPE`. A lógica não enumera tipos individuais; deve reconhecer Som automaticamente quando o ID e as tabelas estiverem integrados.
- Protean/Libero usam `DoProteanTypeChange()` em `src/battle_script_util.c`, que lê o tipo dinâmico do golpe e chama `SET_BATTLER_TYPE`. Também é genérico.
- `IsOfType()` em `src/battle_util.c` consulta os três campos de tipo do Pokémon em batalha. Um tipo Som válido será reconhecido sem uma condição especial adicional.

## Sistemas que precisam de revisão ou decisão de design

- `ABILITY_MULTITYPE` e `ABILITY_RKS_SYSTEM`: o motor possui caminhos próprios para formas e tipos de Arceus/Silvally. Se WIAR quiser Plate ou Memory do tipo Som, será necessário criar o item e atualizar o mapeamento correspondente. Isso não é necessário para o tipo Som funcionar em Pokémon normais.
- Mimicry em `src/battle_script_util.c` altera tipos conforme o terreno. Não existe terreno Som no projeto aprovado até agora; portanto, não adicionar um caso Som sem uma decisão de design.
- `DoFormChange()` em `src/form_change.c` recarrega tipos da espécie a partir de `gBaseStats`. As espécies e formas Som aprovadas precisam receber seus tipos corretos nos dados inseridos via DPE.
- Camomons troca tipos com base nos dois primeiros golpes; deve continuar usando os IDs dinâmicos e ser testado com Som.
- A lógica de Color Change e Protean é genérica, mas seus textos e ícones precisam conseguir exibir “Sound” sem erro.

## Decisões preservadas

- Nenhuma nova Plate, Memory ou terreno Som foi inventado.
- A lista de Pokémon e os golpes aprovados continuam inalterados.
- O ID `0x12` continua sem aprovação, devido às lacunas reservadas em tabelas de apresentação e ao salto explícito da IA em `src/build_pokemon.c`.

## Próxima etapa necessária

A auditoria está pronta para avançar para a integração dos dados, mas ainda não para inserir o ID no motor. Primeiro é preciso obter uma varredura completa e confiável das referências numéricas e rastrear a implementação de `TryLoadTypeIcons()` / `blit_move_info_icon()`. Em seguida, escolher o ID definitivo e criar um patch pequeno e revisável para constantes, matriz, interface e IA. A integração dos Pokémon pelo DPE será uma etapa separada, seguindo a ordem de instalação documentada.
