# OpenBot Vendas

**Uma operação comercial B2B tocada por sete agentes de IA, com aprovação humana em todo envio e o CRM como fonte única.**

Projeto que montei na [Lizard](https://datalizard.tech), que vende validação de renda com Open Finance para administradoras de consórcio. Os agentes leem as caixas de entrada, escrevem as mensagens, enviam e registram tudo no HubSpot. Nenhuma mensagem sai sem a minha aprovação.

👉 **[Abra a página interativa](https://romuloh21.github.io/openbot-vendas/)** para ver o mapa dos agentes e a simulação de um dia real. Ela também funciona sem internet: baixe o [`index.html`](index.html) e abra no navegador.

---

## Números (07/12 a 16/12/2026)

| | |
|---|---|
| Agentes | 7, cada um com missão e uma lista do que não pode fazer |
| Regras de negócio | 76, numeradas, numa fonte única |
| Decisões registradas | 48, com data e quem decidiu |
| Migração do histórico | 253 pessoas para o HubSpot, 0 falhas |
| Novas entradas qualificadas | 110 |
| Mensagens enviadas pelos agentes | 34 em 9 dias, todas aprovadas antes |
| Reuniões marcadas | 2 com administradoras |

## O problema

A primeira versão dos agentes funcionava, mas ninguém sabia dizer por quê. As instruções estavam em seis camadas que se contradiziam: o texto gravado em cada agente, memórias automáticas, skills e cerca de 15 documentos. Um protocolo mandava "só rascunhos", outro permitia enviar. Não existia um registro único do que tinha sido enviado.

Em 07/12 decidi recomeçar do zero em vez de remendar.

## Arquitetura

```mermaid
flowchart TB
    R([Rômulo<br/>aprova cada lote]) --> CSO[Lizard CSO<br/>coordena o dia]
    CSO --> F[Farmer<br/>lê as caixas]
    CSO --> FU[Follow-up<br/>calendário e texto]
    CSO --> H[HubSpot<br/>qualifica e registra]
    CSO --> O[Outbound<br/>1º contato]
    CSO --> E[Envio<br/>só envia]
    CSO --> C[Controle<br/>audita a semana]
    F -. lê .-> LI((LinkedIn))
    F -. lê .-> GM((Gmail))
    E --> LI
    E --> GM
    H --> CRM[(HubSpot CRM<br/>fonte única)]
    FU -. lê .-> CRM
    O -. lê .-> CRM
    C -. lê .-> CRM
```

| Agente | Faz | Não faz |
|---|---|---|
| **CSO** | Calcula o teto, aciona os outros na ordem, monta a fila e o fechamento | Não envia, não grava no CRM, não aceita aprovação repassada |
| **Farmer** | Lê respostas e confere pelo nome quem vai receber follow-up | Não abre conversas (lê a prévia), não envia |
| **Follow-up** | Lista quem vence, recalcula prazos em dias úteis, escreve o texto | Não toca em canal nenhum |
| **HubSpot** | Qualifica por persona e situação, registra cada envio, cria a próxima tarefa | Não apaga, não mescla, não cria propriedade sem aprovação |
| **Outbound** | Escreve o primeiro contato no modelo da persona | Não reescreve o modelo, não envia |
| **Envio** | Confere e envia o texto exato, com prova de cada item | Não altera nada, não reenvia item incerto, não grava no CRM |
| **Controle** | Compara aprovado × enviado × registrado e propõe uma melhoria por semana | Não declara vencedor com amostra pequena |

## Um dia de operação

1. Eu escrevo `abrir rotina comercial` no chat do CSO.
2. Os agentes leem o CRM e as caixas, e o CSO entrega a fila do dia num arquivo Markdown, em blocos: respostas, follow-ups, retomadas e primeiros contatos.
3. Eu leio e escrevo `Aprovo o lote AAAAMMDD`. Posso cortar itens ou mudar um texto.
4. O Envio confere janela, teto, destino e se a pessoa escreveu algo novo, e envia.
5. O HubSpot registra cada envio com uma nota marcada (`[LIZARD-SALES:lote/item]`) e cria a tarefa do próximo follow-up.
6. O CSO entrega o fechamento. Exemplo real de 11/12: *7 de 7 enviados, confirmados nos canais e registrados no HubSpot, 0 bloqueios, 0 incertos.*

## Travas de segurança

- **A aprovação só vale digitada por mim** no chat do coordenador. Quando uma aprovação foi repassada por outro sistema, o agente recusou, como desenhado.
- **Relato não é prova.** "Enviado" vem com link e horário; o registro no CRM é conferido por uma segunda leitura.
- **Só um agente envia e só um grava.** Como todos enxergam as ferramentas, a separação é por instrução e auditada em 100% dos itens.
- **Teto diário e janela de horário.** Começou com 5 mensagens no LinkedIn e 2 e-mails por dia e subiu para 10 + 6 com o processo estável.
- **Modelos com código e versão.** O agente troca só nome e assinatura; mudar uma frase gera um código novo.
- **Ensaio.** `ensaio de follow-up` roda tudo sem enviar nem gravar. Foi assim que os follow-ups foram validados.

## O que aprendi

- **Uma regra precisa morar em um lugar só.** O texto gravado em cada agente virou um ponteiro para a pasta de regras.
- **Limite de uso trava sem avisar.** O pedido ficava "na fila" e o turno terminava em um segundo, sem erro visível. Trocar de conta exigia reiniciar o aplicativo.
- **Dado migrado não é dado confirmado.** Dois de três e-mails da planilha antiga voltaram.
- **Ler pode alterar o estado.** Abrir uma conversa no LinkedIn a marca como lida; o agente lê só a prévia.
- **O CRM não registra tudo sozinho.** O registro virou tarefa explícita de um agente, com marcador auditável.
- **Mensagens na fila podem ser fundidas.** Um recado curto anulou uma tarefa longa; uma instrução por vez.

## Linha do tempo

| Data | Etapa |
|---|---|
| 07/12 | Diagnóstico e mapa de 15 processos comerciais |
| 08/12 | Modelo operacional, preparação do HubSpot, migração do histórico, agentes criados e testados, primeiro lote real |
| 09/12 | Follow-ups redesenhados, sétimo agente, dois ensaios sem envio |
| 10/12 | Follow-ups liberados; contatos de um vendedor que saiu entram com prioridade |
| 11/12 | Primeira onda de follow-ups: 7 de 7 |
| 16/12 | Dia de teto triplicado |
| Próximo | Primeiro relatório semanal do Controle e regras v1.1 |

## Ferramentas

OpenBot (agentes e navegador) · modelos GPT via Codex · Claude · Claude Code · HubSpot · Gmail · LinkedIn · MCP · CLI e API local · Python · Markdown

O sistema não tem código de produto: é feito de regras escritas, configuração de agentes e integrações. O desenho, as regras e a condução foram meus, com o Claude (Claude Code) como par de arquitetura e auditoria.

---

Rômulo Pereira · 2026
