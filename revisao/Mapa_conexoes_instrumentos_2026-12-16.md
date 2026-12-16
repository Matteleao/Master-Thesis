---
title: "Mapa de conexões entre os 24 instrumentos"
subtitle: "Ligações, trilhas documentais e decisões"
date: "16 de dezembro de 2026"
lang: pt-PT
---

**Conteúdo.** 1. Para que serve este documento · 2. Como ler as ligações · 3. Trilhas documentais por tema (12 trilhas) · 4. Os identificadores que carregam as trilhas · 5. O que não se liga · 6. Fichas por instrumento (A a X) · Anexo A. Matriz de ligações · Anexo B. Ligações por instrumento

# 1. Para que serve este documento

Este documento mostra como cada um dos 24 instrumentos se liga aos outros: de onde recebe informação, para onde a envia e em que secção ou campo essa ligação está escrita. Serve a quem tem o conjunto completo de documentos à frente e quer seguir um tema de um registo para o seguinte, até à decisão que ele gera e ao registo onde essa decisão é aplicada.

Nem todos os instrumentos se ligam entre si. Há instrumentos muito ligados (a MRL lê evidência de 22 outros), instrumentos quase isolados (a SIFSL liga-se apenas ao PSEAR, ao PIR e à MRL) e um instrumento terminal (o PIDLR lê dez instrumentos e não entrega a nenhum). O documento mostra também essas ausências.

**Base.** As ligações foram tiradas dos modelos em branco das versões finais (pasta `instrumentos-concluidos/`, as mesmas versões das imagens dos apêndices da tese): CCDM v0.2, MRL v1.0, POT v1.1, RACI v0.3, DTRM v0.2, TRE v0.4, SCR v0.5, SRR v1.0, SLCT v0.4, SCML v0.8, SART v1.1, CSST v2.0, IMP v1.0, IMC v1.5, SIRR v0.6, IQL v0.6, PSEAR v0.94, SIFSL v0.5, PFVR v0.7, ICDL v0.15, PIR v1.0, FUCR v0.9, CAPA v1.0 e PIDLR v0.4. Contam só as ligações que um dos dois modelos escreve: um campo, uma coluna, uma linha de encaminhamento, um gatilho ou um texto de fronteira. Os exemplos preenchidos não foram usados para traçar as ligações, porque têm as inconsistências descritas na análise dos 24 instrumentos (duas linhas temporais, IDs que colidem, pessoas fora do RACI).

**Fora do mapa.** O CIP, o registo de desvios, o log de contabilidade do dispositivo, o CRF e os sistemas do patrocinador aparecem em muitos instrumentos, mas não fazem parte dos 24. São referidos nas trilhas quando uma decisão sai para eles.

# 2. Como ler as ligações

## 2.1 Quatro tipos de ligação

A direção é sempre a do fluxo de informação: de quem produz para quem usa.

| Tipo | Significado | Exemplo |
|---|---|---|
| **R** · define regras | O destino aplica uma regra, um requisito ou uma condição definida na origem. | O CCDM dá ao RACI a lista de tarefas com o código C1–C3. |
| **D** · alimenta | A origem passa dados, contagens ou um identificador que o destino usa diretamente. | A SIFSL passa as contagens de rastreio ao indicador 1 do PIR. |
| **E** · encaminha | A origem envia uma ação, um achado ou um gatilho para o registo que é dono da resposta. | A CSST envia um sinal ligado ao cirurgião para a SLCT. |
| **V** · evidência | O destino lê a origem como evidência para uma decisão própria, sem a refazer. | A MRL lê o ICDL e a SLCT no marco M3. |

Um par pode ter mais de um tipo. O SART, por exemplo, alimenta a CSST com o tipo e a gravidade de cada evento (D) e encaminha-lhe os casos que pedem revisão antecipada (E).

## 2.2 Três níveis

As ligações seguem os três níveis da Figura 4.3 da tese, com um grupo anterior de instrumentos que fixam regras antes do primeiro participante.

| Nível | O que faz | Instrumentos |
|---|---|---|
| 0 · Regras e condições de partida | Definem tarefas, formação, requisitos e planos que os outros aplicam. | CCDM, DTRM, SIRR, IMP; folha de regras do PIR; POT Parte 1 |
| 1 · Registos de pessoa ou de evento | Uma pessoa, um participante, um caso, uma imagem ou uma visita. | TRE, SCR, SIFSL, PSEAR, IQL, ICDL, PFVR, SART, SCML |
| 2 · Revisão agregada | Leem muitos registos do nível 1 de uma vez e procuram padrões. | SLCT, CSST, FUCR, IMC, PIR, CAPA |
| 3 · Decisão que condiciona o trabalho seguinte | Decidem e fixam condições para o que vem depois. | RACI, SRR, POT (Parte 2), MRL, PIDLR |

Alguns instrumentos ocupam dois níveis. O TRE e o SCR são registos de uma pessoa, mas fecham com uma decisão (libertação ou credenciamento). O SRR é um registo de riscos e também o lugar das decisões de baixar, aceitar ou fechar um risco.

## 2.3 Números do mapa

- 166 ligações entre 162 pares de instrumentos: 68 encaminhamentos (E), 39 de evidência (V), 31 de dados (D) e 28 de regras (R).
- Dos 552 pares possíveis (24 × 23, com direção), 390 não têm ligação direta. A maior parte dessas ausências é esperada: o DTRM não tem razão para falar com o SCML, nem a SIFSL com o CAPA.
- Mais entradas: MRL (22), POT (15), IMC e CAPA (12), SRR (11).
- Mais saídas: IQL (12), SART, CSST, IMC e ICDL (11), SLCT (10).
- Menos ligações: SIFSL (3 instrumentos), SIRR (4), DTRM (5), PSEAR (7).
- Sem saídas para outro instrumento: PIDLR.

A matriz completa está no Anexo A e as contagens por instrumento no Anexo B.

# 3. Trilhas documentais por tema

Cada trilha responde a uma pergunta que um leitor faria ao conjunto de documentos. Os passos estão pela ordem em que a informação corre. Em cada passo indica-se o registo, o que nele se decide e para onde a trilha segue. No fim de cada trilha está o que convém verificar quando se segue a trilha num estudo real (a mesma referência em todos os registos, datas pela ordem certa).

As trilhas cruzam-se. O SART aparece nas trilhas 2, 3 e 7; o CAPA aparece em quase todas e fecha na trilha 12. Para passar de uma trilha a outra, siga o identificador do registo comum (secção 4).

## Trilha 1 · Quem pode fazer o quê: delegação, formação e libertação

*Pergunta: esta pessoa estava autorizada a fazer esta tarefa no dia em que a fez?*

1. **CCDM.** Cada tarefa recebe um ID (T01, T02…), um código de criticidade (C1 retida pelo PI, C2 delegável dentro de um limite, C3 rotina) e um nível de supervisão. *Decisão:* o que fica com o PI e o que pode ser delegado. *Segue para* DTRM, TRE, RACI, POT e SCR.
2. **DTRM.** Cada perfil de função (Role ID) recebe os módulos de formação ligados às tarefas do CCDM, com o método de avaliação. *Decisão:* o padrão de formação. Não liberta ninguém. *Segue para* TRE e RACI.
3. **SCR** (só tarefas cirúrgicas). Credenciamento do cirurgião para o procedimento. *Decisão:* credenciado, com condições ou não. *Segue para* a Secção B do TRE, como linha de qualificação.
4. **TRE.** Evidência da pessoa contra o perfil do DTRM (Secções B, C e D). *Decisão:* libertação por ID de tarefa do CCDM (Secção E): libertado, condicional ou não libertado. *Segue para* RACI e ICDL.
5. **RACI.** Para cada tarefa do CCDM (Secção D), só pode ser R uma função cujo titular e substituto tenham libertação no TRE para essa tarefa (e decisão do SCR, se for cirúrgica). *Decisão:* cobertura completa ou não. *As lacunas seguem para* POT, SRR ou CAPA.
6. **POT, Parte 1.** As tarefas C1 e as revistas em S1 são copiadas do CCDM, com o momento em que o PI atua.
7. **Uso no terreno.** O ICDL verifica, antes de cada caso, que o cirurgião está libertado (SCR, TRE) e consta do registo de delegação. A verificação 2 do IMC compara as tarefas feitas no período (ICDL, PFVR) com a delegação e a formação.
8. **Retorno.** Um achado do IMC ou do CAPA sobre delegação abre uma linha na Secção I do RACI e reabre o TRE. Uma disposição da SLCT pode alterar o TRE, o SCR ou o CCDM. A MRL confirma a prontidão no marco M1.

*Verificar:* o mesmo ID de tarefa aparece no CCDM, no DTRM (Secção D), no TRE (Secção E) e no RACI (Secção D). A revisão do CCDM citada no cabeçalho do TRE e do RACI é a mesma. A data de libertação no TRE é anterior à primeira vez que a pessoa aparece num ICDL ou PFVR.

## Trilha 2 · O cirurgião e a curva de aprendizagem

*Pergunta: o desempenho deste cirurgião ao longo dos casos levou a alguma mudança, e essa mudança foi aplicada?*

1. **SCR → TRE → RACI.** Credenciamento, libertação para a tarefa cirúrgica, atribuição como R (trilha 1). A SLCT recebe do SCR a condição de apoio inicial (proctoring, co-cirurgia) e do SRR os critérios e gatilhos de revisão.
2. **ICDL.** Cada caso regista duração, complexidade, componentes e substituições, e preenche o bloco "Case data for the SLCT".
3. **SLCT.** Lê os casos em sequência. Abre uma avaliação quando surge um gatilho (substituições repetidas, duração fora do esperado, desvios técnicos, complicações técnicas precoces em grupo). *Decisão:* continuar; adaptar controlos (nova formação, proctoring, restrição a casos de menor complexidade); ou escalada formal.
4. **Adaptar controlos** *segue para* TRE, SCR ou CCDM. **Escalada formal** *segue para* SRR ou CAPA, para o PI (POT) e para a CSST ou a rota do patrocinador.
5. **CSST e PIR.** A CSST compara as complicações por cirurgião (E1) com o resto do centro. O indicador 5 do PIR (consistência do cirurgião) lê a SLCT, o ICDL e a CSST. Ambos podem encaminhar para a SLCT.
6. **POT, Parte 2, linha 3.** O PI lê a SLCT depois das complicações (linha 2). *Decisão:* sem sinal, monitorizar, ação encaminhada ou escalada.
7. **SCR, Secção G.** A reavaliação regista o gatilho (revisão da SLCT, evento do SART, cluster da CSST) e o resultado: confirmado, restrito, suspenso ou restaurado. A restrição passa ao TRE e ao RACI.
8. **ICDL seguinte.** A verificação pré-operatória confirma que o cirurgião está libertado para este procedimento com a nova condição.

