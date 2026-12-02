# WIAR — FireRed Type Som: auditoria final dos recursos de ícones (etapa 6)

Branch: `wiar-dev`  
Base: Complete Fire Red Upgrade (CFRU)  
Status: leitura estática e inspeção dos metadados dos bitmaps; nenhum código ou gráfico foi alterado.

## 1. Ícones de tipo na interface de batalha

Arquivo: `src/battle_indicators.c`

- `sTypeIconPicTable` indexa os quadros diretamente pelo ID do tipo.
- Os slots `0x12`, `0x15` e `0x16` apontam atualmente para o ícone genérico Mystery.
- `TYPE_FAIRY = 0x17` usa o quadro 23 de `CamomonsTypeIconsTiles`.
- `TryLoadTypeIcons()` carrega duas paletas e cria um sprite por tipo primário/secundário.
- A seleção de paleta também é feita por uma lista explícita de tipos. Um tipo novo deve receber a paleta apropriada ou uma paleta própria.

### Tamanho dos arquivos de origem

Os cabeçalhos BMP dos arquivos atuais indicam:

| Arquivo | Dimensões | Profundidade |
|---|---:|---:|
| `CamomonsTypeIcons.bmp` | 8 × 384 px | 4 bpp |
| `CamomonsTypeIcons2.bmp` | 8 × 272 px | 4 bpp |

Cada quadro de ícone ocupa 8 × 16 px (64 bytes em 4 bpp). O primeiro bitmap tem exatamente 24 quadros, índices 0–23. Fairy usa o último quadro, índice 23.

**Consequência:** adicionar `TYPE_SOUND = 0x18` requer acrescentar pelo menos um quadro ao primeiro bitmap (mais 16 px de altura, total 8 × 400 px) e atualizar o processamento gráfico. Apenas acrescentar a linha 24 a `sTypeIconPicTable` faria o ponteiro apontar para além do bitmap atual.

## 2. Ícone do tipo no menu de golpes

Arquivos:
- `src/move_menu.c`
- `include/menu.h`
- `assembly/data/type_tables.s`
- `graphics/Other/Type_Icons/Type_Icons.bmp`
- `graphics/Other/Type_Icons/gritflags.txt`

O menu chama `blit_move_info_icon(8, moveType + 1, 2, 3)`. O protótipo está em `include/menu.h`; o desenho é uma rotina de engine ligada externamente, não definida em `src/move_menu.c`.

A tabela `gMoveMenuInfoIcons` em `assembly/data/type_tables.s` tem Fairy no índice 24, seguida por dois pequenos ícones não usados nos índices 25 e 26. A tabela não contém uma entrada Sound. A inclusão do tipo requer reservar uma entrada de 32 × 12 px para Sound e confirmar que o bitmap de origem contém espaço não sobreposto e que o offset respeita a organização em tiles usada por `blit_move_info_icon`.

O bitmap `Type_Icons.bmp` tem 128 × 144 px em 4 bpp. Não se deve escolher um offset novo apenas por estar numericamente depois de Fairy: os offsets são endereços de tiles no bitmap e precisam ser verificados visualmente/por processamento antes de gravar a arte.

## 3. Nome do tipo

Arquivo: `strings/type_names.string`

- O limite é `MAX_LENGTH=6`.
- A sequência atual termina em `Fairy`, que ocupa o índice 23.
- `Sound` cabe no limite e pode ser acrescentado como índice 24, após Fairy, sem mexer nos cinco alinhamentos reservados antes de Fairy.

## 4. Proposta de ID

A proposta `TYPE_SOUND = 0x18` continua sendo a opção mais segura entre as posições examinadas:

- não desloca IDs já existentes;
- fica depois do salto especial da IA entre Dark e Fairy;
- preserva os índices reservados do menu;
- permite acrescentar nome e ícones depois de Fairy.

Entretanto, o ID ainda deve ser tratado como proposta até a varredura global completa e a compilação de teste.

## 5. Patch gráfico necessário quando o ID for aprovado

1. Criar arte original de Sound para o ícone de batalha (8 × 16 px, 4 bpp) e para o menu de golpes (32 × 12 px, estilo visual compatível).
2. Estender `CamomonsTypeIcons.bmp` com o quadro 24 e ajustar a paleta se necessário.
3. Adicionar o quadro `[TYPE_SOUND]` em `sTypeIconPicTable`.
4. Definir a escolha de paleta em `TryLoadTypeIcons()`.
5. Acrescentar o nome `Sound` em `strings/type_names.string`.
6. Reservar um offset verificado para o ícone Sound em `gMoveMenuInfoIcons` e no bitmap `Type_Icons.bmp`.
7. Compilar e testar a tela de batalha e o menu de golpes em batalhas simples, duplas, Camomons e link (sem alterar o comportamento do modo link).

## Resultado

A auditoria localizou os dois caminhos de exibição e confirmou que o quadro de batalha atual termina exatamente no índice Fairy. A proposta `0x18` continua viável, mas exige ampliar o bitmap de ícones; não é uma alteração somente de código. Nenhum arquivo do jogo foi modificado nesta etapa.
