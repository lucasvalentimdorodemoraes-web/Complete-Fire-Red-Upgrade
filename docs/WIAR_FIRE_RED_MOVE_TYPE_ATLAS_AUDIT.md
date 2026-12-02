# WIAR — FireRed Type Som: análise de espaço no atlas do menu (etapa 7)

Branch: `wiar-dev`  
Arquivo inspecionado: `graphics/Other/Type_Icons/Type_Icons.bmp`  
Status: análise dos dados do bitmap; nenhum asset foi alterado.

## Resultado da inspeção

O bitmap tem 128 × 144 pixels, 4 bpp, organizado em tiles de 8 × 8. Isso corresponde a 16 colunas por 18 linhas, 288 tiles no total.

O ícone Fairy em `assembly/data/type_tables.s` começa no offset `0x100` (tile 256). A região posterior não está vazia: a inspeção dos índices de pixels encontrou conteúdo em vários tiles seguintes. Portanto, não é seguro assumir que `0x108` ou qualquer offset posterior esteja livre só porque vem depois do número usado para Fairy.

A entrada `gMoveMenuInfoIcons` precisa de uma área própria de 32 × 12 px (equivalente a 4 × 2 tiles), sem sobrepor ícones ou gráficos existentes. A região deve ser identificada visualmente e validada no resultado do processamento gráfico antes de escolher o offset.

## Consequência

A proposta de ID `TYPE_SOUND = 0x18` continua tecnicamente coerente, mas o ícone do menu ainda não tem um offset confirmado. O caminho seguro é editar o bitmap fonte, inserir o ícone em uma área livre comprovada, executar o processamento com as flags Grit do projeto e só então atualizar a entrada assembly com o offset gerado.

## Não alterar ainda

- Não usar `0x108` como offset presumidamente livre.
- Não reutilizar Fairy ou outro ícone como se fosse arte final.
- Não adicionar Sound ao array de ícones de batalha sem ampliar o bitmap de origem em 16 px e criar o quadro 24.
- Não declarar o tipo concluído antes de compilar e testar o menu e os ícones na ROM.

## Próximo passo

Preparar os dois assets de Sound em estilo consistente com a interface atual: ícone de batalha 8 × 16 px e ícone do menu 32 × 12 px. Em paralelo, concluir a varredura de todos os usos dos limites de tipo e aplicar o patch de dados somente quando os recursos estiverem prontos.