*Verificar:* o código do cirurgião é o mesmo no SCR, na SLCT, no SCML e na CSST (E1). A linha mais recente da Secção G do SCR é a que governa. *Lacuna:* a SLCT não tem campo para o ID do ICDL de cada caso, por isso a ligação caso a caso só se vê do lado do ICDL.

## Trilha 3 · Um evento de segurança, do bloco até à decisão

*Pergunta: o que aconteceu a este evento depois de ser detetado?*

1. **Origem.** No bloco (ICDL, tabela de eventos, coluna "SART · SCML"), numa visita (PFVR, revisão de segurança) ou numa imagem (IQL, Secção E). O registo de origem descreve brevemente e envia logo.
2. **SART.** Avaliação, notificação ao patrocinador e prazos. *A tabela de ligações do SART decide para onde o caso segue:* SCML (sempre), CSST (revisão antecipada se houver ameaça grave, cluster, nova categoria ou concentração num componente ou cirurgião), POT (o caso, um atraso ou uma decisão pendente pede o PI), SRR ou CAPA (só para falha recorrente ou controlo fraco, nunca para um caso isolado) e PIR (todo o caso notificável entra na contagem de prazos do período).
3. **SCML.** Recebe um Event ID e o perfil do evento: tipo, categoria principal, grupo de tempo, grau Clavien-Dindo, contexto de relação e achado de deficiência do dispositivo, tudo copiado do SART. Na Secção E, um achado pode ser enviado ao SART, à CSST, à SLCT, ao SRR, ao CAPA ou ao POT.
4. **CSST.** Lê um snapshot do SCML, os procedimentos do ICDL, os denominadores do PFVR e da SLCT, e o estado dos casos no SART. Calcula taxas por tempo (C2) e por grupo (E1 por cirurgião, E2 por componente, lote ou configuração) e testa os gatilhos T1 a T10. *Decisão:* sem padrão, padrão a vigiar, sinal a enviar, ou resultado limitado pelos dados. *Segue para* SLCT, SART, SRR, CAPA, POT, PIR ou IMC; um cluster reabre o SCR e chama uma revisão antecipada do IMP.
5. **POT, Parte 2, linhas 1 e 2.** O PI lê os casos abertos e os sinais. *Decisão:* restringir, supervisionar mais, continuar ou escalar. Os eventos graves e as revisões, explantes ou reoperações chegam ao PI logo, pelos gatilhos 8 e 9 da Secção C.
6. **PIR.** O indicador 4 (prazos de notificação) lê o SART. O indicador 5 lê a CSST.
7. **MRL e PIDLR.** A MRL lê o SART e o SCML nos marcos M4 e M6 (relatório final de segurança). O PIDLR revê segurança e complicações no fim do estudo.

*Verificar:* o ID do caso no SART corresponde a um Event ID no SCML, e os Event IDs citados num sinal da CSST existem no SCML. O grau no SCML é igual ao do SART. Cada caso notificável aparece na contagem do PIR do período certo.

## Trilha 4 · A entrada de um participante

*Pergunta: cada pessoa considerada está contabilizada, e cada pessoa operada foi incluída com elegibilidade decidida antes?*

1. **SIFSL.** Cada pessoa considerada recebe um código e uma linha, seja qual for o desfecho.
2. **PSEAR.** Uma decisão de elegibilidade para um candidato (código e linha da SIFSL no cabeçalho). As imagens usadas na decisão citam o ID do IQL. *Decisão:* elegível, não elegível ou suspenso até se resolver um ponto em aberto. Uma dúvida substancial chega ao PI pelo gatilho 4 do POT.
3. **Fecho do PSEAR.** Atualiza a linha da SIFSL, regista o motivo de não inclusão e abre o registo seguinte (por exemplo, o ICDL).
4. **ICDL.** A verificação pré-operatória confirma que o consentimento, a elegibilidade (PSEAR) e as verificações estão disponíveis.
5. **Revisão.** A SIFSL reconcilia-se com os PSEAR e os registos de inclusão (Secção D) e passa as contagens ao PIR (Secção E). O indicador 1 do PIR julga a qualidade da inclusão. O IMC confirma na verificação 1 que não houve procedimento antes do consentimento. A MRL lê a SIFSL e o PSEAR no marco M2.

*Verificar:* todo o PSEAR tem linha na SIFSL e toda a pessoa incluída tem PSEAR e registo de inclusão com datas iguais. A data da decisão no PSEAR é anterior à data do procedimento no ICDL. *Nota:* a SIFSL é o instrumento menos ligado do conjunto; a trilha passa toda pelo PSEAR.

## Trilha 5 · Imagem: da prontidão do centro à imagem de cada visita

*Pergunta: as imagens que sustentam decisões e endpoints eram adequadas, e o que se fez quando não eram?*

1. **SIRR.** Requisitos do patrocinador para o centro (equipamento, transferência, pessoal, leitores) e a resposta para cada categoria de problema. *Decisão:* o centro pode submeter a prontidão, com ou sem limites. A ativação é decisão do patrocinador. *Segue para* MRL (M0, M1).
2. **IQL.** Um conjunto de imagens por linha, ligado ao registo que o usa (PSEAR, ICDL ou PFVR). *Decisão:* completo, adequado e utilizável para o fim declarado. A consequência para o participante fica no registo que usa a imagem.
3. **Revisão periódica do IQL** (Secções D a G). As contagens por conjunto seguem para a FUCR e o PIR. As exceções (Secção E) citam o CAPA, o SRR, o SART ou o patrocinador, conforme o caso.
4. **Padrão.** Imagens inutilizáveis ou atrasadas de forma repetida chamam uma revisão antecipada do IMP e reabrem o SIRR. A verificação 7 do IMC revê o momento e a utilidade das imagens.
5. **MRL** M4 e M5: imagens utilizáveis antes da avaliação dos endpoints.

*Verificar:* cada PSEAR, ICDL e PFVR que cita uma imagem tem o ID de uma linha do IQL. *Lacunas:* o SIRR diz que o IQL, o PFVR e o IMC citam o ID do SIRR e o ID do requisito, mas nenhum dos três tem campo para isso. A FUCR não tem campo para as contagens do IQL. Nesta trilha, o primeiro passo e o passo 3 ficam sem ligação visível no destino.

## Trilha 6 · Seguimento dos participantes

*Pergunta: as visitas foram feitas na janela e completas, e onde estão os problemas?*

1. **ICDL.** A data do procedimento índice abre o calendário de visitas (cabeçalho do PFVR).
2. **PFVR.** Uma visita: componentes (D), exceções (I) e resultado (J). Um evento vai para o SART; as imagens para o IQL.
3. **FUCR.** Lê todos os PFVR sem os reabrir. Calcula as quatro medidas de seguimento contra a regra do indicador 3 do PIR, mapeia as visitas e procura onde os problemas se juntam (pessoa, semanas, componente, tempo de seguimento). *Decisão:* seguimento sob controlo ou não. *Segue para* PIR (indicador 3), IMC, CAPA, SRR e POT (coluna "Sent to").
4. **CSST.** Usa o PFVR para saber quantos participantes chegaram a cada tempo de seguimento (denominadores de C2).
5. **POT, Parte 2, linha 5**; **IMC**, verificação 8; **MRL**, marco M5; **PIDLR**, Secção B.

*Verificar:* o N da FUCR é igual ao número de PFVR previstos até à data. A regra aplicada na FUCR é a da folha de regras do PIR em vigor no período.

## Trilha 7 · Rastreabilidade do dispositivo e substituição de componentes

*Pergunta: cada componente implantado é rastreável, e as substituições tiveram consequência?*

1. **ICDL.** Lote, UDI, configuração planeada e implantada, substituições e problemas de instrumental.
2. **POT, Secção C.** Lote ou UDI em falta (gatilho 2) e substituição não planeada (gatilho 3) chegam ao PI de imediato.
3. **SART.** Uma deficiência do dispositivo segue a trilha 3.
4. **SLCT.** Substituições não planeadas repetidas são gatilho de avaliação (trilha 2).
5. **CSST, E2.** Complicações por componente, lote ou configuração.
6. **IMC**, verificações 3, 4 e 5: libertação estéril, rastreabilidade e reconciliação de componentes, prontidão da sala.
7. **PIR**, indicador 5, e encaminhamentos para **SRR** ou **CAPA**.
8. **MRL**, M3 (rastreabilidade de cada caso) e M6 (reconciliação do dispositivo assinada no fecho).

É a trilha que a tese usa como exemplo na Figura 4.3: uma substituição registada no ICDL é lida na SLCT, aparece no indicador 5 do PIR, leva a uma decisão no POT e a uma alteração no SCR, que se confirma no ICDL seguinte.

*Verificar:* os IDs do ICDL citados na CSST (E2) e no IMC existem. Cada discrepância de lote, UDI ou configuração tem destino no IMC (verificação 4).

## Trilha 8 · Risco: do registo ao controlo verificado

*Pergunta: cada risco identificado tem um controlo, e alguém verificou se o controlo funciona?*

1. **SRR.** Um risco a um fator crítico para a qualidade, com os controlos existentes e a prioridade. Os riscos entram a partir de 11 instrumentos: RACI, SART, SCML, CSST, SLCT, IQL, FUCR, IMC, PIR, CAPA e MRL.
2. **IMP, Secção C.** Cada verificação lista os IDs de risco do SRR cujos controlos verifica. Um controlo sem verificação é uma lacuna a levantar (linhas 13 e 14 para verificações novas).
3. **IMC.** Para cada verificação, avalia três coisas em separado: execução, evidência e eficácia. "Não eficaz" *segue para* CAPA ou SRR.
4. **SRR, Secção G.** Revisão do risco com a eficácia dos controlos. A prioridade só baixa depois de uma revisão mostrar que os controlos funcionam; uma ação planeada não chega.
5. **SRR, Secção I.** Decisões assinadas de baixar, aceitar, fechar ou escalar. *Seguem para* POT (Parte 2, linha 8) e MRL (condições de passagem de fase).

