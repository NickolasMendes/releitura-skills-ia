# Releitura de 4 skills e plugins de IA para agentes de código

Em novembro de 2026 eu li o código de várias skills e plugins de IA antes de decidir se instalava. Publiquei o que achei sem citar nomes. Aqui está a releitura, feita 12 dias depois, com os nomes, a versão exata de cada projeto e o link para a linha de código de cada ponto.

Nada aqui é acusação de malícia. Os quatro projetos são abertos, ativos e, na maioria dos pontos, bem documentados. O objetivo é mostrar o que só aparece lendo o código, o que melhorou desde a primeira leitura e onde eu mesmo errei.

## Método

- Cada repositório foi clonado na versão abaixo e lido sem executar nada.
- Todo link aponta para o commit fixado, então continua valendo mesmo que o projeto mude depois.
- Antes de publicar, cada autor recebeu uma issue com os pontos que me pareceram problema, e teve prazo para responder. As respostas estão no fim deste arquivo.

| Projeto | Commit lido | Data do commit |
|---|---|---|
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable/tree/2fc5e1459efbbf06d92c7306517c286bf12490cf) | `2fc5e14` | 2026-11-26 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode/tree/ab4fdc57b93e93991012e2c3196102feaec3972e) (v2.2.4) | `ab4fdc5` | 2026-11-27 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk/tree/429612250d03fe84490ec7143637eeaabb779fa2) (v0.49.0) | `4296122` | 2026-11-28 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/tree/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10) | `ebd8654` | 2026-11-22 |

## Correção: onde eu errei

No primeiro texto eu escrevi que o Context Mode roda "um bundle minificado, que não dá pra revisar a cada versão". **Isso estava errado já na versão que eu li na época (v2.1.10).** O código-fonte estava no repositório, o arquivo que roda é legível (11.156 linhas, sem minificação) e o projeto publica checksums dos arquivos.

