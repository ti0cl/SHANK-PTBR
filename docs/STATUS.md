# Estado do projeto SHANK PT-BR

**Última atualização:** 2026-12-05  
**Estado geral:** em desenvolvimento — sem versão final publicada.

## Escopo validado até aqui

A auditoria do projeto identificou arquivos de texto e recursos de interface que podem conter conteúdo exibido ao jogador. A presença de uma string em um arquivo exportado ou em um GFX, isoladamente, não comprova que ela seja apresentada durante o jogo.

O catálogo mestre da etapa 5.8 reuniu 99 candidatos:
- Grupo A: 5 candidatos prioritários.
- Grupo B: 94 candidatos adiados.
- Grupo C: nenhum candidato.

Os 94 testes manuais inicialmente considerados foram cancelados como requisito obrigatório por serem impraticáveis. Permanecem apenas como itens opcionais/arquivados, não como bloqueio para o projeto.

## Traduções candidatas da etapa 5.10

As seguintes alterações foram preparadas no arquivo candidato `data/unlocks.lua`:

| Identificador | Original | Proposta PT-BR |
|---|---|---|
| `unlock_504_name_Shotgun` | Shotgun | Escopeta |
| `unlock_111_name_Grenades` | Grenades | Granadas |
| `unlock_110_name_Shanks` | Shanks | Facas |

Katana e Uzi foram mantidos sem alteração nesta preparação.

**Importante:** essas traduções ainda não foram aprovadas por teste dentro do jogo. A comparação semântica final e a validação dos scripts de instalação/restauração da correção 5.10.1 precisam ser concluídas antes de qualquer instalação controlada.

## Arquivos GFX

Cinco arquivos GFX foram analisados como possíveis locais de texto, mas não foram editados nem recompilados. Os candidatos analisados são referências de auditoria e não devem ser incluídos no instalador atual.

A edição/recompilação com JPEXS FFDec ainda não foi validada para esses recursos.

## Próximas ações previstas

1. Concluir a correção e validação estática da etapa 5.10.1.
2. Revisar os relatórios e scripts corrigidos antes de executar qualquer instalador.
3. Com autorização e após as verificações, realizar instalação controlada somente de `data/unlocks.lua`.
4. Testar inicialização, menus, exibição dos textos e estabilidade dentro do jogo.
5. Preparar o pacote final somente após os testes e a validação de restauração.

## Integridade e preservação

- O arquivo original do jogo deve permanecer preservado.
- Não instalar os GFX analisados enquanto forem apenas referências sem alterações.
- Não tratar relatórios de preparação como evidência de teste in-game.
- Não divulgar pacote intermediário como tradução estável.

## Histórico técnico de referência

Hashes registrados durante a preparação da etapa 5.10:

- Original esperado de `data/unlocks.lua`: `ecf6b68ce9e2c2511b45d2871fc94d7bb8957778d3758bd14478ca8751af44ab`
- Candidato preparado: `81d39dc3ce39aaf5bedcd397cde5d4e7de245a6ced3ee0265ec2a9bd21967f7c`

Esses hashes são referências históricas da etapa 5.10. Antes de qualquer operação, devem ser conferidos novamente contra os arquivos reais e os relatórios atualizados da etapa 5.10.1.