*Verificar:* cada controlo do SRR tem pelo menos uma verificação no IMP com o ID do risco. A versão do IMP citada no cabeçalho do IMC é a aprovada.

## Trilha 9 · Monitorização interna: plano, revisão e resposta

*Pergunta: o centro verificou o próprio trabalho como planeou, e respondeu ao que encontrou?*

1. **IMP**, aprovado antes do primeiro participante: verificações (C), critérios (D e E), frequência e amostra, gatilhos de revisão antecipada, destino mínimo para cada resultado (G) e alterações (I). Os revisores têm de estar libertados no registo de delegação (Secção H, ligação ao RACI).
2. **IMC**, por período ou por gatilho, com o ID e a versão do IMP. Cita os registos verificados pelo ID.
3. **Resposta.** Cada resultado segue o destino que o IMP fixou: POT, SRR, CAPA, CSST, PIR ou rota de segurança. Um achado sobre delegação vai para o RACI e o TRE; um achado de imagem reabre o SIRR.
4. **Mudança de regra.** Uma amostra ou regra diferente entra na Secção I do IMP, com a causa (IMC, CAPA, SRR, patrocinador). Nunca se aplica em silêncio.
5. **Revisão antecipada.** Chamada por evento grave (SART), cluster (CSST), padrão de imagem (IQL) ou ação corretiva falhada (CAPA).

*Verificar:* cada IMC cita a versão do IMP em vigor. Nenhuma verificação fora da regra no IMC deixa de ter linha na Secção I do IMP.

## Trilha 10 · A supervisão do PI

*Pergunta: o que chegou ao PI, quando, e o que decidiu?*

1. **Entradas fixas.** Tarefas retidas (Parte 1, do CCDM); nove gatilhos imediatos (Secção C), que vêm na prática do ICDL (1, 2, 3), do PSEAR (4), do SART (5, 8, 9), do IQL ou do PFVR (6) e do registo de desvios (7); ciclo de revisão (Parte 2): SART, SCML e CSST, SLCT, PIR, FUCR, IMC, CAPA, SRR e escaladas recebidas do CCDM, do SCR ou do RACI.
2. **Decisão por linha.** Sem sinal, monitorizar, ação encaminhada (com o ID do registo recetor) ou escalada.
3. **Saídas.** As ações corretivas vão para o CAPA e as lacunas que afetam um marco vão para a MRL seguinte. As outras ações seguem para o registo que a coluna "Destination record and ID" indicar.
4. **Revisão do plano.** O POT é revisto quando muda o CCDM, o RACI, um gatilho, um achado de marco da MRL ou um CAPA.

*Verificar:* cada gatilho da Secção C tem registo e prazo de notificação cumprido. Cada "ação encaminhada" tem um ID que existe no registo recetor.

## Trilha 11 · Marcos e passagem de fase

*Pergunta: com que evidência se decidiu avançar em cada fase?*

A MRL decide por marco e por unidade (centro, cirurgião, processo, coorte). Em cada marco lê a evidência de outros registos e não refaz a revisão deles.

| Marco | Decisão | Instrumentos lidos |
|---|---|---|
| M0 · Viabilidade | Capacidade do centro aceite | SIRR |
| M1 · Arranque | Libertação para incluir | RACI, CCDM, DTRM, TRE, SCR, SIRR, SRR, IMP |
| M2 · Primeiras inclusões | Continuar ou alargar a inclusão | PSEAR, SIFSL |
| M3 · Implementação do procedimento | Âmbito do procedimento seguinte | SCR, TRE, ICDL, SLCT |
| M4 · Pós-operatório imediato | O percurso continua para a coorte | ICDL, IQL, SART, SCML |
| M5 · Avaliação dos endpoints | A avaliação avança | PFVR, FUCR, IQL, IMC, PIR |
| M6 · Fecho | Fecho controlado | IMC, PIR, SART (e contabilidade do dispositivo) |
| M7 · Melhoria contínua | Fecho do ciclo de vida | CAPA, PIDLR |

A decisão da MRL não fecha registos de segurança, risco, CAPA ou autorização. As condições seguem para o POT, o RACI e o SRR.

*Verificar:* a revisão do SRR e o plano do POT citados no cabeçalho da MRL são os atuais.

## Trilha 12 · Fechar o ciclo: da ação corretiva à lição

*Pergunta: um problema encontrado levou a uma ação, a ação funcionou, e o que se aprendeu passou para a prática?*

1. **Origem.** Doze instrumentos enviam ações para o CAPA: RACI, SRR, SLCT, SCML, SART, CSST, IMC, IQL, ICDL, PIR, FUCR e POT.
2. **CAPA log.** Uma linha por CAPA no período, com o registo que a abriu ("Raised by"). Reconcilia-se com a fonte do sistema de qualidade e procura concentrações e causas partilhadas. *Decisão:* a carteira está sob controlo, que CAPAs pedem seguimento, fecho ou reabertura.
3. **Eficácia.** Volta ao SRR (o risco é revisto), ao POT (linha 7), ao IMP (uma ação falhada é gatilho e pode mudar uma regra), ao RACI e ao TRE (achados sobre delegação). O IMC verifica prazos e fecho (verificação 10).
4. **MRL, M7.** Ações fechadas e eficazes nos seus registos.
5. **PIDLR.** Revê o estudo por fase (C) e por domínio (D) a partir de dez instrumentos (B). Cada lição (E) é enviada a um registo recetor com dono e data (F): procedimento do centro, estudo futuro ou patrocinador. O que não ficou resolvido passa para um registo recetor (G).

*Verificar:* cada CAPA citado no IMC, no POT ou noutro registo existe no CAPA log do período. Cada Lesson ID aparece no registo recetor. *Nota:* aqui a rede acaba. O PIDLR não entrega a nenhum dos 24, e o CAPA v1.0 não guarda a análise de causa.

# 4. Os identificadores que carregam as trilhas

Para seguir uma trilha num conjunto real de documentos, procure o identificador que passa de um registo ao seguinte. A tabela mostra onde cada identificador nasce e onde volta a aparecer.

| Identificador | Nasce em | Volta a aparecer em |
|---|---|---|
| ID de tarefa (T01…) e revisão do CCDM | CCDM | DTRM (D), TRE (E), RACI (D), POT (Parte 1), SCR (cabeçalho) |
| Role ID (perfil) | DTRM (C) | RACI (C, D, I), SCR (cabeçalho), TRE (cabeçalho) |
| ID do TRE | TRE | RACI (C e I) |
| ID e resultado do SCR | SCR | TRE (B) |
| Código do candidato e linha | SIFSL | PSEAR (cabeçalho) |
| ID do PSEAR | PSEAR | SIFSL (C) |
| ID do ICDL | ICDL | PFVR (cabeçalho), SCML (C), CSST (E2), IQL (C) |
| ID do conjunto de imagens (IQL) | IQL | PSEAR, PFVR, ICDL |
| ID do caso SART | SART | SCML (C) |
| Event ID | SCML (C) | CSST (C2, sinais), SCML (D, E) |
| ID do snapshot do SCML | SCML | CSST (cabeçalho) |
| Review ID | SCML (E) | SCML (F) e o registo recetor |
| Signal ID | CSST | registos recetores dos encaminhamentos |
| Código do cirurgião | SCR e SLCT | SCML (C), CSST (E1) |
| ID do risco | SRR | IMP (C), POT (linha 8) |
| ID e versão do IMP | IMP | IMC (cabeçalho) |
| ID de revisão do POT | POT | SART (ligações), IMC (PI review required? POT ID), SRR (Linked POT / MRL review ID) |
| Marco da MRL | MRL | POT (itens levados ao marco seguinte), SRR |
| ID e período do PIR | PIR | SART (ligações) |
| ID do CAPA | sistema de qualidade e CAPA log | IMC, POT, IQL e todos os registos que o abriram |
| Lesson ID | PIDLR (E) | PIDLR (F, G, H) e o registo recetor |
| ID do SIRR e do requisito | SIRR | declarado para IQL, PFVR e IMC, sem campo em nenhum dos três |

# 5. O que não se liga

## 5.1 Ligações num só sentido

Nestes casos, a origem diz que passa informação, mas o destino não tem onde a receber. Quem segue a trilha a partir do destino não encontra o caminho de volta.

| Ligação declarada | O que diz a origem | O que falta no destino |
|---|---|---|
| SIRR → IQL, PFVR, IMC | "the IQL, PFVR and IMC cite SIRR ID and requirement ID" | Nenhum dos três tem campo para o ID do SIRR ou do requisito. |
| ICDL → SLCT | Bloco "Case data for the SLCT" e "SLCT entry" | A SLCT não tem campo para o ID do ICDL de cada caso. |
| IQL → FUCR | "set-based counts go to the FUCR (follow-up sets)" | A FUCR não cita o IQL em nenhum campo. |
| ICDL, PSEAR → POT | Gatilhos 1 a 4 da Secção C do POT | O ICDL e o PSEAR não têm campo para a notificação ao PI. A ligação só existe do lado do POT. (O SART tem: a linha POT da tabela de ligações.) |
| SART, CSST, IQL, CAPA → IMP | Gatilhos de revisão antecipada do IMP | Só a CSST e o IQL são nomeados nos gatilhos; o SART e o CAPA entram por descrição ("serious adverse event", "corrective action that failed"). |

## 5.2 Instrumentos com poucas ligações

- **SIFSL** (3): PSEAR, PIR e MRL. A completude do rastreio só se confirma por esta via.
- **SIRR** (4): IQL, PFVR, IMC e MRL, e três destas ligações não têm campo no destino (5.1). Na prática, o SIRR fica ligado à rede pela reabertura (problemas recorrentes do IQL, achados do IMC) e pela MRL.
- **DTRM** (5): CCDM, TRE, RACI, SCR e MRL. Não toca em nenhum registo operacional; o efeito chega ao terreno pelo TRE.
- **PSEAR** (7): SIFSL, IQL, ICDL, PIR, IMC, MRL e POT.

## 5.3 O nó terminal

O **PIDLR** lê dez instrumentos e não entrega a nenhum. As lições saem da rede para um "registo recetor" que o modelo deixa em aberto (procedimento do centro, estudo futuro, patrocinador). Só a MRL (M7) cita o PIDLR. É coerente com o papel do PIDLR, mas significa que a última ligação do ciclo não se pode seguir dentro dos 24 instrumentos.