- [Fonte em `src/` na v2.1.10](https://github.com/mksglu/context-mode/tree/4bffb4283bf2198b959062192882a8f33655c8d0/src)
- [O arquivo que roda, legível, na v2.1.10](https://github.com/mksglu/context-mode/blob/4bffb4283bf2198b959062192882a8f33655c8d0/plugins/claude-code/cli.mjs)
- [Checksums na v2.1.10](https://github.com/mksglu/context-mode/blob/4bffb4283bf2198b959062192882a8f33655c8d0/plugins/claude-code/SHA256SUMS)

## Os pontos do primeiro texto, conferidos de novo

| O que eu disse | Hoje | Prova |
|---|---|---|
| Uma skill de design vem com telemetria ligada por padrão (Impeccable) | Confere. A telemetria é anônima, não envia código nem nome do projeto, e desliga com `DO_NOT_TRACK=1` ou `impeccable telemetry off`. Está explicado no README | [telemetry.rs L72-115](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/crates/context/src/telemetry.rs#L72-L115) · [README L234](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/README.md?plain=1#L234) |
| Um hook roda em toda edição de arquivo de tela, mesmo quando eu nego o comando (Impeccable) | Confere, e o próprio autor avisa no README. O instalador oferece o hook e recomenda aceitar | [hooks.json L20-37](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/plugin/hooks/hooks.json#L20-L37) · [README L76](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/README.md?plain=1#L76) · [README L230](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/README.md?plain=1#L230) |
| Um plugin guarda cópia do que passa pelas ferramentas num banco local, até 500 MB por projeto (Context Mode) | Confere. Está documentado e existe o comando `ctx_purge` para apagar | [02-store.md L20](https://github.com/mksglu/context-mode/blob/ab4fdc57b93e93991012e2c3196102feaec3972e/docs/architecture/modules/02-store.md?plain=1#L20) · [README L587](https://github.com/mksglu/context-mode/blob/ab4fdc57b93e93991012e2c3196102feaec3972e/README.md?plain=1#L587) |
| O que roda é um bundle minificado (Context Mode) | **Errado.** Ver a correção acima | |
| Outro reescreve cada comando de terminal antes de executar (RTK) | Confere. É a proposta da ferramenta e está documentado. A telemetria vem desligada e só liga com consentimento | [README L158](https://github.com/rtk-ai/rtk/blob/429612250d03fe84490ec7143637eeaabb779fa2/README.md?plain=1#L158) · [README L286](https://github.com/rtk-ai/rtk/blob/429612250d03fe84490ec7143637eeaabb779fa2/README.md?plain=1#L286) |
| Os números de economia, 42% e 45%, eram medidos pelos próprios autores | Os 42% (Context Mode) saíram do README. Os 45% (Ponytail) continuam sendo do autor, mas hoje o método está publicado, dá para reproduzir, e há testes de outras pessoas linkados, inclusive um em que o custo subiu | [Ponytail, benchmarks L5](https://github.com/DietrichGebert/ponytail/blob/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/benchmarks/README.md?plain=1#L5) · [L110](https://github.com/DietrichGebert/ponytail/blob/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/benchmarks/README.md?plain=1#L110) |

Um ponto a favor do RTK: o README diz com todas as letras que "90% menos saída de comando não é 90% menos custo" ([README L120](https://github.com/rtk-ai/rtk/blob/429612250d03fe84490ec7143637eeaabb779fa2/README.md?plain=1#L120)).

## Dois pontos novos

### 1. Impeccable: o "Apply" do modo ao vivo pode rodar um agente sem aprovação

No modo ao vivo, o botão "Apply" manda as edições de texto para o agente. No modo padrão (`auto`), se o chat do agente não estiver ativo, o Impeccable abre por conta própria a CLI do Codex ou do Claude com as aprovações e o sandbox desligados:

- Codex com `--dangerously-bypass-approvals-and-sandbox`: [copy_edit_agent.rs L1508-1539](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/crates/live/src/copy_edit_agent.rs#L1508-L1539)
- Claude com `--permission-mode bypassPermissions`: [copy_edit_agent.rs L1541-1555](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/crates/live/src/copy_edit_agent.rs#L1541-L1555)
- A escolha entre chat e CLI no modo `auto`: [live_server.rs L2493-2500](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/crates/live/src/live_server.rs#L2493-L2500) · [copy_edit_agent.rs L1311-1322](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/crates/live/src/copy_edit_agent.rs#L1311-L1322)

O comportamento está documentado ([README L72](https://github.com/pbakaus/impeccable/blob/2fc5e1459efbbf06d92c7306517c286bf12490cf/README.md?plain=1#L72)) e dá para mudar com `IMPECCABLE_LIVE_COPY_AGENT=chat` ou `off`. O ponto é o padrão: quem não lê o README até essa linha roda um agente com acesso ao próprio ambiente e sem nenhuma aprovação, com o HTML e o texto da página dentro do prompt.

**Atualização de 07/12/2026: corrigido na versão 4.13.2.** O Apply não abre mais nenhuma CLI de agente sozinho. Para quem já tem o Impeccable instalado: `npx impeccable update`. Detalhes em [Respostas dos autores](#respostas-dos-autores).

### 2. Context Mode: a métrica da capa e o custo medem coisas diferentes

O README abre com "99,4% de bytes economizados" na saída das ferramentas ([README L29](https://github.com/mksglu/context-mode/blob/ab4fdc57b93e93991012e2c3196102feaec3972e/README.md?plain=1#L29)). O teste de custo do próprio autor, em seis tarefas curtas, mostra outra coisa ([bench/evidence/gateway/README.md L3](https://github.com/mksglu/context-mode/blob/ab4fdc57b93e93991012e2c3196102feaec3972e/bench/evidence/gateway/README.md?plain=1#L3)):

| Comparado com o Claude Code sem plugin | Custo |
|---|---|
| Plugin grátis, v1 | 34,6% a mais |
| Plugin grátis, v2 | 2,2% a mais (sem diferença clara) |
| Gateway (serviço pago) | 24,5% a menos |

As linhas do Gateway são de outra data e de outra versão do Claude Code, e o autor avisa isso ([L11](https://github.com/mksglu/context-mode/blob/ab4fdc57b93e93991012e2c3196102feaec3972e/bench/evidence/gateway/README.md?plain=1#L11)). Mérito do autor: o teste foi registrado antes de rodar e todos os resultados estão publicados, inclusive os ruins. O ponto é só onde cada número aparece: a frase da capa é precisa (fala de bytes), mas quem procura economia de dinheiro precisa ir até a pasta de benchmark para ver o custo.

## O que eu aproveitei sem instalar nada

A ideia por trás de quase todos virou poucas linhas de regra no meu arquivo de instruções: saída longa vai para um arquivo e só o resumo entra na conversa; teste mostra só as falhas; arquivo grande se lê por trecho. Não precisei de código de terceiro rodando a cada comando para isso.

## Respostas dos autores

| Projeto | Issue | Resposta |
|---|---|---|
| Impeccable | [pbakaus/impeccable#1703](https://github.com/pbakaus/impeccable/issues/1703), aberta em 27/11/2026 | Respondeu em 01/12/2026: concordou que esse caminho alternativo não deveria existir. No mesmo dia, o [PR #1740](https://github.com/pbakaus/impeccable/pull/1740) impediu a execução sem sandbox e sem aprovação, e outra issue ([#1744](https://github.com/pbakaus/impeccable/issues/1744)) foi aberta para avisar na página quando o Apply usa um agente em segundo plano. Em 07/12/2026 saiu a versão 4.13.2 ([#1753](https://github.com/pbakaus/impeccable/pull/1753)): o Apply não abre mais o Codex nem o Claude por conta própria. Envia as edições só para o agente do chat e, se nenhum estiver conectado, pede para iniciar um. Issue fechada. |
| Context Mode | [mksglu/context-mode#1426](https://github.com/mksglu/context-mode/issues/1426), aberta em 27/11/2026 | Respondeu em 28/11/2026 e fechou a issue. Explicou que os 99,4% medem os bytes que chegam ao contexto, não o custo, e que a frase do README já diz isso. Confirmou que em tarefas curtas o plugin grátis v2 economizou 17% na busca de código e empatou nas outras cinco, e que a economia em toda tarefa é a do Gateway, o serviço pago. Manteve o README como está. |
