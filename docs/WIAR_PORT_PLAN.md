# WIAR — plano técnico de migração para FireRed/CFRU

Este documento registra a análise inicial da branch `wiar-dev`. Ele não altera o motor de batalha nem declara uma compilação bem-sucedida.

## Base escolhida
- Projeto: Complete Fire Red Upgrade (CFRU).
- Branch de trabalho: `wiar-dev`.
- ROM-base esperada pelo processo de compilação: FireRed USA 1.0, identificada como `BPRE0.gba`.
- A ROM original não é distribuída neste repositório; deve ser obtida legalmente pelo responsável pelo projeto.

## Expansão da Pokédex (DPE)
O repositório oficial Dynamic-Pokemon-Expansion descreve a ferramenta como uma expansão dinâmica de dados para FireRed, destinada a ser usada com CFRU. O README recomenda aplicar CFRU depois da inserção da DPE. Portanto, a expansão não deve ser tratada como uma simples pasta de código a copiar por cima deste repositório: o fluxo de inserção na ROM e a ordem de aplicação precisam ser respeitados.

Referência: https://github.com/Skeli789/Dynamic-Pokemon-Expansion

A DPE oferece suporte a espécies e formas adicionais, entradas da Pokédex, habitats, sprites, ícones, cries e expansão de compatibilidade de TMs/tutores. Antes de executar a inserção, ainda é necessário validar o procedimento exato com a versão CFRU usada nesta branch e preparar uma ROM-base legítima.

## Tipo Som — decisões de design já aprovadas
A tabela de efetividade aprovada pelo projeto está registrada nas conversas de desenvolvimento. Ela deve ser implementada sem alterações de balanceamento:
- Ataque Som: 2x contra Gelo, Voador e Psíquico; 0,5x contra Terra, Pedra e Aço; 1x contra os demais tipos.
- Defesa Som: recebe 2x de Água, Terra e Aço; recebe 0,5x de Voador, Psíquico e Inseto; 1x dos demais tipos.
- Não há imunidades.

### Observações encontradas no CFRU
- O cabeçalho `include/pokemon.h` define `NUMBER_OF_MON_TYPES` a partir de `TYPE_FAIRY + 1`.
- O projeto contém tipos internos/especiais, incluindo `TYPE_ROOSTLESS` e `TYPE_BLANK`, além do tipo Fairy.
- A tabela de efetividade está em `src/Tables/type_tables.h`.
- A estrutura `struct BattleMove` inclui um campo `split`, permitindo classificar golpes individualmente como físicos, especiais ou status.
- Ainda é necessário rastrear todos os usos dos IDs de tipo e dos tipos especiais antes de escolher um ID para Som. Não alterar apenas a constante e a matriz: nomes, menus, ícones, animações, Hidden Power e rotinas de batalha também podem depender dos IDs.

## Golpes Som aprovados
Os 18 golpes aprovados devem ser preservados como definidos no documento de design WIAR. Os efeitos não triviais (silenciar golpes sonoros, campos de redução de dano, proteção contra ondas sonoras e bônus de potência) exigem implementação no motor/scripts de batalha. PP e valores ausentes devem ser definidos como propostas técnicas e identificados como tais, não inventados como decisões já aprovadas.

## Pokémon Som aprovados
A lista aprovada contém 27 adições, com as decisões finais:
- Noibat e Noivern permanecem Dragão/Som.
- Toxtricity Amped: Elétrico/Som.
- Toxtricity Low Key: Venenoso/Som.
- A linha Popplio foi removida.
Não adicionar nem remover espécies sem nova aprovação. O cadastro depende da DPE e dos dados gráficos/áudio correspondentes.

## Próximas etapas técnicas
1. Conferir a documentação completa do CFRU e o procedimento combinado CFRU + DPE.
2. Confirmar a versão/estado da branch CFRU e identificar os pontos de extensão para tipos, nomes, ícones e golpes.
3. Preparar a ROM de trabalho a partir de uma cópia legítima BPRE0, sem publicar a ROM.
4. Inserir DPE seguindo a ordem documentada e verificar a expansão antes de personalizar espécies.
5. Implementar o tipo Som em uma etapa isolada; depois adicionar os golpes e efeitos especiais.
6. Adicionar os Pokémon aprovados, incluindo dados de formas, sprites, ícones e cries necessários.
7. Compilar e testar; só então marcar qualquer etapa como concluída.

## Aviso de licença do CFRU
O README do CFRU estabelece que quem usa o repositório ou seus recursos concorda em não obter dinheiro com o jogo sem permissão explícita do autor, incluindo doações opcionais. Esse limite precisa ser respeitado no projeto WIAR enquanto essa base for utilizada.