## 5.4 Destinos em aberto

Três instrumentos de decisão têm uma coluna de destino livre, por isso as ligações que nascem deles só se veem no registo preenchido:

- **POT**: "Destination record and ID" (Parte 2). Os destinos fixos são só o CAPA e a MRL.
- **MRL**: as condições seguem para "destination records".
- **PIDLR**: "Receiving record · version" (Secção F).

## 5.5 Ausências esperadas

A maior parte dos 390 pares sem ligação direta não é falha. Os instrumentos de regras (CCDM, DTRM, SIRR) não precisam de falar com os registos de segurança; a SIFSL não precisa de falar com o CAPA; o SCML não precisa de falar com o DTRM. Nestes casos a ligação faz-se por um intermediário: o CCDM chega ao ICDL pelo TRE e pelo RACI; o SRR chega aos registos de ponto de cuidado pelo IMP e pelo IMC; o SCML chega ao PIR pela CSST. A coluna "Sem ligação direta com" do Anexo B mostra todos estes casos.

# 6. Fichas por instrumento

Cada ficha lista tudo o que o instrumento recebe e tudo o que entrega, com o tipo de ligação e o campo onde ela está escrita. A ordem é a da análise dos 24 instrumentos (A a X). As mesmas ligações aparecem duas vezes: na ficha da origem, em "Entrega a", e na ficha do destino, em "Recebe de".

### A. CCDM

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| POT | define regras | Limites das decisões do PI | CCDM quadro de fronteiras (linha POT) e coluna de escalada |
| SRR | define regras | Controlos de risco que limitam tarefas e supervisão | CCDM quadro de fronteiras (linha SRR) |
| SLCT | encaminha | Alterar limite ou supervisão da tarefa | SLCT disposições (Update … CCDM) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Delegação com códigos de criticidade | MRL M1 |
| POT | define regras | Tarefas C1/S0 e S1 que ficam com o PI; lista de escalada | POT Parte 1 (tarefas retidas) e C (mesma lista na coluna de escalada do CCDM) |
| RACI | define regras | Lista de tarefas com código C1–C3 e supervisão | RACI cabeçalho (ID CCDM) e D (uma linha por tarefa CCDM) |
| DTRM | define regras | IDs de tarefa (T01…) e limites de cada tarefa | DTRM C (coluna CCDM do perfil) e D (tarefas CCDM de cada módulo) |
| TRE | define regras | Código de criticidade, supervisão e limite de cada tarefa | TRE cabeçalho (versão CCDM) e E (libertação por ID de tarefa) |
| SCR | define regras | ID da tarefa cirúrgica | SCR cabeçalho (CCDM surgical task ID) |
| SLCT | define regras | Nível CCDM e referência atual | SLCT cabeçalho (Current SCR / CCDM / TRE) e B |

*Papel na rede.* Ponto de partida da trilha de delegação. Não lê registos operacionais: muda quando o SRR, o POT ou uma disposição da SLCT o obrigam a rever um limite de tarefa.

### B. MRL

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| CCDM | evidência | Delegação com códigos de criticidade | MRL M1 |
| POT | encaminha | Lacunas que afetam um marco | POT (Items carried to the next MRL milestone; Linked MRL milestone) |
| RACI | evidência | Delegação | MRL M1 |
| DTRM | evidência | Formação no dispositivo documentada | MRL M1 |
| TRE | evidência | Libertação em vigor | MRL M1 e M3 |
| SCR | evidência | Cirurgiões libertados | MRL M1 e M3 |
| SRR | define regras | Condições de passagem de fase | SRR ligações (Phase-gate conditions, MRL); MRL cabeçalho (Linked SRR ID) |
| SLCT | evidência | Revisão da curva quando devida | MRL M3 |
| SCML | evidência | Complicações imediatas | MRL M4 |
| SART | evidência | Revisão de complicações; relatório final de segurança | MRL M4 e M6 |
| CSST | evidência | Sinais de complicações | MRL (evidência citada) |
| IMP | evidência | Plano aprovado | MRL M1 |
| IMC | evidência | Dados de endpoint; reconciliação | MRL M5 e M6 |
| SIRR | evidência | Capacidade e prontidão de imagem | MRL M0 e M1 |
| IQL | evidência | Imagens utilizáveis | MRL M4 e M5 |
| PSEAR | evidência | Evidência de elegibilidade | MRL M2 |
| SIFSL | evidência | Log de rastreio | MRL M2 |
| PFVR | evidência | Visitas na janela | MRL M5 |
| ICDL | evidência | Rastreabilidade e passos críticos | MRL M3 e M4 |
| PIR | evidência | Indicadores | MRL M5 e M6 |
| FUCR | evidência | PROMs no prazo | MRL M5 |
| CAPA | evidência | Ações fechadas e eficazes | MRL M7 |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| POT | encaminha | Achado de marco revê o plano do PI | POT gatilhos de revisão (MRL milestone finding) |
| RACI | encaminha | Revisão de marco muda a delegação | RACI I (MRL milestone review) |
| SRR | encaminha | Condições de passagem de fase | SRR ligações (Phase-gate conditions, MRL) |
| PIDLR | evidência | Marcos e decisões | PIDLR B |

*Papel na rede.* É o nó com mais entradas (lê evidência de 22 instrumentos). Não substitui nenhum deles: cada marco só julga se a evidência chega para a decisão. As suas saídas vão para o POT, o RACI e o SRR, e por fim para o PIDLR.

### C. POT

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| CCDM | define regras | Tarefas C1/S0 e S1 que ficam com o PI; lista de escalada | POT Parte 1 (tarefas retidas) e C (mesma lista na coluna de escalada do CCDM) |
| MRL | encaminha | Achado de marco revê o plano do PI | POT gatilhos de revisão (MRL milestone finding) |
| RACI | define regras | Titulares das funções | POT cabeçalho (Linked RACI record ID) |
| RACI | encaminha | Lacunas de cobertura | RACI pontos de revisão (route to POT, SRR or CAPA); POT Parte 2 linha 9 |
| SCR | encaminha | Casos fora do âmbito e escaladas | POT Parte 2 linha 9 (Escalations received from CCDM, SCR, RACI) |
| SRR | encaminha | Decisões que pedem o PI; gatilhos atingidos | SRR ligações (PI decisions, POT); POT Parte 2 linha 8 |
| SLCT | encaminha | Notificar o PI | SLCT escalada formal; POT Parte 2 linha 3 |
| SCML | encaminha | Achado para o PI | SCML E (POT); POT Parte 2 linha 2 |
| SART | encaminha | Caso, atraso ou decisão pendente para o PI | SART ligações (POT review ID); POT Parte 2 linha 1 |
| CSST | encaminha | Restringir, supervisionar mais, continuar ou escalar | CSST encaminhamentos (POT); POT Parte 2 linha 2 |
| IMC | encaminha | Revisão do PI necessária | IMC (PI review required? POT ID); POT Parte 2 linha 6 |
| PSEAR | encaminha | Dúvida substancial sobre elegibilidade | POT C gatilho 4 (campo só do lado do POT) |
| ICDL | encaminha | Cirurgião não libertado, lote/UDI em falta, substituição não planeada | POT C gatilhos 1, 2 e 3 (campo só do lado do POT) |
| PIR | encaminha | Rota aberta pelo indicador | PIR (Routes opened); POT Parte 2 linha 4 |
| FUCR | encaminha | Seguimento para o PI | FUCR (Sent to); POT Parte 2 linha 5 |
| CAPA | encaminha | CAPA muda o plano de supervisão | POT gatilhos de revisão do plano (CAPA) |
| CAPA | evidência | Ações abertas e revisões de eficácia | POT Parte 2 linha 7 |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| CCDM | define regras | Limites das decisões do PI | CCDM quadro de fronteiras (linha POT) e coluna de escalada |
| MRL | encaminha | Lacunas que afetam um marco | POT (Items carried to the next MRL milestone; Linked MRL milestone) |
| CAPA | encaminha | Ação corretiva decidida pelo PI | POT (corrective action to the CAPA) |

*Papel na rede.* Recebe o ciclo de revisão inteiro (Parte 2, linhas 1 a 9) e os nove gatilhos imediatos (Secção C). Fixos, só tem dois destinos, o CAPA e a MRL; os outros seguem pela coluna "Destination record and ID", que fica em aberto.

### D. RACI

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| CCDM | define regras | Lista de tarefas com código C1–C3 e supervisão | RACI cabeçalho (ID CCDM) e D (uma linha por tarefa CCDM) |
| MRL | encaminha | Revisão de marco muda a delegação | RACI I (MRL milestone review) |
| DTRM | define regras | Role ID de cada função | RACI cabeçalho (ID DTRM) e C (Role ID = perfil DTRM) |
| TRE | define regras | Libertação por ID de tarefa, verificada antes de inscrever um R | RACI C (TRE record ID) e D (TRE release checked) |
| SCR | define regras | Restrição ou suspensão do cirurgião | SCR G → RACI I (tipo de alteração: SCR restriction or suspension) |
| IMC | encaminha | Achado sobre delegação | RACI I (IMC or CAPA finding on delegation) |
| CAPA | encaminha | Achado sobre delegação | RACI I (IMC or CAPA finding on delegation) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Delegação | MRL M1 |
| POT | define regras | Titulares das funções | POT cabeçalho (Linked RACI record ID) |
| POT | encaminha | Lacunas de cobertura | RACI pontos de revisão (route to POT, SRR or CAPA); POT Parte 2 linha 9 |
| SRR | encaminha | Lacunas de cobertura que são risco | RACI pontos de revisão |
| IMP | define regras | Revisores e substitutos libertados | IMP H (Every reviewer and backup is released… delegation log) |
| IMC | evidência | Registo de delegação | IMC verificação 2 |
| ICDL | define regras | Cirurgião e equipa no registo de delegação | ICDL verificação pré-operatória (on the delegation log) |
| CAPA | encaminha | Lacunas de cobertura que pedem ação | RACI pontos de revisão |

*Papel na rede.* Junta CCDM, DTRM, TRE e SCR numa única decisão de cobertura. As lacunas não ficam no RACI: seguem para o POT, o SRR ou o CAPA. As mudanças de titular entram na Secção I, com a causa (por exemplo, achado do IMC ou do CAPA, ou revisão de marco da MRL).

