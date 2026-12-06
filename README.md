# SHANK — Tradução PT-BR

Projeto comunitário e sem fins lucrativos dedicado à tradução de **SHANK** para Português Brasileiro (PT-BR).

> **Status:** em desenvolvimento. A tradução ainda está em fase de validação; não considere este repositório uma versão final ou uma tradução completa do jogo.

## Objetivos

- Traduzir para PT-BR os textos de interface e demais conteúdos textuais identificados como exibidos ao jogador.
- Preservar identificadores internos, estruturas, requisitos, estatísticas e lógica do jogo.
- Manter os arquivos originais intactos e documentar as alterações realizadas.
- Validar a instalação e o comportamento dentro do jogo antes de publicar uma versão de distribuição.

## Estado atual

O trabalho está organizado por etapas de auditoria, catalogação, tradução e validação.

Na etapa de preparação 5.10, foram selecionadas três alterações de nomes em `data/unlocks.lua` para um teste controlado:

| Texto original | Tradução proposta |
|---|---|
| Shotgun | Escopeta |
| Grenades | Granadas |
| Shanks | Facas |

Essas alterações ainda dependem de validação comparativa, instalação controlada e teste in-game. Os arquivos GFX analisados até o momento são referências e **não fazem parte do pacote de instalação** enquanto não forem efetivamente editados e recompilados.

Consulte [STATUS.md](docs/STATUS.md) para o estado e as limitações conhecidos.

## Princípios do projeto

1. **Preservação:** não sobrescrever nem distribuir arquivos originais do jogo.
2. **Rastreabilidade:** registrar arquivos modificados, hashes, procedimentos e resultados de testes.
3. **Escopo mínimo:** alterar somente textos confirmados como apropriados para tradução.
4. **Segurança:** não executar instaladores ou restauradores sem validação prévia.
5. **Transparência:** distinguir evidência confirmada, hipótese e item ainda não testado.

## Estrutura prevista

- `docs/` — documentação, auditorias resumidas e instruções.
- `releases/` — informações e notas de versões publicadas, quando houver.
- `README.md` — apresentação e estado geral do projeto.

A estrutura poderá evoluir conforme a tradução for validada.

## Instalação e distribuição

Ainda não há pacote final de instalação publicado neste repositório. Não instale arquivos de etapas intermediárias como se fossem uma versão estável.

Quando houver uma versão validada, esta página será atualizada com instruções, requisitos, arquivos disponibilizados e procedimento de restauração.

## Créditos

Projeto conduzido por **TI0CL (Cristiano Lima)**, com apoio de ferramentas de análise e tradução.

Contribuições, correções e relatos de teste poderão ser documentados conforme o projeto avançar.

## Aviso

**SHANK** e seus elementos relacionados pertencem aos respectivos titulares de direitos. Este projeto é uma iniciativa comunitária, independente e sem fins lucrativos. Não é afiliado, endossado ou patrocinado pelos desenvolvedores ou distribuidores do jogo.

Este repositório deve conter documentação e arquivos de tradução produzidos pelo projeto, não cópias integrais de arquivos proprietários do jogo. A utilização da tradução pressupõe que o usuário possua uma cópia legítima do jogo.