### E. DTRM

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| CCDM | define regras | IDs de tarefa (T01…) e limites de cada tarefa | DTRM C (coluna CCDM do perfil) e D (tarefas CCDM de cada módulo) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Formação no dispositivo documentada | MRL M1 |
| RACI | define regras | Role ID de cada função | RACI cabeçalho (ID DTRM) e C (Role ID = perfil DTRM) |
| TRE | define regras | Perfil, módulos aplicáveis e método de avaliação | TRE cabeçalho (perfil DTRM), B, C e D |
| SCR | define regras | Role ID da função cirúrgica | SCR cabeçalho (Role ID / função) |

*Papel na rede.* Só recebe do CCDM. Não toca em nenhum registo operacional nem de segurança: o efeito dele chega ao terreno pelo TRE e pelo RACI.

### F. TRE

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| CCDM | define regras | Código de criticidade, supervisão e limite de cada tarefa | TRE cabeçalho (versão CCDM) e E (libertação por ID de tarefa) |
| DTRM | define regras | Perfil, módulos aplicáveis e método de avaliação | TRE cabeçalho (perfil DTRM), B, C e D |
| SCR | alimenta | Decisão de credenciamento (ID e resultado) | TRE B (linha de qualificação) |
| SLCT | encaminha | Adaptar controlos: nova formação, restrição | SLCT disposições (Update TRE, SCR or CCDM); TRE gatilho SLCT review |
| IMC | encaminha | Achado reabre a libertação | TRE gatilhos (IMC finding) |
| CAPA | encaminha | CAPA reabre a libertação | TRE gatilhos (CAPA) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Libertação em vigor | MRL M1 e M3 |
| RACI | define regras | Libertação por ID de tarefa, verificada antes de inscrever um R | RACI C (TRE record ID) e D (TRE release checked) |
| SCR | define regras | Libertação específica do dispositivo | SCR texto de saídas (device-specific release is recorded in the TRE) |
| ICDL | define regras | Libertação em vigor para o caso | ICDL entradas (surgeon release SCR, TRE) |

*Papel na rede.* Ponte entre o padrão de formação (DTRM) e a pessoa concreta. A libertação por tarefa é o que o RACI e o ICDL verificam. Reabre-se com a SLCT, o IMC ou o CAPA.

### G. SCR

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| CCDM | define regras | ID da tarefa cirúrgica | SCR cabeçalho (CCDM surgical task ID) |
| DTRM | define regras | Role ID da função cirúrgica | SCR cabeçalho (Role ID / função) |
| TRE | define regras | Libertação específica do dispositivo | SCR texto de saídas (device-specific release is recorded in the TRE) |
| SLCT | encaminha | Revisão da curva reabre o credenciamento | SLCT disposições; SCR G (SLCT review) |
| SART | encaminha | Evento de segurança reabre o credenciamento | SCR G (Safety event, SART) |
| CSST | encaminha | Cluster de complicações reabre o credenciamento | SCR G (Complication cluster, CSST) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Cirurgiões libertados | MRL M1 e M3 |
| POT | encaminha | Casos fora do âmbito e escaladas | POT Parte 2 linha 9 (Escalations received from CCDM, SCR, RACI) |
| RACI | define regras | Restrição ou suspensão do cirurgião | SCR G → RACI I (tipo de alteração: SCR restriction or suspension) |
| TRE | alimenta | Decisão de credenciamento (ID e resultado) | TRE B (linha de qualificação) |
| SLCT | define regras | Condição de apoio inicial (proctoring, co-cirurgia) | SLCT B (SCR condition) |
| ICDL | define regras | Cirurgião libertado para o procedimento | ICDL verificação pré-operatória (Surgeon released… SCR) |

*Papel na rede.* Recebe gatilhos de reavaliação de três registos operacionais (SART, CSST, SLCT) e devolve a decisão ao TRE e ao RACI. É o ponto onde a trilha do cirurgião volta ao início.

### H. SRR

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| MRL | encaminha | Condições de passagem de fase | SRR ligações (Phase-gate conditions, MRL) |
| RACI | encaminha | Lacunas de cobertura que são risco | RACI pontos de revisão |
| SLCT | encaminha | Padrão material ou recorrente | SLCT escalada formal (Open or update SRR / CAPA) |
| SCML | encaminha | Achado que é risco | SCML E (SRR) |
| SART | encaminha | Falha recorrente ou controlo fraco | SART ligações (SRR or CAPA) |
| CSST | encaminha | Fraqueza local de processo | CSST encaminhamentos (SRR) |
| IMC | encaminha | Mudança no registo de risco | IMC (Need for CAPA or a change in the SRR) |
| IQL | encaminha | Risco de imagem | IQL E (risk record) |
| PIR | encaminha | Rota aberta pelo indicador | PIR (Routes opened) |
| FUCR | encaminha | Causa que é risco | FUCR (Sent to) |
| CAPA | alimenta | Ações e eficácia que alteram o risco | SRR (CAPA routes); CAPA register |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| CCDM | define regras | Controlos de risco que limitam tarefas e supervisão | CCDM quadro de fronteiras (linha SRR) |
| MRL | define regras | Condições de passagem de fase | SRR ligações (Phase-gate conditions, MRL); MRL cabeçalho (Linked SRR ID) |
| POT | encaminha | Decisões que pedem o PI; gatilhos atingidos | SRR ligações (PI decisions, POT); POT Parte 2 linha 8 |
| SLCT | define regras | Critério local e gatilhos de revisão | SLCT B (Local / SRR criterion; CIP / SRR) |
| SART | encaminha | Rota de segurança | SRR ligações e H (entrada urgente) |
| IMP | define regras | Riscos cujos controlos cada verificação cobre | IMP C (SRR risk IDs covered) e linhas 13–14 |
| CAPA | encaminha | Ação corretiva de um risco | SRR ligações (CAPA, sponsor and SART routes) |
| PIDLR | evidência | Riscos e controlos ao longo do estudo | PIDLR B |

*Papel na rede.* Recebe de 11 instrumentos e devolve-os como controlos a verificar (IMP), decisões do PI (POT) e condições de fase (MRL). Não se liga diretamente aos registos de ponto de cuidado (PSEAR, PFVR, ICDL): o risco chega lá pelo IMP e pelo IMC.

### I. SLCT

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| CCDM | define regras | Nível CCDM e referência atual | SLCT cabeçalho (Current SCR / CCDM / TRE) e B |
| SCR | define regras | Condição de apoio inicial (proctoring, co-cirurgia) | SLCT B (SCR condition) |
| SRR | define regras | Critério local e gatilhos de revisão | SLCT B (Local / SRR criterion; CIP / SRR) |
| SCML | encaminha | Achado ligado ao cirurgião | SCML E (SLCT) |
| CSST | encaminha | Variação dependente do cirurgião? | CSST encaminhamentos (SLCT) |
| ICDL | alimenta | Dados do caso para a curva de aprendizagem | ICDL (Case data for the SLCT; SLCT entry); sem campo na SLCT |
| PIR | encaminha | Rota aberta pelo indicador 5 | PIR (Routes opened) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| CCDM | encaminha | Alterar limite ou supervisão da tarefa | SLCT disposições (Update … CCDM) |
| MRL | evidência | Revisão da curva quando devida | MRL M3 |
| POT | encaminha | Notificar o PI | SLCT escalada formal; POT Parte 2 linha 3 |
| TRE | encaminha | Adaptar controlos: nova formação, restrição | SLCT disposições (Update TRE, SCR or CCDM); TRE gatilho SLCT review |
| SCR | encaminha | Revisão da curva reabre o credenciamento | SLCT disposições; SCR G (SLCT review) |
| SRR | encaminha | Padrão material ou recorrente | SLCT escalada formal (Open or update SRR / CAPA) |
| CSST | alimenta | Códigos de cirurgião e sequência de casos | CSST quadro de fontes (SLCT) e E1 |
| CSST | encaminha | Rota de complicações | SLCT escalada formal (CSST or sponsor route) |
| PIR | alimenta | Consistência do cirurgião | PIR indicador 5 |
| CAPA | encaminha | Padrão material ou recorrente | SLCT escalada formal |
| PIDLR | evidência | Curva de aprendizagem | PIDLR B |

*Papel na rede.* Tem a maior variedade de saídas de decisão: atualizar TRE, SCR ou CCDM, ou escalar para SRR, CAPA, POT ou CSST. A entrada principal (os dados de cada caso do ICDL) não tem campo próprio no modelo da SLCT.

### J. SCML

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| SART | alimenta | ID do caso, grau, relação, achado de DD | SART ligações (SCML event ID); SCML C e D (from SART) |
| ICDL | alimenta | Referência do procedimento | SCML C (ICDL / Procedure Reference) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Complicações imediatas | MRL M4 |
| POT | encaminha | Achado para o PI | SCML E (POT); POT Parte 2 linha 2 |
| SRR | encaminha | Achado que é risco | SCML E (SRR) |
| SLCT | encaminha | Achado ligado ao cirurgião | SCML E (SLCT) |
| SART | encaminha | Seguimento do caso | SCML E (Safety / SART) |
| CSST | alimenta | Eventos indexados e categorias (snapshot) | CSST cabeçalho (SCML snapshot ID) e C2 |
| IMC | evidência | Eventos indexados | IMC verificação 12 |
| CAPA | encaminha | Achado que pede ação | SCML E (CAPA) |
| PIDLR | evidência | Segurança e complicações | PIDLR B |

*Papel na rede.* Índice entre o caso individual (SART) e a revisão agregada (CSST). Só recebe do SART e do ICDL. As decisões de sinal ficam na CSST; o fecho do caso fica no SART.

### K. SART

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| SRR | encaminha | Rota de segurança | SRR ligações e H (entrada urgente) |
| SCML | encaminha | Seguimento do caso | SCML E (Safety / SART) |
| CSST | encaminha | Eventos completos e na rota de segurança? | CSST encaminhamentos (SART) |
| IQL | encaminha | Achado de segurança numa imagem | IQL E (safety record) |
| PFVR | encaminha | Evento na revisão de segurança da visita | PFVR D (SART if an event) |
| ICDL | encaminha | Evento ou problema de dispositivo no bloco | ICDL tabela de eventos (coluna SART · SCML) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Revisão de complicações; relatório final de segurança | MRL M4 e M6 |
| POT | encaminha | Caso, atraso ou decisão pendente para o PI | SART ligações (POT review ID); POT Parte 2 linha 1 |
| SCR | encaminha | Evento de segurança reabre o credenciamento | SCR G (Safety event, SART) |
| SRR | encaminha | Falha recorrente ou controlo fraco | SART ligações (SRR or CAPA) |
| SCML | alimenta | ID do caso, grau, relação, achado de DD | SART ligações (SCML event ID); SCML C e D (from SART) |
| CSST | alimenta | Tipo, gravidade e estado do evento | CSST quadro de fontes (SART) |
| CSST | encaminha | Revisão antecipada: ameaça grave, cluster, nova categoria | SART ligações (CSST, early review) |
| IMP | encaminha | Evento grave chama revisão antecipada | IMP gatilhos (campo só do lado do IMP) |
| IMC | evidência | Nota operatória e monitorização de complicações | IMC verificações 6 e 12 |
| PIR | alimenta | Prazos de notificação | SART ligações (PIR ID / period) → PIR indicador 4 |
| CAPA | encaminha | Falha recorrente ou controlo fraco | SART ligações (SRR or CAPA) |
| PIDLR | evidência | Segurança e complicações | PIDLR B |

*Papel na rede.* Com o IQL, a CSST, o IMC e o ICDL, é um dos instrumentos com mais saídas (11). A tabela de ligações do SART é o melhor ponto de partida para seguir um evento até ao PIR, ao POT e à CSST.

### L. CSST

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| SLCT | alimenta | Códigos de cirurgião e sequência de casos | CSST quadro de fontes (SLCT) e E1 |
| SLCT | encaminha | Rota de complicações | SLCT escalada formal (CSST or sponsor route) |
| SCML | alimenta | Eventos indexados e categorias (snapshot) | CSST cabeçalho (SCML snapshot ID) e C2 |
| SART | alimenta | Tipo, gravidade e estado do evento | CSST quadro de fontes (SART) |
| SART | encaminha | Revisão antecipada: ameaça grave, cluster, nova categoria | SART ligações (CSST, early review) |
| IMC | encaminha | Problema que não cabe numa linha de E | IMC encaminhamentos (Route: POT, SRR, CAPA, CSST, PIR…) |
| PFVR | alimenta | Participantes que chegaram a cada tempo de seguimento | CSST quadro de fontes (PFVR / visit schedule) |
| ICDL | alimenta | Procedimentos, componentes, configuração | CSST quadro de fontes e E2 |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Sinais de complicações | MRL (evidência citada) |
| POT | encaminha | Restringir, supervisionar mais, continuar ou escalar | CSST encaminhamentos (POT); POT Parte 2 linha 2 |
| SCR | encaminha | Cluster de complicações reabre o credenciamento | SCR G (Complication cluster, CSST) |
| SRR | encaminha | Fraqueza local de processo | CSST encaminhamentos (SRR) |
| SLCT | encaminha | Variação dependente do cirurgião? | CSST encaminhamentos (SLCT) |
| SART | encaminha | Eventos completos e na rota de segurança? | CSST encaminhamentos (SART) |
| IMP | encaminha | Cluster ou sinal chama revisão antecipada | IMP gatilhos (Complication cluster or signal from the CSST) |
| IMC | encaminha | Sinal que informa uma verificação | CSST encaminhamentos (PIR / IMC); IMC verificação 12 |
| PIR | alimenta | Sinal que informa um indicador | CSST encaminhamentos (PIR / IMC) → PIR indicador 5 |
| CAPA | encaminha | Primeira resposta falhou ou falha recorrente | CSST encaminhamentos (CAPA log) |
| PIDLR | evidência | Segurança e complicações | PIDLR B |

*Papel na rede.* Recebe de cinco fontes (SCML, ICDL, PFVR, SLCT, SART) e encaminha para 11 destinos. Com o SART, é o único instrumento que reabre o SCR e chama ao mesmo tempo uma revisão antecipada do IMP.

### M. IMP

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| RACI | define regras | Revisores e substitutos libertados | IMP H (Every reviewer and backup is released… delegation log) |
| SRR | define regras | Riscos cujos controlos cada verificação cobre | IMP C (SRR risk IDs covered) e linhas 13–14 |
| SART | encaminha | Evento grave chama revisão antecipada | IMP gatilhos (campo só do lado do IMP) |
| CSST | encaminha | Cluster ou sinal chama revisão antecipada | IMP gatilhos (Complication cluster or signal from the CSST) |
| IMC | encaminha | Regra de amostra diferente | IMC (entered in IMP section I); IMP I (reason: IMC) |
| IQL | encaminha | Padrão de imagens inutilizáveis ou atrasadas | IMP gatilhos de revisão antecipada |
| CAPA | encaminha | Ação falhada ou reaberta; mudança de regra | IMP gatilhos e I (reason: CAPA) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Plano aprovado | MRL M1 |
| IMC | define regras | Verificações, critérios, amostra e destino de cada resultado | IMC cabeçalho (IMP ID / version applied); IMP C, D, E, G |

*Papel na rede.* Recebe as regras do SRR e do RACI e entrega-as ao IMC. Não lê nenhum registo operacional: as mudanças de regra chegam pelo IMC e pelo CAPA (Secção I) e pelos gatilhos de revisão antecipada.

### N. IMC

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| RACI | evidência | Registo de delegação | IMC verificação 2 |
| SCML | evidência | Eventos indexados | IMC verificação 12 |
| SART | evidência | Nota operatória e monitorização de complicações | IMC verificações 6 e 12 |
| CSST | encaminha | Sinal que informa uma verificação | CSST encaminhamentos (PIR / IMC); IMC verificação 12 |
| IMP | define regras | Verificações, critérios, amostra e destino de cada resultado | IMC cabeçalho (IMP ID / version applied); IMP C, D, E, G |
| SIRR | define regras | IDs de requisito | SIRR (IMC cites SIRR ID); sem campo no IMC |
| IQL | evidência | Utilidade e momento das imagens | IMC verificação 7 |
| PSEAR | evidência | Elegibilidade assinada antes da cirurgia | IMC verificação 1 |
| PFVR | evidência | Execução do seguimento | IMC verificações 2 e 8 |
| ICDL | evidência | Delegação, esterilidade, rastreabilidade, sala, nota operatória | IMC verificações 2 a 6 |
| FUCR | encaminha | Problema para a monitorização interna | FUCR (Sent to: PIR indicator 3, IMC, CAPA, SRR, POT); IMC verificação 8 |
| CAPA | evidência | Prazos e fecho | IMC verificação 10 (CAPA log) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Dados de endpoint; reconciliação | MRL M5 e M6 |
| POT | encaminha | Revisão do PI necessária | IMC (PI review required? POT ID); POT Parte 2 linha 6 |
| RACI | encaminha | Achado sobre delegação | RACI I (IMC or CAPA finding on delegation) |
| TRE | encaminha | Achado reabre a libertação | TRE gatilhos (IMC finding) |
| SRR | encaminha | Mudança no registo de risco | IMC (Need for CAPA or a change in the SRR) |
| CSST | encaminha | Problema que não cabe numa linha de E | IMC encaminhamentos (Route: POT, SRR, CAPA, CSST, PIR…) |
| IMP | encaminha | Regra de amostra diferente | IMC (entered in IMP section I); IMP I (reason: IMC) |
| SIRR | encaminha | Achado reabre o SIRR | SIRR condições de reabertura (IMC finding) |
| PIR | alimenta | Desvios e completude de dados críticos | PIR indicadores 2 e 6 |
| CAPA | encaminha | Ação corretiva (o IMC só guarda o ID) | IMC (CAPA content stays in the CAPA log) |
| PIDLR | evidência | Monitorização interna | PIDLR B |

*Papel na rede.* Depois da MRL, é o instrumento com mais ligações (18 instrumentos distintos). Cita os registos que verificou pelo ID e não copia o conteúdo. As ações ficam no registo dono (CAPA, SRR, POT) e o IMC guarda só o ID.

### O. SIRR

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| IMC | encaminha | Achado reabre o SIRR | SIRR condições de reabertura (IMC finding) |
| IQL | encaminha | Problema recorrente reabre o SIRR | SIRR condições de reabertura |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Capacidade e prontidão de imagem | MRL M0 e M1 |
| IMC | define regras | IDs de requisito | SIRR (IMC cites SIRR ID); sem campo no IMC |
| IQL | define regras | Requisitos de imagem e resposta por categoria | SIRR (The IQL applies this response…); sem campo no IQL |
| PFVR | define regras | IDs de requisito | SIRR (PFVR cites SIRR ID); sem campo no PFVR |

*Papel na rede.* Ligação fraca. Declara que o IQL, o PFVR e o IMC citam o ID do SIRR e o ID do requisito, mas nenhum desses três modelos tem um campo para isso. Na prática, a única ligação com campos dos dois lados é a reabertura do SIRR por problemas recorrentes do IQL ou por achado do IMC.

### P. IQL

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| SIRR | define regras | Requisitos de imagem e resposta por categoria | SIRR (The IQL applies this response…); sem campo no IQL |
| PFVR | alimenta | Ligação da visita ao conjunto de imagens | IQL C (linked PFVR) |
| ICDL | alimenta | Ligação do conjunto ao procedimento | IQL C (linked PSEAR, ICDL or PFVR) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Imagens utilizáveis | MRL M4 e M5 |
| SRR | encaminha | Risco de imagem | IQL E (risk record) |
| SART | encaminha | Achado de segurança numa imagem | IQL E (safety record) |
| IMP | encaminha | Padrão de imagens inutilizáveis ou atrasadas | IMP gatilhos de revisão antecipada |
| IMC | evidência | Utilidade e momento das imagens | IMC verificação 7 |
| SIRR | encaminha | Problema recorrente reabre o SIRR | SIRR condições de reabertura |
| PSEAR | alimenta | Estado do conjunto de imagens usado na decisão | PSEAR tabela de imagem (IQL ID; adequate for the decision?) |
| PFVR | alimenta | Imagem da visita | PFVR tabela de resultados (Record: IQL or test ID) |
| ICDL | alimenta | Imagem pós-operatória registada | ICDL (Post-operative image… logged in the IQL) |
| PIR | alimenta | Contagens de conjuntos | IQL D |
| FUCR | alimenta | Contagens dos conjuntos de seguimento | IQL D (counts go to the FUCR); sem campo na FUCR |
| CAPA | encaminha | Problema recorrente ou por resolver | IQL E (cite a CAPA, risk, deviation, safety or sponsor record) |

*Papel na rede.* É o maior distribuidor da camada de ponto de cuidado (12 saídas). Serve três registos de participante (PSEAR, ICDL, PFVR) e manda contagens para a FUCR e o PIR. A ligação ao SIRR, a montante, não tem campo.

### Q. PSEAR

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| IQL | alimenta | Estado do conjunto de imagens usado na decisão | PSEAR tabela de imagem (IQL ID; adequate for the decision?) |
| SIFSL | alimenta | Código do candidato e linha do log | PSEAR cabeçalho (Candidate code, SIFSL line) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Evidência de elegibilidade | MRL M2 |
| POT | encaminha | Dúvida substancial sobre elegibilidade | POT C gatilho 4 (campo só do lado do POT) |
| IMC | evidência | Elegibilidade assinada antes da cirurgia | IMC verificação 1 |
| SIFSL | alimenta | Decisão, ID do PSEAR e motivo de não inclusão | PSEAR fecho (SIFSL entry updated; reason entered in the SIFSL); SIFSL C |
| ICDL | alimenta | Elegibilidade e consentimento; próximo registo aberto | PSEAR fecho (Next record opened); ICDL verificação pré-operatória |
| PIR | alimenta | Decisões de elegibilidade | PIR indicador 1 |

*Papel na rede.* Fecha com três ações que criam ligações: atualizar a SIFSL, abrir o registo seguinte (por exemplo, o ICDL) e registar o motivo de não inclusão. O gatilho 4 do POT (dúvida substancial sobre elegibilidade) existe só do lado do POT.

### R. SIFSL

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| PSEAR | alimenta | Decisão, ID do PSEAR e motivo de não inclusão | PSEAR fecho (SIFSL entry updated; reason entered in the SIFSL); SIFSL C |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Log de rastreio | MRL M2 |
| PSEAR | alimenta | Código do candidato e linha do log | PSEAR cabeçalho (Candidate code, SIFSL line) |
| PIR | alimenta | Contagens de rastreio e inclusão | SIFSL E → PIR indicador 1 |

*Papel na rede.* É o instrumento mais isolado (3 ligações: PSEAR, PIR, MRL). Não se liga ao ICDL, ao IQL nem a nenhum registo de segurança. A completude do log verifica-se contra o PSEAR e o registo de inclusão (Secção D).

### S. PFVR

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| SIRR | define regras | IDs de requisito | SIRR (PFVR cites SIRR ID); sem campo no PFVR |
| IQL | alimenta | Imagem da visita | PFVR tabela de resultados (Record: IQL or test ID) |
| ICDL | alimenta | Data do procedimento índice | PFVR cabeçalho (Index procedure date, ICDL ID) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Visitas na janela | MRL M5 |
| SART | encaminha | Evento na revisão de segurança da visita | PFVR D (SART if an event) |
| CSST | alimenta | Participantes que chegaram a cada tempo de seguimento | CSST quadro de fontes (PFVR / visit schedule) |
| IMC | evidência | Execução do seguimento | IMC verificações 2 e 8 |
| IQL | alimenta | Ligação da visita ao conjunto de imagens | IQL C (linked PFVR) |
| PIR | alimenta | Cumprimento do seguimento | PIR indicador 3 |
| FUCR | alimenta | Resultado da visita e componentes | PFVR J e D; FUCR lê os PFVR |

*Papel na rede.* Unidade: uma visita de um participante. Alimenta a FUCR, a CSST (denominadores por tempo de seguimento) e o PIR. Um evento na visita vai para o SART; o PFVR não liga diretamente ao SCML.

### T. ICDL

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| RACI | define regras | Cirurgião e equipa no registo de delegação | ICDL verificação pré-operatória (on the delegation log) |
| TRE | define regras | Libertação em vigor para o caso | ICDL entradas (surgeon release SCR, TRE) |
| SCR | define regras | Cirurgião libertado para o procedimento | ICDL verificação pré-operatória (Surgeon released… SCR) |
| IQL | alimenta | Imagem pós-operatória registada | ICDL (Post-operative image… logged in the IQL) |
| PSEAR | alimenta | Elegibilidade e consentimento; próximo registo aberto | PSEAR fecho (Next record opened); ICDL verificação pré-operatória |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Rastreabilidade e passos críticos | MRL M3 e M4 |
| POT | encaminha | Cirurgião não libertado, lote/UDI em falta, substituição não planeada | POT C gatilhos 1, 2 e 3 (campo só do lado do POT) |
| SLCT | alimenta | Dados do caso para a curva de aprendizagem | ICDL (Case data for the SLCT; SLCT entry); sem campo na SLCT |
| SCML | alimenta | Referência do procedimento | SCML C (ICDL / Procedure Reference) |
| SART | encaminha | Evento ou problema de dispositivo no bloco | ICDL tabela de eventos (coluna SART · SCML) |
| CSST | alimenta | Procedimentos, componentes, configuração | CSST quadro de fontes e E2 |
| IMC | evidência | Delegação, esterilidade, rastreabilidade, sala, nota operatória | IMC verificações 2 a 6 |
| IQL | alimenta | Ligação do conjunto ao procedimento | IQL C (linked PSEAR, ICDL or PFVR) |
| PFVR | alimenta | Data do procedimento índice | PFVR cabeçalho (Index procedure date, ICDL ID) |
| PIR | alimenta | Desvios e consistência do cirurgião | PIR indicadores 2 e 5 |
| CAPA | encaminha | Desvio que pede ação | ICDL (deviation / CAPA) |

*Papel na rede.* Gera três dos nove gatilhos imediatos do POT (cirurgião não libertado, lote ou UDI em falta, substituição não planeada).

### U. PIR

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| SLCT | alimenta | Consistência do cirurgião | PIR indicador 5 |
| SART | alimenta | Prazos de notificação | SART ligações (PIR ID / period) → PIR indicador 4 |
| CSST | alimenta | Sinal que informa um indicador | CSST encaminhamentos (PIR / IMC) → PIR indicador 5 |
| IMC | alimenta | Desvios e completude de dados críticos | PIR indicadores 2 e 6 |
| IQL | alimenta | Contagens de conjuntos | IQL D |
| PSEAR | alimenta | Decisões de elegibilidade | PIR indicador 1 |
| SIFSL | alimenta | Contagens de rastreio e inclusão | SIFSL E → PIR indicador 1 |
| PFVR | alimenta | Cumprimento do seguimento | PIR indicador 3 |
| ICDL | alimenta | Desvios e consistência do cirurgião | PIR indicadores 2 e 5 |
| FUCR | alimenta | Quatro medidas de seguimento | FUCR B → PIR indicador 3 |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Indicadores | MRL M5 e M6 |
| POT | encaminha | Rota aberta pelo indicador | PIR (Routes opened); POT Parte 2 linha 4 |
| SRR | encaminha | Rota aberta pelo indicador | PIR (Routes opened) |
| SLCT | encaminha | Rota aberta pelo indicador 5 | PIR (Routes opened) |
| FUCR | define regras | Regra do indicador 3 | FUCR B (applies the rule of PIR indicator 3); PIR folha de regras |
| CAPA | encaminha | Rota aberta pelo indicador | PIR (Routes opened: CAPA, SRR, POT, SLCT, sponsor) |
| PIDLR | evidência | Indicadores do estudo | PIDLR B |

*Papel na rede.* Lê resultados já contados por outros registos (SIFSL, PSEAR, ICDL, PFVR, SART, SLCT, CSST, IQL, FUCR, IMC) e não reconta. A folha de regras do PIR define também a regra que a FUCR aplica ao indicador 3.

### V. FUCR

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| IQL | alimenta | Contagens dos conjuntos de seguimento | IQL D (counts go to the FUCR); sem campo na FUCR |
| PFVR | alimenta | Resultado da visita e componentes | PFVR J e D; FUCR lê os PFVR |
| PIR | define regras | Regra do indicador 3 | FUCR B (applies the rule of PIR indicator 3); PIR folha de regras |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | PROMs no prazo | MRL M5 |
| POT | encaminha | Seguimento para o PI | FUCR (Sent to); POT Parte 2 linha 5 |
| SRR | encaminha | Causa que é risco | FUCR (Sent to) |
| IMC | encaminha | Problema para a monitorização interna | FUCR (Sent to: PIR indicator 3, IMC, CAPA, SRR, POT); IMC verificação 8 |
| PIR | alimenta | Quatro medidas de seguimento | FUCR B → PIR indicador 3 |
| CAPA | encaminha | Causa partilhada que pede ação | FUCR (Sent to) |
| PIDLR | evidência | Seguimento | PIDLR B |

*Papel na rede.* Lê todos os PFVR sem os reabrir. A coluna "Sent to" lista cinco destinos fixos (PIR indicador 3, IMC, CAPA, SRR, POT). As contagens de imagem de seguimento vindas do IQL não têm campo na FUCR.

### W. CAPA

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| POT | encaminha | Ação corretiva decidida pelo PI | POT (corrective action to the CAPA) |
| RACI | encaminha | Lacunas de cobertura que pedem ação | RACI pontos de revisão |
| SRR | encaminha | Ação corretiva de um risco | SRR ligações (CAPA, sponsor and SART routes) |
| SLCT | encaminha | Padrão material ou recorrente | SLCT escalada formal |
| SCML | encaminha | Achado que pede ação | SCML E (CAPA) |
| SART | encaminha | Falha recorrente ou controlo fraco | SART ligações (SRR or CAPA) |
| CSST | encaminha | Primeira resposta falhou ou falha recorrente | CSST encaminhamentos (CAPA log) |
| IMC | encaminha | Ação corretiva (o IMC só guarda o ID) | IMC (CAPA content stays in the CAPA log) |
| IQL | encaminha | Problema recorrente ou por resolver | IQL E (cite a CAPA, risk, deviation, safety or sponsor record) |
| ICDL | encaminha | Desvio que pede ação | ICDL (deviation / CAPA) |
| PIR | encaminha | Rota aberta pelo indicador | PIR (Routes opened: CAPA, SRR, POT, SLCT, sponsor) |
| FUCR | encaminha | Causa partilhada que pede ação | FUCR (Sent to) |

**Entrega a**

| Para | Tipo | O que segue | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Ações fechadas e eficazes | MRL M7 |
| POT | encaminha | CAPA muda o plano de supervisão | POT gatilhos de revisão do plano (CAPA) |
| POT | evidência | Ações abertas e revisões de eficácia | POT Parte 2 linha 7 |
| RACI | encaminha | Achado sobre delegação | RACI I (IMC or CAPA finding on delegation) |
| TRE | encaminha | CAPA reabre a libertação | TRE gatilhos (CAPA) |
| SRR | alimenta | Ações e eficácia que alteram o risco | SRR (CAPA routes); CAPA register |
| IMP | encaminha | Ação falhada ou reaberta; mudança de regra | IMP gatilhos e I (reason: CAPA) |
| IMC | evidência | Prazos e fecho | IMC verificação 10 (CAPA log) |
| PIDLR | evidência | Log de CAPA | PIDLR B |

*Papel na rede.* O CAPA v1.0 é um log de carteira: o campo "Raised by (record)" recebe de doze origens, mas o log não guarda a análise de causa (ver a análise dos 24 instrumentos). A eficácia volta ao SRR, ao POT e ao IMP.

### X. PIDLR

**Recebe de**

| De | Tipo | O que chega | Onde fica a ligação |
|---|---|---|---|
| MRL | evidência | Marcos e decisões | PIDLR B |
| SRR | evidência | Riscos e controlos ao longo do estudo | PIDLR B |
| SLCT | evidência | Curva de aprendizagem | PIDLR B |
| SCML | evidência | Segurança e complicações | PIDLR B |
| SART | evidência | Segurança e complicações | PIDLR B |
| CSST | evidência | Segurança e complicações | PIDLR B |
| IMC | evidência | Monitorização interna | PIDLR B |
| PIR | evidência | Indicadores do estudo | PIDLR B |
| FUCR | evidência | Seguimento | PIDLR B |
| CAPA | evidência | Log de CAPA | PIDLR B |

**Entrega a**

Nenhum outro instrumento.

*Papel na rede.* Nó terminal: lê dez instrumentos (Secção B) e não entrega a nenhum. As lições saem da rede para um registo recetor com dono e data (Secção F): procedimento do centro, estudo futuro ou patrocinador. Só a MRL (M7) cita o PIDLR.

# Anexo A · Matriz de ligações

Linha = origem; coluna = destino. R define regras ou condições; D alimenta com dados; E encaminha ação, achado ou gatilho; V serve de evidência para uma decisão. Célula vazia: sem ligação direta nesse sentido. O ponto (·) marca a diagonal.

| De \ Para | CCDM | MRL | POT | RACI | DTRM | TRE | SCR | SRR | SLCT | SCML | SART | CSST | IMP | IMC | SIRR | IQL | PSEAR | SIFSL | PFVR | ICDL | PIR | FUCR | CAPA | PIDLR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **CCDM** | · | V | R | R | R | R | R |  | R |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **MRL** |  | · | E | E |  |  |  | E |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | V |
| **POT** | R | E | · |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | E |  |
| **RACI** |  | V | RE | · |  |  |  | E |  |  |  |  | R | V |  |  |  |  |  | R |  |  | E |  |
| **DTRM** |  | V |  | R | · | R | R |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **TRE** |  | V |  | R |  | · | R |  |  |  |  |  |  |  |  |  |  |  |  | R |  |  |  |  |
| **SCR** |  | V | E | R |  | D | · |  | R |  |  |  |  |  |  |  |  |  |  | R |  |  |  |  |
| **SRR** | R | R | E |  |  |  |  | · | R |  | E |  | R |  |  |  |  |  |  |  |  |  | E | V |
| **SLCT** | E | V | E |  |  | E | E | E | · |  |  | DE |  |  |  |  |  |  |  |  | D |  | E | V |
| **SCML** |  | V | E |  |  |  |  | E | E | · | E | D |  | V |  |  |  |  |  |  |  |  | E | V |
| **SART** |  | V | E |  |  |  | E | E |  | D | · | DE | E | V |  |  |  |  |  |  | D |  | E | V |
| **CSST** |  | V | E |  |  |  | E | E | E |  | E | · | E | E |  |  |  |  |  |  | D |  | E | V |
| **IMP** |  | V |  |  |  |  |  |  |  |  |  |  | · | R |  |  |  |  |  |  |  |  |  |  |
| **IMC** |  | V | E | E |  | E |  | E |  |  |  | E | E | · | E |  |  |  |  |  | D |  | E | V |
| **SIRR** |  | V |  |  |  |  |  |  |  |  |  |  |  | R | · | R |  |  | R |  |  |  |  |  |
| **IQL** |  | V |  |  |  |  |  | E |  |  | E |  | E | V | E | · | D |  | D | D | D | D | E |  |
| **PSEAR** |  | V | E |  |  |  |  |  |  |  |  |  |  | V |  |  | · | D |  | D | D |  |  |  |
| **SIFSL** |  | V |  |  |  |  |  |  |  |  |  |  |  |  |  |  | D | · |  |  | D |  |  |  |
| **PFVR** |  | V |  |  |  |  |  |  |  |  | E | D |  | V |  | D |  |  | · |  | D | D |  |  |
| **ICDL** |  | V | E |  |  |  |  |  | D | D | E | D |  | V |  | D |  |  | D | · | D |  | E |  |
| **PIR** |  | V | E |  |  |  |  | E | E |  |  |  |  |  |  |  |  |  |  |  | · | R | E | V |
| **FUCR** |  | V | E |  |  |  |  | E |  |  |  |  |  | E |  |  |  |  |  |  | D | · | E | V |
| **CAPA** |  | V | EV | E |  | E |  | D |  |  |  |  | E | V |  |  |  |  |  |  |  |  | · | V |
| **PIDLR** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | · |


# Anexo B · Ligações por instrumento

"Recebe de" e "Entrega a" contam instrumentos distintos. "Liga-se a" junta os dois sentidos.

| Instrumento | Recebe de (n.º) | Entrega a (n.º) | Liga-se a (n.º de instrumentos distintos) | Sem ligação direta com |
|---|---|---|---|---|
| CCDM | 3 | 7 | 8 | SCML, SART, CSST, IMP, IMC, SIRR, IQL, PSEAR, SIFSL, PFVR, ICDL, PIR, FUCR, CAPA, PIDLR |
| MRL | 22 | 4 | 23 | (nenhum) |
| POT | 15 | 3 | 15 | DTRM, TRE, IMP, SIRR, IQL, SIFSL, PFVR, PIDLR |
| RACI | 7 | 7 | 11 | SLCT, SCML, SART, CSST, SIRR, IQL, PSEAR, SIFSL, PFVR, PIR, FUCR, PIDLR |
| DTRM | 1 | 4 | 5 | POT, SRR, SLCT, SCML, SART, CSST, IMP, IMC, SIRR, IQL, PSEAR, SIFSL, PFVR, ICDL, PIR, FUCR, CAPA, PIDLR |
| TRE | 6 | 4 | 9 | POT, SRR, SCML, SART, CSST, IMP, SIRR, IQL, PSEAR, SIFSL, PFVR, PIR, FUCR, PIDLR |
| SCR | 6 | 6 | 10 | SRR, SCML, IMP, IMC, SIRR, IQL, PSEAR, SIFSL, PFVR, PIR, FUCR, CAPA, PIDLR |
| SRR | 11 | 8 | 15 | DTRM, TRE, SCR, SIRR, PSEAR, SIFSL, PFVR, ICDL |
| SLCT | 7 | 10 | 12 | RACI, DTRM, SART, IMP, IMC, SIRR, IQL, PSEAR, SIFSL, PFVR, FUCR |
| SCML | 2 | 9 | 10 | CCDM, RACI, DTRM, TRE, SCR, IMP, SIRR, IQL, PSEAR, SIFSL, PFVR, PIR, FUCR |
| SART | 6 | 11 | 14 | CCDM, RACI, DTRM, TRE, SLCT, SIRR, PSEAR, SIFSL, FUCR |
| CSST | 6 | 11 | 14 | CCDM, RACI, DTRM, TRE, SIRR, IQL, PSEAR, SIFSL, FUCR |
| IMP | 7 | 2 | 8 | CCDM, POT, DTRM, TRE, SCR, SLCT, SCML, SIRR, PSEAR, SIFSL, PFVR, ICDL, PIR, FUCR, PIDLR |
| IMC | 12 | 11 | 18 | CCDM, DTRM, SCR, SLCT, SIFSL |
| SIRR | 2 | 4 | 4 | CCDM, POT, RACI, DTRM, TRE, SCR, SRR, SLCT, SCML, SART, CSST, IMP, PSEAR, SIFSL, ICDL, PIR, FUCR, CAPA, PIDLR |
| IQL | 3 | 12 | 12 | CCDM, POT, RACI, DTRM, TRE, SCR, SLCT, SCML, CSST, SIFSL, PIDLR |
| PSEAR | 2 | 6 | 7 | CCDM, RACI, DTRM, TRE, SCR, SRR, SLCT, SCML, SART, CSST, IMP, SIRR, PFVR, FUCR, CAPA, PIDLR |
| SIFSL | 1 | 3 | 3 | CCDM, POT, RACI, DTRM, TRE, SCR, SRR, SLCT, SCML, SART, CSST, IMP, IMC, SIRR, IQL, PFVR, ICDL, FUCR, CAPA, PIDLR |
| PFVR | 3 | 7 | 9 | CCDM, POT, RACI, DTRM, TRE, SCR, SRR, SLCT, SCML, IMP, PSEAR, SIFSL, CAPA, PIDLR |
| ICDL | 5 | 11 | 15 | CCDM, DTRM, SRR, IMP, SIRR, SIFSL, FUCR, PIDLR |
| PIR | 10 | 7 | 15 | CCDM, RACI, DTRM, TRE, SCR, SCML, IMP, SIRR |
| FUCR | 3 | 7 | 9 | CCDM, RACI, DTRM, TRE, SCR, SLCT, SCML, SART, CSST, IMP, SIRR, PSEAR, SIFSL, ICDL |
| CAPA | 12 | 8 | 16 | CCDM, DTRM, SCR, SIRR, PSEAR, SIFSL, PFVR |
| PIDLR | 10 | 0 | 10 | CCDM, POT, RACI, DTRM, TRE, SCR, IMP, SIRR, IQL, PSEAR, SIFSL, PFVR, ICDL |

