# Análise detalhada dos 24 instrumentos do framework

Data: 16/12/2026. Versões analisadas: as finais, no branch `codex/thesis-work`, pasta `instrumentos-concluidos` (cópias idênticas em `revisao/instrumentos` do branch `claude/claudinho-status-check-8tzmxz`). Os outros branches não têm instrumentos. Conferi pelos cabeçalhos que as imagens dos Apêndices A a X da tese usam exatamente estas versões: tudo o que vale para os exemplos abaixo vale também para o PDF da tese.

**Como foi feita.** Cada instrumento foi lido inteiro, no modelo e no exemplo preenchido (com o estado das caixas marcadas), e comparado com:

1. a Tabela 4.3 da tese (finalidade, entradas, funcionamento, saída);
2. a seção do capítulo 4 que o descreve;
3. a Figura 4.4 (domínios CtQ e requisitos de desenho);
4. a Tabela 4.1 (seis funções) e a seção 4.7 (níveis de implementação);
5. os outros 23 instrumentos, para conferir nomes, IDs, datas e eventos.

Defeitos visuais suspeitos foram conferidos renderizando a página. Para cada instrumento há: identificação, o que a tese promete, aderência, integração, exemplo, problemas (importante ou menor), pontos fortes e recomendações.

## 1. Resumo

- **O desenho dos instrumentos é bom e, em geral, fiel à tese.** Os mais aderentes ao texto são SRR, SART, CSST, SCR, SLCT, PSEAR, IMC, IMP e ICDL. Todos têm fronteira explícita (o que fazem e o que não substituem), separam fazer, evidenciar e funcionar, e mandam cada ação para o registro dono. Isso dá coerência ao conjunto.
- **O problema maior está nos exemplos simulados, e não nos modelos.** Os exemplos não contam uma história única do estudo GLENOS-01:
  - há duas linhas do tempo (start-up em junho ou julho em SIRR, SRR, SIFSL, MRL, ICDL e PFVR; em setembro em CCDM, POT, RACI, DTRM, TRE e SCR);
  - pessoas que não estão no RACI, ou que aparecem em papéis incompatíveis (a mesma "Dr Lena Ortiz" é cirurgiã, radiologista, avaliadora da triagem e revisora da monitoria);
  - IDs de TRE e CAPA que colidem entre instrumentos;
  - eventos contados de formas diferentes.
- **Os exemplos contradizem duas regras de tempo que a tese apresenta como contribuição.** Pelo SIFSL, o primeiro participante entrou em 24/06/2026, mas o plano de monitoria (IMP) e as regras dos indicadores (PIR) foram aprovados em 12/08/2026 (Gaps 4 e 5), e a liberação para incluir no MRL é de 03/07. Um avaliador atento pode usar isso contra o argumento central.
- **O exemplo do SCML é de outro estudo** ("Northbridge", site NB-014, outras pessoas), e é ele que está no Apêndice J.
- **Há divergências reais entre o texto da tese e os instrumentos:**
  - regras dos indicadores no PIR diferentes das seções 4.5.1 a 4.5.6;
  - FUCR com as regras das medidas 3 e 4 invertidas em relação a 4.5.3, e regra diferente da do PIR para o mesmo indicador;
  - RACI com sete funções, contra as seis da Tabela 4.1, e níveis "Type A/B/C" que a tese não usa;
  - CAPA v1.0 como log de portfólio, sem causa raiz nem os passos da ISO 13485 que 4.5.7 descreve;
  - MRL sem o campo "domínios CtQ ainda afetados" da Tabela 4.3;
  - PSEAR com segunda revisão só quando o CIP exige;
  - SIRR sem o teste de concordância entre avaliadores;
  - TRE sem a versão do documento de treino.
- **Defeitos de forma:**
  - campo duplicado no cabeçalho do POT (visível no Apêndice C);
  - paginação errada no IQL preenchido;
  - faixa incompleta na página 1 do IMP;
  - nomes errados de instrumentos dentro de outros ("Image Quality Log", "Performance Indicator Review");
  - três instrumentos com outro padrão visual (SLCT, SCML, IQL).

## 2. Versões analisadas

| Ap. | Instrumento | Versão | Situação no acervo | Versão coexistente |
|---|---|---|---|---|
| A | CCDM | v0.2 | Aceito no histórico recebido | |
| B | MRL | v1.0 | Escolhido pelo autor em 31/10 | versão anterior ("blank_anterior") |
| C | POT | v1.1 | Concluído 30/10 | |
| D | RACI | v0.3 | Aceito no histórico recebido | |
| E | DTRM | v0.2 | Aceito no histórico recebido | |
| F | TRE | v0.4 | Aceito no histórico recebido | |
| G | SCR | v0.5 | Aceito no histórico recebido | |
| H | SRR | v1.0 | Concluído 31/10 | |
| I | SLCT | v0.4 | Confirmado 30/10 | |
| J | SCML | v0.8 | Concluído 31/10 (Clavien-Dindo) | v0.7 |
| K | SART | v1.1 | Concluído 31/10 (Clavien-Dindo) | v1.0 |
| L | CSST | v2.0 | Concluído 31/10 | |
| M | IMP | v1.0 | Concluído 31/10 | |
| N | IMC | v1.5 | Concluído 31/10 | |
| O | SIRR | v0.6 | Concluído 31/10 | |
| P | IQL | v0.6 | Concluído 31/10 | v0.5 |
| Q | PSEAR | v0.94 | Concluído 31/10 | |
| R | SIFSL | v0.5 | Concluído 31/10 | |
| S | PFVR | v0.7 | Concluído 31/10 | v0.4 (publicação adicional) |
| T | ICDL | v0.15 | Concluído 31/10 | |
| U | PIR | v1.0 | Aceito 31/10 | |
| V | FUCR | v0.9 | Revisto e exportado 31/10 | |
| W | CAPA | v1.0 | Aceito 31/10 | |
| X | PIDLR | v0.4 | Concluído 31/10 | |

Cinco instrumentos de governança (CCDM, RACI, DTRM, TRE, SCR) aparecem como "aceitos no histórico recebido", sem a declaração de conclusão que os outros têm. Vale confirmar que são mesmo as versões finais.

## 3. Quadro-resumo

| Instrumento | Aderência ao texto da tese | Ponto mais importante |
|---|---|---|
| CCDM | Alta | "S1 + S2" não definido; grau ligado ao domínio, não ao fator CtQ |
| MRL | Média | Falta "domínios CtQ ainda afetados"; marco M3 pulado no exemplo |
| POT | Alta | Campo CCDM duplicado no cabeçalho; linha do tempo diferente do MRL |
| RACI | Média | Sete funções contra seis; "Type A/B/C"; nada sobre uso sem CCDM |
| DTRM | Alta | Falta coluna de evidência; nomes de perfil diferentes do RACI |
| TRE | Alta | Falta a versão do documento de treino |
| SCR | Alta | Reavaliação com vocabulário diferente das quatro categorias |
| SRR | Muito alta | Exemplo com E desatualizado e decisor errado |
| SLCT | Muito alta | Sem coluna de complicação; caso 2 sem a fratura registrada no POT e no SCR |
| SCML | Alta | Exemplo de outro estudo (Northbridge) |
| SART | Muito alta | Prazo de notificação diferente do SRR |
| CSST | Muito alta | Exemplo: PI operando, contagem incompatível com o SLCT, evento contado duas vezes |
| IMP | Alta | Exemplo: aprovado depois do primeiro participante; Role IDs inexistentes |
| IMC | Alta | Exemplo: revisora fora do RACI; regra do IMP não seguida |
| SIRR | Média | Falta teste de concordância entre avaliadores |
| IQL | Alta | Sem ID do requisito do SIRR; paginação errada |
| PSEAR | Alta | Segunda revisão só quando o CIP exige |
| SIFSL | Alta | Inclusão antes da liberação do MRL |
| PFVR | Alta | PROMs feitos fora da delegação; visita diferente no IQL |
| ICDL | Alta | Pessoas do exemplo fora do RACI |
| PIR | Baixa nas regras | Regras dos seis indicadores diferentes de 4.5.1 a 4.5.6 |
| FUCR | Média | Medidas 3 e 4 invertidas em relação a 4.5.3; regra diferente do PIR |
| CAPA | Baixa | Log de portfólio sem causa raiz nem passos da ISO 13485 |
| PIDLR | Alta | Exemplo de 2028 com dados só até 2026; segurança dada como pontual |
## 4. Problemas transversais

### 4.1 Diferenças entre o texto da tese e os instrumentos

São as mais sensíveis para a defesa, porque um membro do júri que leia a tese e o apêndice encontra duas versões da mesma coisa.

| Tema | Tese | Instrumento | Onde mexer |
|---|---|---|---|
| Funções | Seis (Tabela 4.1) | Sete: o RACI acrescenta "Operating surgeon" | RACI ou texto de 4.2.2 e 4.7 |
| Níveis de implementação | Organização não hospitalar, hospital não acadêmico, organização acadêmica (12, 18, 24 instrumentos) | "Type A / B / C"; o exemplo diz "Type B, all 24" | RACI |
| Uso sem CCDM no nível mínimo | RACI faz o papel do CCDM | RACI pressupõe o CCDM | RACI |
| Regras dos indicadores | 4.5.1 a 4.5.6 | Folha C do PIR com regras diferentes (desvio importante só leva a revisão; seguimento numa taxa só; consistência do cirurgião por contagem de eventos) | PIR ou texto |
| Seguimento | 4.5.3: uma visita sem componente de desfecho leva a revisão; perda apesar de esforço leva a ação | FUCR inverte as duas; regra por N diferente da do PIR | FUCR e PIR |
| CAPA | Causa raiz e passos da ISO 13485, incluindo a checagem de impacto no CIP e na segurança | Log de portfólio que remete ao QMS | CAPA (folha individual) ou texto de 4.5.7 |
| Decisão de marco | Tabela 4.3: diz quais domínios CtQ continuam afetados | MRL sem esse campo | MRL |
| Quatro pontos de revisão | 4.2.1: quatro marcos | MRL oferece oito (M0 a M7) | Uma frase na tese ou marcação no MRL |
| Segunda revisão na elegibilidade | Obrigatória para critérios de imagem ou de várias fontes | Só quando o CIP ou o site exige | PSEAR |
| Concordância entre avaliadores | Testada antes do primeiro participante | Nenhum instrumento registra | SIRR (ou TRE) |
| Versão do documento de treino | Registrada em cada treino | Sem coluna | TRE |
| Reavaliação do cirurgião | Nas mesmas quatro categorias | Confirmed / Restricted / Suspended / Restored | SCR |
| Grau de criticidade | Vem dos fatores CtQ da investigação | CCDM liga ao domínio | CCDM |
| Complicações por caso | Entrada do SLCT | Sem coluna | SLCT |

### 4.2 Os exemplos simulados não contam uma história só

1. **Duas linhas do tempo.** Grupo A: SIRR (ativação em 16/06), SRR (aberto em 02/06), SIFSL (primeira inclusão em 24/06), MRL (start-up em 03/07), ICDL-014-002 (08/07), PFVR e IMC-01 (30/07). Grupo B: CCDM, POT, RACI, DTRM, TRE e SCR (v0.1 e start-up em 15/09; "two surgeries in September"; CIP v4.2 emitido em 15/09). O SLCT começa os casos de S03 em 29/09.
2. **Regras de tempo da tese contrariadas pelos próprios exemplos.**
   - IMP v1.0 aprovado em 12/08 e regras do PIR em vigor desde 12/08, quando a primeira inclusão foi em 24/06 (Gaps 4 e 5).
   - Liberação para incluir (MRL M1) em 03/07, depois da primeira inclusão.
3. **Pessoas.** O RACI nomeia 13 pessoas. Os exemplos usam várias outras, e algumas em papéis incompatíveis:
   - Dr Lena Ortiz: Sub-I, cirurgiã, radiologista, avaliadora da triagem e revisora do IMC;
   - Dr R. Teixeira: Sub-I e "backup PI", quando o RACI diz que o PI não tem substituto;
   - Elena Martin e Tom Reyes, ambos "P-09";
   - Dr Helen Meyer, Nadia Costa, Grace Park, Ana Ruiz;
   - Laura Gomez e Dr Sofia Chen, no estudo Northbridge.
   - Os Role IDs P-08 e P-09 não existem no RACI.
   - O CSST diz que o PI opera ("S-01, PI"); o POT diz que não.
4. **IDs.**
   - TRE: TRE-014-07, -08, -09, -11 e -12 apontam para pessoas diferentes em RACI, SRR, SIRR, IMP e PFVR.
   - CAPA: pelo menos cinco formatos (CAPA-014-01, CAPA-014-002, CAPA-014-003, CAPA-014-2026-003, CAPA-014-04). O CAPA log diz que o período tem só quatro CAPAs, mas POT, DTRM, SART e SRR citam outros.
   - Riscos: SRR-001 a 006, R-01 a R-19, SRR-014-12.
   - Revisões de registro: v0.2, r2, v1, rev. 23, v3.
   - Códigos de participante: 014-002 e 014-0002.
   - Imagens: "IQL-014-012" por imagem no PSEAR, contra registro por período com Set ID no IQL.
   - Cirurgião: S03 e S-03.
5. **Eventos.**
   - A fratura do caso 2 está no POT e no SCR, mas não no SLCT.
   - O CSST conta a luxação e a separação do liner como dois eventos IIIb.
   - O SART tem a notificação 27 h atrasada; PIR e PIDLR dizem que as notificações foram pontuais.
   - IQL, PFVR e FUCR divergem sobre qual visita atrasou e qual raio X foi inutilizável.
   - O SRR diz que a segunda checagem foi pulada "no fim de semana", mas o procedimento foi numa sexta-feira.
6. **Outro estudo.** O exemplo do SCML (Apêndice J) é do estudo Northbridge.

Sugestão de método para corrigir: escrever uma "linha do tempo mestra" do GLENOS-01 (datas, participantes, cirurgiões, pessoas e Role IDs, eventos, IDs de cada registro) e refazer os exemplos a partir dela. O SRR, o SART, o CSST, o PIR e o CAPA log já contam boa parte da história; o resto se ajusta a eles.

### 4.3 Nomes e notação

- "Image Quality Log" em SIRR, PSEAR e PFVR (o nome é "Imaging Quality Log"); "Performance Indicator Review" no SIFSL (o nome é "Performance Indicator Record").
- Revisão de registro do site escrita como "v0.x", igual à versão do modelo (ex.: "CCDM-014 v0.2" num modelo v0.2). Padronizar "r1, r2..." para registros.
- A Tabela 4.3 usa "not pass" e o MRL usa "Blocked"; a Tabela 4.3 descreve a disposição do CSST como "maintain, investigate, escalate, close" e o CSST usa outros termos.

### 4.4 Forma

- POT: "Linked CCDM record ID / revision" duplicado nas páginas 1 a 3, visível no Apêndice C.
- IQL preenchido: duas folhas com "Page 2 of 4" e conclusão "Page 4 of 4" num arquivo de cinco páginas.
- IMP: faixa "First review · due after the first 3" incompleta no fim da página 1.
- SLCT, SCML e IQL têm outro padrão visual (travessão no título, rodapé "SIMULATED - FICTITIOUS DATA", Title Case, "X" impresso ao lado das caixas) e, no SLCT, um inglês mais rebuscado que o resto.
- Tamanho: CSST (11 páginas), IMP (9) e MRL (8) pesam para o nível mínimo; formas curtas para revisões sem gatilho ajudariam o DR12.

## 5. Prioridades

Como a tese já está fechada, separei por momento.

**Antes da defesa (preparar respostas, sem mexer na tese):**

1. Ter uma resposta pronta para "por que o exemplo aprova o IMP e as regras do PIR depois do primeiro participante?". Sugestão: são exemplos ilustrativos montados em momentos diferentes, e a regra vale como está na tese. Mostrar no SIFSL e no PIR onde a regra seria cumprida.
2. Saber explicar as divergências da seção 4.1, sobretudo PIR contra 4.5.x, FUCR contra 4.5.3, seis contra sete funções, e o CAPA como log de portfólio.
3. Saber que o Apêndice J traz outro estudo (Northbridge) e por quê.

**Depois da defesa (repositório do Apêndice Y e eventual errata):**

1. Linha do tempo mestra e exemplos refeitos.
2. Alinhar PIR e FUCR com 4.5.x (ou o texto com eles) e usar uma regra única para o indicador 3.
3. Folha individual de CAPA.
4. Campos que faltam: domínios afetados (MRL), concordância entre avaliadores (SIRR), versão do treino (TRE), complicação (SLCT), ID de requisito do SIRR (IQL), fator CtQ (CCDM), checagem de CAPAs abertos (PIDLR).
5. Corrigir nomes, notação de revisão, paginação, campo duplicado e o padrão visual de SLCT, SCML e IQL.

## 6. Análise por instrumento

### A. CCDM, Criticality-Coded Delegation Matrix (v0.2)

**Identificação.** Pilar Governança, Apêndice A. Três páginas: A (finalidade e uso), B (fronteiras e interfaces), C (códigos de criticidade C1 a C3), D (níveis de supervisão S0 a S3), E (revisão e aprovação), F (matriz de tarefas, folha de continuação). Fases (Fig. 4.2): preparado no start-up e usado em todas as fases da condução e no close-out. Não há versão concorrente. Status no acervo: "aceito no histórico recebido", não declarado "concluído" pelo autor como os de 30 e 31/10.

**O que a tese promete.** Tabela 4.3: define quais tarefas podem ser delegadas e quanta supervisão cada uma exige; classifica cada tarefa por criticidade e registra função autorizada, pré-requisito, nível de supervisão e gatilho de escalonamento; a saída são os limites de delegação e supervisão de que o resto do framework parte. Seção 4.2.1: o grau vem dos fatores CtQ da própria investigação e a distinção entre decisões do PI e revisões posteriores é revista a cada ciclo de supervisão. Seção 4.2.2: o registro é baseado em tarefa e graduado, condicionado à competência e controlado por versão ("each change of person, task, or grade is dated"). Fig. 4.4: carrega o controle do CtQ6 e apoia o CtQ1; resposta direta a DR1 e DR10.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Criticidade por tarefa | Cumpre | C (C1 a C3) e coluna Code em F |
| Função autorizada e pré-requisito | Cumpre | "Minimum role / qualification" e "Permitted boundary" em F |
| Nível de supervisão | Cumpre | D (S0 a S3) e coluna em F |
| Gatilho de escalonamento | Cumpre | Coluna "PI trigger" em C e "PI / specialist escalation trigger" em F |
| Grau derivado dos fatores CtQ da investigação | Parcial | F pede só o domínio CtQ (ex.: "CtQ5 Procedural delivery"), não o fator concreto; o SRR v1.0 exige domínio + fator + fonte |
| Revisão a cada ciclo de supervisão | Parcial | E lista gatilhos de revisão e uma data, mas não amarra a revisão ao ciclo do POT |
| Controle de versão com cada mudança datada | Parcial | Há revisão do registro, "supersedes" e "change trigger"; falta um histórico de linhas alteradas entre revisões |
| Condicionado à competência | Cumpre por divisão de papéis | B deixa claro que a liberação individual está no TRE; o CCDM só fixa o requisito |

**Integração.** Declara saídas para DTRM, RACI, TRE e POT, e diz que os IDs de tarefa (T01, T02...) são citados pelo DTRM, pelo TRE e pelo RACI. Este é o ponto de verificação mais importante do conjunto: se esses instrumentos não usam os mesmos IDs, a cadeia de delegação se quebra (conferido na seção transversal). B também descreve corretamente o que o CCDM não substitui (avaliação de risco, competência individual, responsabilidade do PI).

**Exemplo simulado.** Coerente: dez tarefas, contagem "2 C1 / 6 C2 / 2 C3" confere com a matriz; status "With restrictions" marcado, de acordo com a restrição "first cases supervised"; revisão disparada por um desvio (PD-014-07, substituição de componente não escalada), o que ilustra bem o ciclo da tese. Datas consistentes (revisão 29/09, vigência 30/09, próxima revisão 15/12; v0.1 de 15/09).

**Problemas encontrados.**

- **Importante.** "S1 + S2" aparece em T03, T05 e T09, mas não existe em D. A combinação provavelmente quer dizer "S1 nos primeiros casos, depois S2"; precisa de uma regra escrita em D (ex.: "níveis em sequência: o primeiro até a condição X").
- **Importante.** A matriz liga cada tarefa só ao domínio CtQ. A tese diz que o grau vem dos fatores CtQ da investigação, e o SRR já trabalha com domínio + fator. Falta uma coluna "CtQ factor" (ou "SRR risk ID") para que o grau seja rastreável ao risco que o justifica.
- **Menor.** Em E, o exemplo cita "POT v0.2; SRR v0.3" como revisões dos registros do site. No SRR preenchido, o registro é "SRR-014 / r3". A notação "v0.x" para revisões de registro também se confunde com a versão do modelo (o próprio CCDM do exemplo é "CCDM-014 v0.2", igual à versão do template). Convém padronizar "r1, r2..." para revisões de registro em todo o conjunto.
- **Menor.** O exemplo não tem as tarefas de consentimento informado nem de log de triagem (CtQ3 e SIFSL), embora T01 cite "consent doubt". Como o consentimento é a tarefa delegada mais comum e um domínio sem outro controle além do PSEAR, vale incluí-la.
- **Menor.** Status no acervo: ao contrário da maioria, o CCDM não tem declaração de conclusão pelo autor (só "aceito no histórico recebido"). Vale confirmar se a v0.2 é mesmo a final.

**Pontos fortes.** Instrumento curto e bem delimitado; definições C e D claras e operacionais; fronteiras com RACI, DTRM, TRE, SRR e POT explícitas; exemplo que mostra a matriz sendo revista por um desvio real.

**Recomendações.** (1) Definir em D o uso combinado de níveis. (2) Acrescentar "CtQ factor / SRR ID" em F. (3) Acrescentar um quadro curto de histórico de alterações por linha (data, tarefa, mudança, motivo). (4) Padronizar a notação de revisão de registros. (5) Incluir consentimento no exemplo.

### B. MRL, Milestone Review Log (v1.0)

**Identificação.** Pilar Governança, Apêndice B. Oito páginas em duas partes. Parte 1 (plano): A finalidade, B padrão de decisão, C marcos usados (M0 a M7 e uma linha livre), D mudanças no plano, E aprovação, F índice de decisões. Parte 2 (uma cópia por revisão de marco): I identificação, II pacote de evidências, III suficiência (S-01 a S-08), IV decisão do PI com condições, V liberação de condições. Fase: usado em todas as fases (Fig. 4.2). Versão nova escolhida pelo autor em 31/10; a anterior ("blank_anterior") continua no acervo.

**O que a tese promete.** Tabela 4.3: decide se a investigação passa, passa com condições ou fica bloqueada num marco definido; entradas são os critérios do marco, as evidências e qualquer lacuna já registrada no POT, PIR ou SRR; compara critérios e evidências "e declara quais domínios CtQ, se algum, continuam afetados". Seção 4.2.1: o PI revê formalmente a investigação em quatro pontos (implementação do procedimento, pós-operatório imediato, aproximação da avaliação do desfecho, close-out). Seção 4.6.1: na preparação e no fecho, o PI confirma a condição de saída de cada fase numa revisão de marco. Fig. 4.4: carrega o CtQ1; resposta direta a DR1.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Decisão em três níveis | Cumpre | B e IV (Pass / Pass with conditions / Blocked) |
| Critérios definidos antes das evidências | Cumpre | C ("set it before the evidence exists"); plano aprovado antes do primeiro participante (E) |
| Uso de lacunas já registradas no POT, PIR e SRR | Cumpre | II cita PIR, CAPA, POT e SRR como fonte |
| Declarar quais domínios CtQ continuam afetados | **Ausente** | Nenhum campo de domínio em I a IV |
| Quatro pontos de revisão da seção 4.2.1 | Cumpre, com ampliação | M3, M4, M5 e M6; o instrumento acrescenta M0, M1, M2 e M7 como opções |
| Saída de fase na preparação e no fecho (4.6.1) | Cumpre | M0, M1, M6 e M7 |
| Fluxo de segurança contínuo | Cumpre | Nota em C e pergunta S-06 em III |

**Integração.** Lê CIP, SRR e plano do POT na Parte 1; na Parte 2 cita ICDL, SLCT, PFVR, FUCR, IQL, IMC, SART, CSST, PIR e CAPA. As condições têm "registro de destino", e o texto deixa claro que liberar uma condição do MRL não fecha o CAPA, o SART ou a autorização. É uma das melhores definições de fronteira do conjunto.

**Exemplo simulado.** O caso R04 (falha de kit de empréstimo e tarefas feitas antes da liberação) é bem construído: evidências com status, suficiência parcial, decisão com condições, cada condição com dono, evidência de liberação, prazo e consequência, e atualização em 15/11 com resultado parcial. Mas há incoerências:

- **Importante.** O marco M3 (primeiros 3 procedimentos por cirurgião, "antes do próximo procedimento afetado") nunca aparece no índice F antes de novembro. R02 (03/08) aponta "Next: M3", mas a decisão seguinte é R03 sobre M4 (14/08), que pressupõe pelo menos três casos operados. Ou seja, o exemplo mostra um marco obrigatório pulado. Ou se acrescenta um R para M3 entre R02 e R03, ou o próximo passo de R02 deve apontar para M4.
- **Menor.** M0 está marcado "Use: Yes", mas não tem decisão no índice. Se a viabilidade foi decidida antes da abertura do MRL (01/07), vale dizer isso numa linha.
- **Menor.** A revisão do SRR é citada como "SRR-014 / v3 at opening; v4 linked 7 Nov", enquanto o SRR preenchido é "SRR-014 / r3" com vigência em 31/10, e o CCDM cita "SRR v0.3" em 29/09. As três notações não batem entre si (ver seção transversal).

**Problemas encontrados.**

- **Importante.** Falta o campo "CtQ domains still affected" que a Tabela 4.3 descreve como o núcleo do "How it works". Sugestão: uma coluna "CtQ domain(s)" em II ou uma linha em IV ("Domains still affected and why").
- **Importante (texto da tese).** A seção 4.2.1 fala em quatro pontos; o instrumento oferece oito marcos opcionais. Não é contradição, mas o leitor pode estranhar. Basta uma frase na tese ("os quatro pontos são o mínimo; o MRL também cobre as saídas de fase da preparação e do fecho") ou uma marcação em C dos quatro obrigatórios.
- **Menor.** A Tabela 4.3 usa "not pass"; o instrumento usa "Blocked". Alinhar o termo.
- **Menor.** Oito páginas é o mais longo dos instrumentos de governança. Para o nível mínimo (DR12), a Parte 2 inteira para cada marco pode pesar; um formato curto para "Pass" sem ressalvas ajudaria.

**Pontos fortes.** Padrão de decisão muito claro (o que "Pass" não significa está escrito); a decisão vale para uma unidade (site, cirurgião, processo, coorte), o que respeita a sobreposição das fases da condução; condições com dono, evidência e consequência; separação explícita entre a decisão de marco e o fechamento dos registros de origem.

**Recomendações.** (1) Acrescentar "CtQ domains still affected". (2) Corrigir o índice do exemplo para mostrar a decisão de M3 dos primeiros casos. (3) Marcar em C quais marcos são o mínimo da tese. (4) Uniformizar "Blocked" e "not pass". (5) Considerar uma versão curta da Parte 2 para decisões sem condição.

### C. POT, PI Oversight Template (v1.1)

**Identificação.** Pilar Governança, Apêndice C. Seis páginas. Parte 1 (plano): A finalidade, B1 julgamentos reservados ao PI, B2 tarefas do CCDM retidas ou sob revisão ativa do PI, C escalonamento por evento, D ciclo de revisão e reuniões, E aprovação e revisão do plano. Parte 2 (uma cópia por revisão): I identificação, II fontes do ciclo e decisão por fonte, III conclusão. Fase: start-up (preparado) e uso em todas as fases da condução. Concluído pelo autor em 30/10, a partir da v0.9 (sem nível de implementação, B dividido em B1/B2).

**O que a tese promete.** Tabela 4.3: registrar a supervisão ativa do PI durante a investigação; ler, num ciclo definido, SRR, PIR, FUCR, IMC, SART e SCML; a cada ciclo, documentar decisão, ação e escalonamento. Seção 4.2.1: cinco mecanismos (envolvimento por risco, grau de criticidade, revisão de marco, escalonamento por evento, reuniões de supervisão); "cada reunião fecha um ciclo do POT"; o site define limiares e agenda antes do primeiro participante "e designa alguém para manter as reuniões". Fig. 4.4: carrega o controle de CtQ1 e CtQ10; resposta direta a DR1.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Fontes lidas no ciclo (SRR, PIR, FUCR, IMC, SART, SCML) | Cumpre e amplia | II lê também CSST, SLCT, CAPA, escalonamentos e correspondência do patrocinador |
| Decisão, ação e escalonamento por ciclo | Cumpre | Decisão por fonte em II (sem sinal / monitorar / ação encaminhada / escalado) e conclusão em III |
| Envolvimento por risco | Cumpre | B1 e B2 (Before / At decision / After) |
| Escalonamento por evento | Cumpre | C, com prazo de notificação e ação imediata |
| Reuniões de supervisão | Cumpre | D (huddle, revisão programada, revisão disparada por caso) |
| Alguém designado para manter as reuniões | Parcial | D lista participantes por papel, mas não nomeia quem convoca e registra |
| Revisão do envolvimento a cada ciclo (4.2.1) | Parcial | Não há pergunta em II ou III do tipo "B1/B2 continuam adequados?" |

**Integração.** Parte 1 lê CCDM e RACI; B2 copia as tarefas C1 e as revistas em S1, o que confere com o CCDM (T01 e T02 em C1; T03, T05 e T09 em "S1 + S2"). As ações vão para o registro dono (CAPA, MRL), e o POT não acompanha a ação até o fim, o que evita duplicação. Bom detalhe: a cláusula sobre o PI que também opera, com a decisão sobre a autorização dele atribuída a terceiro antes do primeiro caso.

**Exemplo simulado.** O ciclo de outubro está bem feito: dez fontes lidas, cada uma com interpretação e decisão; a fratura do caso 2 chegou ao PI antes do fechamento, como o plano prevê; a cobertura interina do radiologista virou risco no SRR. As datas da agenda conferem (06/10 e 03/11/2026 são primeiras terças-feiras). Mas o exemplo não conversa com os outros:

- **Importante.** Linha do tempo: o POT tem a revisão de start-up em 15/09 e "duas cirurgias em setembro" (casos 1 e 2). O MRL do mesmo site tem o start-up aprovado em 03/07, o M2 em 03/08 e o M4 (três primeiros casos no pós-operatório) em 14/08. Os dois exemplos descrevem histórias diferentes do mesmo estudo GLENOS-01.
- **Importante.** O POT leva itens para "MRL-014-M2 (first enrolled cases)" em outubro. No MRL, o M2 já passou em 03/08, e os IDs de revisão seguem outro padrão ("MRL-R01...").
- **Menor.** Formatos de ID que não batem com os outros exemplos: "CAPA-014-2026-003" (o MRL usa "CAPA-014-04" e o CAPA log usa "CAPA-014-01"); riscos "SRR-014-12" e "SRR-014-13" (o SRR preenchido numera "SRR-001" a "SRR-006"); "SRR-014 v0.3" (o SRR usa "r3").

**Problemas encontrados.**

- **Importante (defeito visível).** No PDF preenchido, o campo "Linked CCDM record ID / revision" aparece duas vezes ("CCDM-014 / v0.2" em duas linhas) no cabeçalho das páginas 1, 2 e 3. Conferido na renderização da página 1. Provavelmente um valor gravado duas vezes no HTML.
- **Menor.** C pede para "manter a mesma lista na coluna de escalonamento do CCDM", mas o gatilho 1 (cirurgia por cirurgião não liberado) não aparece nos gatilhos do CCDM. Ou se alinha o exemplo, ou a instrução passa a dizer que o CCDM lista os gatilhos por tarefa e o POT a lista completa.
- **Menor.** "Plan revision v0.2" repete a confusão entre revisão do registro e versão do modelo (POT v1.1).
- **Menor.** A Parte 2 não pergunta se a divisão B1/B2 continua adequada, que é a revisão de envolvimento a cada ciclo descrita em 4.2.1.

**Pontos fortes.** Instrumento central bem resolvido: plano curto, revisão com decisão por fonte, encaminhamento ao registro dono, decisão mais restritiva em III; os cinco mecanismos da tese estão presentes; o caso do PI que opera foi pensado.

**Recomendações.** (1) Corrigir a duplicação do campo CCDM no cabeçalho. (2) Acrescentar em III uma linha "B1/B2 still appropriate? Yes / Change (route to E)". (3) Nomear em D quem convoca e registra a revisão. (4) Harmonizar o exemplo com o MRL (mesma linha do tempo, mesmos IDs).

### D. RACI, Responsibility Assignment Matrix (v0.3)

**Identificação.** Pilar Governança, Apêndice D. Seis páginas: A finalidade, B códigos e regras de atribuição, C registro de funções e titulares, D matriz de tarefas, E dono de cada instrumento, F apoio externo, G revisão de cobertura, H aprovação, I log de mudanças de titular. Fase: start-up e uso contínuo. "Aceito no histórico recebido"; a v0.3 corrigida em 31/10 usa o nome oficial do SART.

**O que a tese promete.** Tabela 4.3: diz quem é R, A, C e I em cada atividade; mapeia titular, substituto, limite de autoridade e aceitação da responsabilidade; a saída é um mapa que mostra onde a cobertura está completa e onde não está. Seção 4.2.2: o site atribui seus cargos às **seis funções** da Tabela 4.1 (PI, coordenador, equipe do bloco, ligação com a radiologia, avaliador funcional, data QA), cada uma com titular e substituto nomeados (DR10). Seção 4.7: no nível mínimo (organização não hospitalar) o RACI faz o papel do CCDM, que só entra no nível acadêmico. Fig. 4.4: carrega CtQ1 e CtQ6; direto para DR10 e apoio a DR1.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| R, A, C, I por atividade | Cumpre | D, com regras em B (um A por tarefa; A/R obrigatório em C1) |
| Titular, substituto, limite de autoridade, aceitação | Cumpre | C (a assinatura vale como aceite e espécime de assinatura) |
| Mapa de cobertura completa ou incompleta | Cumpre | G, com decisão "Complete / with restrictions / Not complete" |
| Seis funções da Tabela 4.1 | **Diverge** | C exige sete: acrescenta "Operating surgeon" (P-02) |
| Substituto para cada função, revisor diferente de quem executou (4.7) | Cumpre | G pede revisão compensatória para quem acumula funções |
| Uso sem CCDM no nível mínimo (4.7) | **Ausente** | A, B e D pressupõem que o CCDM existe ("copy from the current CCDM") |

**Integração.** É o instrumento mais bem amarrado do grupo: as linhas T01 a T10 conferem com o CCDM (códigos e supervisão iguais), os Role IDs P-01 a P-07 vêm dos perfis do DTRM, cada R é conferido contra o TRE (e o SCR para tarefas cirúrgicas), e as lacunas vão para POT, SRR ou CAPA. A seção E dá dono, substituto e responsável para os 24 instrumentos, o que responde diretamente ao DR10.

**Exemplo simulado.** Coerente por dentro: A/R do PI nas duas tarefas C1; liberação condicional de T03 para o substituto cirúrgico, refletida em D ("Cond.") e na restrição de G; log de mudanças com cobertura interina do P-04 (06 a 17/10) que bate com a revisão do POT de outubro. Datas conferem com o CCDM (r1 15/09, r2 30/09, depois do PD-014-07).

**Problemas encontrados.**

- **Importante.** Sete funções no instrumento e seis na tese. A função "Operating surgeon" é razoável (é ela que recebe a SCR), mas a Tabela 4.1 e o texto de 4.2.2 e 4.7 dizem "seis funções". Ou a tese passa a falar em sete, ou o RACI explica que o cirurgião é uma função clínica fora das seis funções de qualidade.
- **Importante.** O cabeçalho usa "Site type (scalability model): Type A / B / C", termo que não existe na tese (os níveis são organização não hospitalar, hospital não acadêmico e organização acadêmica, com 12, 18 e 24 instrumentos). Além disso, o exemplo marca "Type B" e diz "All 24 instruments in use (Type B, full implementation)". Pela tese, os 24 correspondem ao nível acadêmico; o hospital não acadêmico tem 18. Trocar para os nomes da tese.
- **Importante.** No nível mínimo, a tese usa o RACI como proxy do CCDM, mas o RACI não diz o que fazer sem CCDM: de onde vêm o código C1 a C3 e o nível S0 a S3 de cada tarefa. Basta uma regra em A ou B ("se o site não usa o CCDM, atribua aqui o código e a supervisão de cada tarefa com as definições da seção B").
- **Menor.** Em E, para o IQL o dono e o substituto são o mesmo Role ID (P-04 / P-04), e para o ICDL também (P-03 / P-03). Pela regra escrita, isso quer dizer "o substituto da função", mas o leitor tende a ler como falta de substituto. Um asterisco ou a frase da regra perto da tabela evitaria a dúvida.
- **Menor.** Referência a "ISO 14155:2026 Clause 10.1" para a responsabilidade do PI: conferir o número da cláusula na edição de 2026.

**Pontos fortes.** Regras de atribuição explícitas (um A por tarefa, A/R em C1, conferência da liberação antes de inscrever um R); registro de titulares que serve de log de delegação e de espécime de assinatura; log de mudanças que dispensa nova revisão para trocas de pessoa; revisão de cobertura com decisão formal.

**Recomendações.** (1) Resolver seis versus sete funções (no instrumento ou na tese). (2) Trocar "Type A/B/C" pelos nomes de nível da tese e corrigir o exemplo. (3) Acrescentar a regra de uso sem CCDM. (4) Explicitar o significado de dono igual ao substituto em E.

### E. DTRM, Device and Study Training Requirements Matrix (v0.2)

**Identificação.** Pilar Governança, Apêndice E. Cinco páginas: A finalidade e fronteira, B códigos de exigência (TR, AS, CD, AW, NA), C perfis de função, D inventário de módulos, E e F mapeamento perfil x módulo, G checagem antes de emitir, H log de mudanças e retreino, I aprovação. Fase: start-up; revisto a cada mudança de CIP, IFU ou pacote. "Aceito no histórico recebido". Pela seção 4.7, só entra no nível acadêmico; nos outros níveis as regras do patrocinador fazem o papel dele.

**O que a tese promete.** Tabela 4.3: define o treino que um papel ou tarefa exige antes de ser atribuído; liga papel, atividade, treino exigido, pré-requisito, método de avaliação, evidência e intervalo de renovação; a saída é a regra que o TRE usa para conferir a evidência individual. Seção 4.2.3: cinco áreas de treino (protocolo e procedimento; dispositivo; documentação operatória e perioperatória; avaliação, com radiografia, ROM e PROM; notificação de segurança); a conclusão do treino é separada da liberação; retreino quando muda o trabalho (emenda ao protocolo, IFU revisada, nova iteração do dispositivo). Fig. 4.4: carrega CtQ6 e apoia CtQ4, CtQ5, CtQ8, CtQ9 e CtQ10; apoio a DR7 e DR10.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Papel, atividade e treino exigido | Cumpre | C, D, E e F |
| Pré-requisito | Cumpre | C (ex.: P-02 exige credenciamento no SCR) |
| Método de avaliação | Cumpre | D ("Assessment method (AS)") |
| Evidência exigida | Parcial | B diz que para TR basta a conclusão; não há coluna dizendo que evidência conta para cada módulo |
| Intervalo de renovação | Parcial | D dá gatilhos de retreino e "Annual" em dois módulos; nos demais não há intervalo, só gatilho |
| Cinco áreas de treino de 4.2.3 | Cumpre quase todas | Documentação operatória aparece dividida entre MOD-03, MOD-07 e MOD-08; não há módulo do próprio ICDL |
| Conclusão separada da liberação | Cumpre | A, B e I ("does not release any person") |
| Retreino por mudança | Cumpre | D (gatilhos) e H (log de impacto) |

**Integração.** Perfis P-01 a P-07 batem com os Role IDs do RACI, e cada perfil cita as tarefas do CCDM com código e supervisão iguais aos do CCDM. Alimenta o TRE e o RACI, como a tese descreve. A regra "avaliar só as tarefas alteradas" em H é um bom exemplo de proporcionalidade.

**Exemplo simulado.** Coerente por dentro: o refresher de substituição (MOD-08) entra depois do PD-014-07, e o P-02 passa a AS. As exigências CD (MOD-07 para P-01 e P-04; MOD-04 para P-07) declaram a condição, como G exige.

**Problemas encontrados.**

- **Menor.** O mesmo Role ID tem nomes diferentes em instrumentos diferentes: P-04 é "Radiographer" no DTRM e "Radiology liaison" no RACI e na Tabela 4.1; P-03 é "OR nurse / device custodian" no DTRM e "OR staff / device custodian" no RACI. Uniformizar com a Tabela 4.1.
- **Menor.** Não há módulo de consentimento informado. A tese não o lista entre as cinco áreas, mas a tarefa de consentimento existe no fluxo (o coordenador "coordinates consent logistics" no RACI) e o CtQ3 não tem outro controle de treino.
- **Menor.** Falta a coluna "evidência" da Tabela 4.3. Uma coluna curta em D ("Evidence accepted": certificado, lista de presença, registro de avaliação observada) fecha o ponto.
- **Menor (exemplo).** H registra "15 Sep 2026: CIP v4.2 issued", mas o MRL do mesmo site usa CIP v4.2 em 01/07/2026. É mais um sinal de que os exemplos seguem linhas do tempo diferentes.
- **Menor.** Notação de revisão: "DTRM-014-2026-02 / v0.2" mistura ID com ano e a versão do modelo.

**Pontos fortes.** Fronteira muito clara entre exigência (DTRM), competência e liberação individual (TRE), limites de tarefa (CCDM) e atribuição (RACI); códigos de exigência simples e úteis (o CD com condição explícita é bom); log de impacto de mudança que evita retreinar tudo.

**Recomendações.** (1) Acrescentar a coluna de evidência aceita por módulo. (2) Dar um intervalo de renovação ou "N/A, só por gatilho" para cada módulo. (3) Uniformizar os nomes dos perfis com a Tabela 4.1 e o RACI. (4) Considerar um módulo de consentimento e um de preenchimento do ICDL.

### F. TRE, Training Record Evaluation and Release (v0.4)

**Identificação.** Pilar Governança, Apêndice F. Cinco páginas, uma por pessoa: A finalidade, B qualificação e perfil de competência, C registro de treino (um módulo do DTRM por linha), D avaliação de competência, E registro de liberação por tarefa do CCDM, F manutenção da liberação, G checagem final, H aprovação. Fase: start-up e cada entrada de pessoa nova; reaberto por gatilho. "Aceito no histórico recebido".

**O que a tese promete.** Tabela 4.3: decide se uma pessoa está pronta para executar um papel ou tarefa sozinha, conferindo a evidência contra o DTRM, o CCDM e, quando cabe, o SCR; saída: liberado, liberação condicional ou não liberado. Seção 4.2.3: cada registro de treino identifica pessoa, área, data, treinador **e a versão do documento controlado usado**, para que, depois de uma IFU revista ou de uma emenda ao CIP, o site saiba quem foi treinado na versão antiga; conclusão separada da liberação; liberação explícita para tarefas críticas; retreino por emenda, IFU, nova iteração do dispositivo, mudança de fluxo, desvio ou achado de monitoria. Fig. 4.4: carrega CtQ6, apoia CtQ5, CtQ8 e CtQ9; apoio a DR3, DR7 e DR10.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Decisão em três níveis por tarefa | Cumpre | E (Released / Conditional / Not released, com escopo e restrições) |
| Conferência contra DTRM, CCDM e SCR | Cumpre | A e B (o SCR entra como linha de qualificação) |
| Conclusão separada da liberação | Cumpre | C (treino) e E (liberação) |
| Pessoa, área, data, treinador | Cumpre | C |
| Versão do documento controlado usado | **Parcial** | Não há coluna; no exemplo a versão aparece solta no campo "Training method" ("OAM v1.1", "EDC guide v2.4") e falta em MOD-01 |
| Gatilhos de retreino | Cumpre quase todos | F tem DTRM revisto, emenda ao CIP, SLCT, IMC, CAPA e revisão periódica; IFU e nova iteração do dispositivo entram só por "DTRM module revised" |

**Integração.** Excelente no exemplo: o perfil P-05 do DTRM pede MOD-01 (TR), MOD-05 (AS), MOD-06 (AW) e MOD-07 (TR), e o TRE registra exatamente esses quatro, com avaliação só onde o DTRM pede AS. O ID TRE-014-11, a data de liberação (30/09) e a tarefa T06 (C2, S2) batem com o RACI ("P-05 assigned after the TRE-014-11 release") e com o CCDM.

**Exemplo simulado.** Coerente e realista (critério de concordância de 5 graus com o avaliador líder, dupla checagem dos três primeiros participantes, revisão em seis meses).

**Problemas encontrados.**

- **Importante.** Falta a coluna "Controlled source / version" em C. A tese dá a essa informação uma função precisa (achar quem foi treinado na versão antiga depois de uma IFU nova ou de uma emenda), e hoje ela depende de o preenchedor lembrar de escrever a versão no campo de método. O DTRM já tem a versão de cada módulo em D; basta copiá-la para o TRE.
- **Menor.** Em F, acrescentar "IFU / device iteration change" como gatilho explícito, como na tese.
- **Menor.** "Record revision: v1", outra notação de revisão no conjunto (ver seção transversal).
- **Menor.** O revisor funcional que assina a liberação de uma fisioterapeuta é a cirurgiã sênior (Dr Lina Costa). Não é um erro, mas soa estranho; o líder de fisioterapia já é o avaliador, e o PI aprova.

**Pontos fortes.** O TRE não cria um catálogo próprio: lê o perfil e os módulos do DTRM, o que evita divergência; liberação por tarefa do CCDM, com escopo, supervisão, restrições e data de revisão; checagem final curta e objetiva.

**Recomendações.** (1) Coluna de fonte e versão em C. (2) Gatilho de IFU e dispositivo em F. (3) Padronizar a notação de revisão.

### G. SCR, Surgical Credentialing Record (v0.5)

**Identificação.** Pilar Governança, Apêndice G. Quatro páginas, um registro por cirurgião e procedimento: A finalidade, B elegibilidade profissional, C competência específica do procedimento, D escopo credenciado (D1) e controles temporários (D2), E decisão, F aprovação, G log de reavaliação. Fase: start-up, antes da liberação no TRE e do primeiro caso; reavaliação contínua. "Aceito no histórico recebido".

**O que a tese promete.** Tabela 4.3: decide se o cirurgião tem competência e escopo para o procedimento, com base em formação, experiência, privilégios, treino, competência técnica e condições de recredenciamento; saída em quatro categorias (credenciado, condicional, restrito, não credenciado). Seção 4.2.4: avaliar antes do primeiro caso até onde os critérios do patrocinador e a liberação no treino do dispositivo bastam; controles temporários (proctoring, cocirurgia, casos menos complexos); revisão pelo menos anual e depois de emenda, sinal de segurança, cluster de complicações ou deriva de desempenho; "cada reavaliação usa as mesmas quatro categorias". Fig. 4.4: carrega CtQ6, apoia CtQ1 e CtQ5; apoio a DR3.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Quatro categorias de decisão | Cumpre | E, com regras claras para condicional (temporário) e restrito (permanente até reavaliação) |
| Evidências de formação, privilégios, experiência, competência | Cumpre | B e C, cada item com critério do patrocinador, evidência, validade e resultado |
| Incerteza residual antes do primeiro caso | Cumpre | Campo próprio em E |
| Controles temporários | Cumpre | D2, com critério de término |
| Revisão anual e por gatilho | Cumpre | G (anual, emenda, dispositivo, SART, CSST, SLCT, privilégios) |
| Reavaliação nas mesmas quatro categorias | **Diverge** | G registra o efeito como "Confirmed / Restricted / Suspended / Restored", outro vocabulário |

**Integração.** Muito boa: a decisão entra como linha de qualificação no TRE (seção B), e o RACI só atribui a tarefa cirúrgica a quem tem SCR e TRE em dia; o término dos controles depende da revisão no SLCT do quinto caso; casos fora do escopo vão ao PI pelo POT. No exemplo, o registro SCR-014-03 e a reavaliação de 06/10 depois da fratura do caso 2 batem com a revisão do POT de outubro e com o RACI (substituto P-02 com liberação condicional em T03).

**Exemplo simulado.** Coerente e convincente: volume total adequado, mas volume recente baixo e nenhum uso do sistema GLENOS, o que leva a decisão "condicional" com proctoring nos cinco primeiros casos e restrição a casos sem aumento glenoidal.

**Problemas encontrados.**

- **Menor/Importante (coerência com a tese).** O log G usa "Confirmed / Restricted / Suspended / Restored". A tese diz que cada reavaliação usa as mesmas quatro categorias. "Suspended" não existe em E, e "Confirmed" não diz se o cirurgião continua condicional ou passa a credenciado. Sugestão: em G, registrar a nova categoria (as quatro de E) e, ao lado, o tipo de mudança.
- **Menor.** O exemplo mostra o substituto (P-02 backup) operando os primeiros casos do estudo enquanto o titular faz o proctoring. É plausível, mas vale uma frase no RACI ou no SCR para não parecer inversão de papéis.

**Pontos fortes.** É o instrumento de governança mais próximo do texto da tese; separação clara entre verificar privilégios (SCR) e conceder liberação no dispositivo (TRE); condição para o PI que também opera (avaliador externo); controles temporários com critério de término objetivo.

**Recomendações.** (1) Alinhar o vocabulário de G às quatro categorias. (2) Opcional: campo "SLCT review reference" na linha de término de cada controle D2.

### H. SRR, Site Risk Register (v1.0)

**Identificação.** Pilar Gestão de Risco, Apêndice H. Sete páginas: A finalidade e como o formulário funciona, B categorias de risco, C os 12 domínios CtQ, D guia de pontuação e regra de prioridade, E e F o registro em par (identificação e pontuação; dono, ação e status), G log de revisões, H riscos urgentes, I decisões assinadas, J certificação da revisão do registro inteiro. Fase: aberto antes do primeiro participante, mantido até o close-out; presente nos três níveis de implementação. Reconstruído e concluído pelo autor em 31/10.

**O que a tese promete.** Tabela 4.3: guarda os riscos prospectivos do próprio site e os controles de cada um; pontua, nomeia um dono e fixa o risco residual e o gatilho de revisão; saída: plano de risco e controle atualizado. Seção 4.3.1: aberto antes da primeira inclusão; para cada domínio CtQ, os fatores que a conduta do site pode afetar; cada risco ligado ao fator, com causa e consequência; pontuação por impacto, probabilidade e detectabilidade (lógica da ICH E8(R1)); dono tirado da estrutura de funções; risco com efeito fora do site vai ao patrocinador; revisão pelo PI a cada ciclo de supervisão. Seção 4.7: cobre os 12 domínios em qualquer nível. Fig. 4.4: apoia os 12 domínios; resposta direta a DR2, apoio a DR5.

**Aderência à tese.** É o instrumento mais aderente do conjunto.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Aberto antes do primeiro participante | Cumpre | A; no exemplo, aberto em 02/06 |
| Domínio, fator concreto e fonte | Cumpre | C ("a domain name is not a factor") e E |
| Causa e consequência | Cumpre | E ("Local vulnerability and possible consequence") |
| Controles existentes com evidência | Cumpre | E |
| Probabilidade, impacto e detectabilidade | Cumpre | D, com quatro dimensões de impacto e regra categórica sem média nem multiplicação |
| Risco residual | Cumpre | D ("rate with the controls already in place") |
| Dono e gatilho | Cumpre | F |
| Rota para o patrocinador | Cumpre | F e I |
| Revisão pelo PI no ciclo de supervisão | Cumpre | J liga a revisão ao POT; I reserva ao PI os riscos High e Critical |
| Dono "da estrutura de funções" | Parcial | F usa cargos livres ("Physio lead", "QA lead"), não os Role IDs do RACI |

**Integração.** Entradas declaradas de IMC, PIR, CSST, SLCT, SART e CAPA; saídas para IMP (controles a verificar), POT, MRL, CAPA, patrocinador e SART. As regras de I são ótimas ("a closed CAPA alone does not close a risk"; "Implemented is not Effective until a review in G shows the control works").

**Exemplo simulado.** É o mais rico e o mais realista do conjunto: dois controles falham no mesmo caso (SART-014-005) e a avaliação geral em J diz isso em linguagem simples. Mas tem erros internos e externos:

- **Importante (interno).** As decisões de I baixaram a prioridade do SRR-001 (31/08, "Data 3 to 2") e do SRR-002 (30/07, "Device 3 to 2"), e G registra os dois como "Moderate · Controlled". Na revisão r3 (31/10), porém, E ainda mostra Data 3 e Device 3 e marca "High" nos dois. O registro não reflete as próprias decisões.
- **Importante (interno).** I diz que "o PI decide os riscos High e Critical", mas a escalada do SRR-003 (High) em 28/10 é decidida por "R. Teixeira (backup PI)". O RACI do mesmo site diz que o PI não tem substituto para decisões C1. Ou o exemplo muda o decisor, ou a regra prevê o PI substituto.
- **Importante (externo).** IDs que colidem com outros instrumentos: TRE-014-09 é o "segundo fisioterapeuta" no SRR, mas no RACI é o Pedro Lopes (radiologia); TRE-014-12 é o treino do Sub-I no SRR, mas no RACI é o Jamie Park (fisioterapia); "CAPA-014-002 (reopened)" trata da dupla checagem de UDI, mas no CAPA log o CAPA-014-02 trata de imagens e foi fechado como eficaz (o reaberto é o CAPA-014-01).
- **Menor.** "Dr R. Teixeira / Sub-investigator" não existe no RACI (lá é Dr Paulo Teixeira, cirurgião substituto); "Radiology tech (P-09)" usa um Role ID que não existe (o RACI vai de P-01 a P-07).
- **Menor.** A linha do tempo (3 casos até 30/07) bate com o MRL, mas não com POT, CCDM e RACI, que põem o start-up em meados de setembro.

**Problemas de desenho.** Nenhum grave. Duas sugestões: (1) usar os Role IDs do RACI na coluna de dono; (2) deixar escrito em I que, ao baixar a prioridade, a pontuação de E também é atualizada (ou criar a coluna "rating after review" em G).

**Pontos fortes.** Fator concreto exigido, regra de pontuação categórica e explicável, separação entre status do risco e status da ação, entrada urgente que não espera o registro, decisões assinadas com regra explícita, certificação com avaliação geral em texto livre.

**Recomendações.** (1) Corrigir E do exemplo para refletir as decisões de I. (2) Corrigir o decisor do SRR-003 ou prever o PI substituto. (3) Alinhar IDs de TRE e CAPA com RACI e CAPA log. (4) Usar Role IDs para donos.

### I. SLCT, Surgeon Learning Curve Tracking Log (v0.4)

**Identificação.** Pilar Gestão de Risco, Apêndice I. Seis páginas, um log por cirurgião, família de procedimento e sistema: A finalidade e fronteira, B quadro de comparação e complexidade (fixado antes do primeiro caso), C casos 1 a 5, D revisão da coorte inicial, E registro de revisões programadas, F casos de continuação, G avaliação disparada, H ação e reavaliação, I lógica de disposição, J status e certificação. Fase: cirurgia, com revisões em pontos fixos. Inclusão confirmada pelo autor em 30/10; o preenchido foi criado para o acervo. Pela seção 4.7, entra a partir do hospital não acadêmico (no nível mínimo, a reavaliação do SCR e as substituições do ICDL fazem o papel dele).

**O que a tese promete.** Tabela 4.3: avaliar se o desempenho técnico do cirurgião está se estabilizando ou ainda varia; entradas: a sequência de casos, a complexidade e as métricas técnicas, desvios **e complicações** de cada caso; lê a sequência contra a complexidade, não contra um número fixo; saída: supervisão, retreino, restrição ou liberação continuada. Seção 4.3.2: antes do primeiro caso, definir níveis de complexidade, duração esperada e apoio inicial; comparar cada caso com casos anteriores do mesmo cirurgião no mesmo nível; revisar após os primeiros casos e em pontos fixos; sinais do CSST conferidos contra a sequência antes de atribuídos ao dispositivo ou ao operador; restrição volta ao SCR; padrão material vai ao SRR ou ao CAPA. Fig. 4.4: carrega CtQ5 e CtQ6; direto para DR3, apoio a DR6 e DR8.

**Aderência à tese.** Muito alta.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Base de comparação fixada antes do primeiro caso | Cumpre | B |
| Complexidade, duração, substituição, apoio por caso | Cumpre | C e F |
| Complicações por caso | **Parcial** | Não há coluna; só "early technical outcome" junto da documentação |
| Sem número fixo de casos | Cumpre | E ("No fixed-count proficiency claim") |
| Revisões após os primeiros casos e em pontos fixos | Cumpre | D e E |
| Gatilhos e checagem de sinais do CSST | Cumpre | G e nota de G |
| Dispositions e retorno ao SCR | Cumpre | I ("Adapt controls: update TRE, SCR or CCDM"; "Formal escalation: SRR / CAPA") |

**Integração.** Referências corretas a SCR-014-03, CCDM T03 e TRE-014-03, iguais às do RACI e do SCR. Uso de código de cirurgião com chave de identidade guardada pelo PI, boa prática de privacidade.

**Exemplo simulado.** Bem construído por dentro (gatilho G01 por duas trocas de tamanho, explicadas pela anatomia), mas contradiz outros instrumentos:

- **Importante.** O POT e o SCR registram uma fratura da grande tuberosidade no caso 2 do Dr Teixeira (SART-014-002), lida no SLCT. Aqui o caso 2 (01/10) diz "None observed" e "no early concern", e D conclui "no early technical pattern" sem citar a fratura. Ou o caso 2 ganha a complicação, ou POT e SCR mudam. A falta de uma coluna de complicação facilita esse tipo de omissão.
- **Menor.** O revisor cirúrgico assina como "Dr Luis Costa"; no resto do exemplo e no próprio log ("LC") é a Dr Lina Costa.
- **Menor.** IFU v3.1 e "GLENOS shoulder system v2" aqui; IFU v2.0 no SCR e no DTRM.
- **Menor.** D e E dizem que o SCR-014-03 (seção G) confirmou o fim dos controles temporários depois do caso 5, mas o log G do SCR só tem a entrada de 06/10.
- **Menor.** Datas: o POT conta dois casos em setembro; aqui o caso 2 é de 01/10.

**Problemas de desenho e forma.**

- **Importante.** Acrescentar a coluna "Complication / SART reference" em C e F, como a Tabela 4.3 descreve.
- **Menor.** Estilo diferente do resto do conjunto: título com travessão ("SLCT — ..."), rodapé "SIMULATED - FICTITIOUS DATA", caixas com "X" duplicado ("[x]X") e um inglês mais rebuscado ("context-sensitive signals close to the operative act"). Vale passar pelo mesmo padrão visual e de linguagem dos instrumentos de 31/10.

**Pontos fortes.** Tradução fiel da seção 4.3.2; regra de comparação dentro do mesmo nível de complexidade; aviso explícito para não atribuir um sinal ao cirurgião sem olhar complexidade, dispositivo, paciente e documentação; ação que não fecha só por ter sido iniciada.

**Recomendações.** (1) Coluna de complicação. (2) Corrigir o caso 2 e o nome do revisor no exemplo. (3) Alinhar versões de IFU e o log do SCR. (4) Uniformizar o estilo com os demais.

### J. SCML, Site Complication Monitoring Log (v0.8)

**Identificação.** Pilar Gestão de Risco, Apêndice J. Cinco páginas: A finalidade, B guia de registro e tabela de graus de Clavien-Dindo com exemplos do ombro, C índice de eventos e fontes, D perfil de vigilância (tipo, categoria, momento, grau, contexto de relação, DD, status da avaliação), E revisão local e encaminhamento, F acompanhamento do encaminhamento, G status do índice, H revisão e assinatura. Fase: fluxo de segurança (fases 3 a 5). A v0.8 (31/10) acrescenta o grau de Clavien-Dindo; a v0.7 (30/10) continua no acervo. Pela seção 4.7, entra a partir do hospital não acadêmico.

**O que a tese promete.** Tabela 4.3: dar ao site um índice único de todas as complicações sem duplicar o registro de caso; entradas: o caso do SART, o registro do ICDL, a ação tomada e o desfecho; uma entrada por complicação, referenciando esses registros; saída: o log que o CSST lê. Seção 4.3.3: registrar cada evento quando ocorre (no bloco ou depois); referência às fontes e à rota de notificação, sem repetir a narrativa; avaliação preliminar do que o evento pode ter a ver, depois confirmada ou substituída pela classificação final; grau de Clavien-Dindo. Fig. 4.4: carrega CtQ10, apoia CtQ4, CtQ5 e CtQ11; apoio a DR6 e DR8.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Uma entrada por evento, sem duplicar o caso | Cumpre | C, com a regra "one event keeps one Event ID, even when both the AE and DD pathways apply" |
| Ligação a SART, ICDL e imagem | Cumpre | C |
| Avaliação preliminar substituída pela final | Cumpre | D ("Pending / Preliminary / Final", copiado do SART) |
| Grau de Clavien-Dindo | Cumpre | B (tabela com exemplos) e D |
| Ação tomada e desfecho | Parcial | O encaminhamento está em E e F; o desfecho clínico do evento (resolvido, em curso, sequela) não tem campo |
| Base para o CSST (dias desde o procedimento, componente, cirurgião) | Cumpre | C |

**Integração.** Boa: o SCML só indexa; o caso fica no SART, os sinais no CSST, e E manda o grupo de eventos para CSST, SLCT ou POT. A regra "categories and DD flags are not additional events; follow the CSST counting rule" protege a contagem do CSST.

**Exemplo simulado.**

- **Importante.** O exemplo é de **outro estudo fictício**: "Northbridge Shoulder Feasibility Study / NB-Shoulder-01", site "Northbridge Orthopaedic Site / NB-014", com outras pessoas (Laura Gomez, Dr Sofia Chen) e outro dispositivo. Todos os outros instrumentos usam o GLENOS-01 no Riverside Orthopedic Center 014. Além de quebrar a continuidade (o POT de outubro fala em "SCML-014, 1 entry, SART-014-002"), o leitor do apêndice pode achar que são dois estudos. Refazer o exemplo no GLENOS-01, com os eventos que os outros instrumentos já citam (fratura do caso 2, SART-014-002; luxação com lote faltando, SART-014-005).
- **Menor.** A Dr Sofia Chen assina como revisora clínica e como PI aprovadora. A tese (4.7) pede que quem revisa seja diferente de quem executou; aqui a mesma pessoa revisa e aprova.
- O exemplo em si é coerente: dois eventos de luxação com o mesmo componente e o mesmo cirurgião vão ao CSST, ao SLCT e ao POT, sem concluir sinal antes da revisão.

**Problemas de desenho e forma.**

- **Menor.** Falta um campo de desfecho do evento (Table 4.3: "the outcome"). Pode ser uma coluna curta em D, copiada do SART ("Resolved / Ongoing / Sequelae / Death / Pending").
- **Menor.** Mesmo estilo do SLCT (travessão no título, rodapé "SIMULATED - FICTITIOUS DATA", "X" impresso ao lado das caixas). Uniformizar com os instrumentos de 31/10.

**Pontos fortes.** Fronteira muito clara (indexa, não avalia nem notifica); tabela de Clavien-Dindo com exemplos de ombro, útil para quem preenche; status do índice com prioridade explícita; um ID por evento mesmo com AE e DD.

**Recomendações.** (1) Refazer o exemplo no GLENOS-01. (2) Campo de desfecho. (3) Separar revisor e aprovador no exemplo. (4) Uniformizar o estilo.

### K. SART, Safety Assessment, Reporting and Tracking Template (v1.1)

**Identificação.** Pilar Gestão de Risco, Apêndice K. Seis páginas por caso: A finalidade e fronteira, B ciência, proteção imediata e mapa de fontes, C avaliação do PI ou do site (C1 via de evento adverso, C2 via de deficiência do dispositivo, C3 contexto e urgência, C4 quem avaliou), D notificação ao patrocinador, E seguimento e informação nova, F registros que recebem o caso, G fechamento da parte do site. Fase: fluxo de segurança. A v1.1 (31/10) acrescenta o grau de Clavien-Dindo; a v1.0 (30/10) continua no acervo. Presente nos três níveis.

**O que a tese promete.** Tabela 4.3: acompanhar uma ocorrência de segurança, deficiência ou informação nova da abertura ao fechamento; entradas: fatos, relação com o dispositivo e o procedimento, ações de proteção, comunicação e seguimento; manter classificação, causalidade e status de notificação atualizados; saída: um caso rastreável e a rota de notificação. Seção 4.3.3: o PI registra e categoriza cada AE e DD observada e notifica os graves ao patrocinador sem atraso injustificado; AE associado a DD segue as duas vias; avaliação preliminar substituída pela classificação final; grau de Clavien-Dindo. Fig. 4.4: carrega CtQ10, apoia CtQ4, CtQ5 e CtQ11; apoio a DR8.

**Aderência à tese.** Completa.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Abertura na ciência, sem esperar a classificação | Cumpre | A e B |
| As duas vias (AE e DD) | Cumpre | Regra em A; C1 e C2 |
| Gravidade separada da intensidade | Cumpre | C1 |
| Grau de Clavien-Dindo | Cumpre | C1 |
| Relação com dispositivo, comparador e procedimento exigido pelo CIP | Cumpre | C1 |
| Avaliação do site separada da determinação do patrocinador ou CEC | Cumpre | C4 |
| Prova de notificação e pontualidade (para o PIR) | Cumpre | D, com a origem do atraso |
| Ligações a SCML, desvio, CSST, POT, SRR ou CAPA, PIR, rota de DD | Cumpre | F |

**Integração.** É o nó do fluxo de segurança e está bem amarrado: D alimenta o indicador de pontualidade do PIR, C3 alimenta o contexto do SCML, F manda o caso para cada registro com o ID de quem recebe, e G deixa claro que o fechamento local não fecha o processo do patrocinador.

**Exemplo simulado.** É o melhor exemplo do conjunto: luxação no dia 18, revisão no mesmo dia, liner separado com anel de travamento fora de tolerância, notificação atrasada porque o PI estava de licença e o substituto não sabia que o caso era notificável, desvio e CAPA abertos, determinação do patrocinador (USADE) e quarentena do lote. A conta do atraso confere (prazo 31/10 08:05, envio 01/11 11:30: 27 h de atraso). Incoerências com outros instrumentos:

- **Importante.** Regra de notificação diferente no mesmo estudo: o SART cita "CIP v4.2 section 9.4: ... within 72 hours of awareness"; o SRR-004 diz "SAE reported to the sponsor within 24 h of site awareness, Source: CIP 11.3". Além disso, o SRR descreve o mesmo episódio como "SADE reported 27 h after awareness", quando pelo SART foram cerca de 75 h depois da ciência (27 h além do prazo).
- **Menor.** "Dr R. Teixeira, PI backup": o RACI diz que o PI não tem substituto para decisões C1 e o cirurgião se chama Dr Paulo Teixeira. Ou se cria a figura do Sub-I no RACI (com Role ID), ou o exemplo usa outro nome.
- **Menor.** O SRR diz que a segunda checagem de UDI foi pulada "no fim de semana, com uma enfermeira", mas o procedimento do participante 014-0005 foi em 09/10/2026, uma sexta-feira.
- **Menor.** IDs de procedimento: o SART usa ICDL-014-005 (09/10); o SLCT usa ICDL-014-C05 (08/10) para o quinto caso do cirurgião S03.
- **Menor.** Formato de CAPA "CAPA-014-2026-004" (igual ao POT, diferente do CAPA log).

**Problemas de desenho.** Nenhum relevante. Uma sugestão de realismo: 72 h para a notificação inicial de um SAE é incomum (muitos CIPs pedem 24 h ou "imediatamente"); como o prazo vem do CIP, o instrumento está certo, mas o exemplo ficaria mais convincente com 24 h, alinhado ao SRR.

**Pontos fortes.** Vocabulário da ISO 14155 e do MDR usado com precisão (SADE, ASADE, USADE, ameaça séria à saúde); "registre a prova da notificação, não o conteúdo do formulário"; linhas de seguimento que nunca se sobrescrevem; checklist de fechamento.

**Recomendações.** (1) Unificar a regra de notificação do CIP entre SART e SRR (prazo, seção e cálculo do atraso). (2) Resolver a figura do PI substituto no RACI. (3) Corrigir dia da semana e IDs de caso no exemplo.

### L. CSST, Complication Signal Surveillance Template (v2.0)

**Identificação.** Pilar Gestão de Risco, Apêndice L. Onze páginas por revisão (o mais longo do conjunto): A finalidade, B fontes e limitações, C1 casos e seguimento alcançado (denominadores), C2 complicações por momento do seguimento, C3 por grau de Clavien-Dindo, C4 contexto do procedimento, E comparação por cirurgião, componente e tipo de caso, D gatilhos (T1 a T11, exemplos com limite e fonte), F avaliação de cada sinal, G sinais anteriores, H rotas, I conclusão. Fase: fluxo de segurança, revisão programada e disparada. Reconstruído e concluído em 31/10; renumerado depois da revisão de Clavien-Dindo. Pela seção 4.7, entra a partir do hospital não acadêmico (no nível mínimo, revisão junto com a supervisão).

**O que a tese promete.** Tabela 4.3: decidir se um padrão de complicações, e não um caso isolado, exige resposta; agregar contra numerador, denominador e estratificação e ler a tendência; saída: manter vigilância, investigar, escalar ou fechar o sinal. Seção 4.3.3: agenda própria fixada no start-up e revisão extra depois de evento grave ou cluster; contagem por categoria, distribuição por componente e cirurgião, cada contagem lida contra o número de procedimentos; graus I-II e IIIa-V separados; sinal quando uma taxa passa de um limite fixado antes ou sobe muito; categoria nova; concentração num cirurgião; sinal do cirurgião vai ao SLCT, do dispositivo vai ao patrocinador pela rota de deficiência, de processo local vai ao SRR ou CAPA. Fig. 4.4: carrega CtQ10, apoia CtQ4, CtQ5 e CtQ6; direto para DR8.

**Aderência à tese.** Completa; é a tradução mais literal do texto.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Denominadores | Cumpre | C1 (procedimentos, participantes que chegaram a cada momento) |
| Por categoria, componente, cirurgião | Cumpre | C2, E1, E2, E3 |
| I-II separado de IIIa-V | Cumpre | C3 e colunas de E |
| Limites fixados antes, alta, categoria nova, cirurgião | Cumpre | D (T1, T3, T4, T5), com limite e fonte por gatilho |
| Rotas por tipo de causa | Cumpre | H (SLCT, rota de DD do patrocinador, SART, SRR, CAPA, POT, PIR/IMC) |
| Disposição da Tabela 4.3 | Cumpre com outros termos | F e I usam "No material pattern / Closer surveillance / Sent on / Inconclusive"; "close the signal" fica em G |

**Integração.** Lê SCML, ICDL, PFVR, SLCT, SART e o CSST anterior; B obriga a declarar a limitação de cada fonte. H registra só o envio, e a ação é seguida no registro que recebe.

**Exemplo simulado.** O raciocínio é exemplar (três gatilhos de instabilidade nos mesmos poucos casos, sem conseguir separar dispositivo, técnica e cirurgião novo, e por isso cada rota foi acionada). Mas há incoerências fortes:

- **Importante (externo).** E1 diz que S-01 é "PI; experienced" e operou 3 casos. O POT do mesmo estudo diz "the PI does not operate in GLENOS-01".
- **Importante (externo).** O CSST conta 8 procedimentos no site até 31/10, com S-03 em 2 casos ("all surgeons have 3 cases or fewer"). O SLCT registra 10 casos do cirurgião S03 entre 29/09 e 26/10.
- **Importante (interno).** O mesmo caso (luxação com separação do liner, ICDL-014-005) aparece como dois eventos com dois IDs (SCML-014-07 e -08): uma "dislocation" e uma "component disassociation", e o C3 conta dois IIIb. Isso contraria a regra do SCML ("one event keeps one Event ID, even when both the AE and DD pathways apply") e a do próprio C3 (deficiência não é graduada como complicação). O "Overview" e o T11 tratam como um só participante com IIIb. O correto seria um evento IIIb (luxação) com DD associada, contada à parte na linha de deficiências.
- **Menor.** H diz "SRR-002 reopened"; no SRR de 31/10 o SRR-002 está "Controlled / Effective".
- **Menor.** Os limites dos gatilhos vêm de uma "site rule, 20 Aug 2026 (POT)", data anterior ao plano do POT (v0.1 de 15/09, v0.2 de 30/09). Mais um efeito das linhas do tempo diferentes.
- **Menor.** "Weekend list" outra vez para um caso de sexta-feira; código "S-03" aqui e "S03" no SLCT.

**Problemas de desenho.**

- **Menor/Importante.** As colunas de momento (intraoperatório, antes da alta, primeira consulta, 6 semanas, 3, 6, 12, 24 meses) não têm intervalo definido. A luxação do dia 18 foi posta em "6 weeks"; outro preenchedor poria em "first postop visit". Definir faixas em dias (ou "momento do seguimento em que o evento foi detectado") é essencial para a comparação entre revisões.
- **Menor.** Onze páginas por revisão pesa para um site pequeno. Uma versão curta (C1, C3, D e H) para revisões sem gatilho ajudaria o DR12.

**Pontos fortes.** Denominador explícito em cada célula "(n / N) %"; gatilhos como exemplos com limite e fonte a fixar antes da primeira inclusão; o aviso de que concentração "é uma pergunta a testar, não uma conclusão"; critério de efetividade da resposta escrito no momento do sinal e conferido em G.

**Recomendações.** (1) Corrigir o exemplo: PI que não opera, contagem de casos compatível com o SLCT, um evento por caso. (2) Definir as faixas de tempo das colunas. (3) Alinhar os termos de disposição com a Tabela 4.3. (4) Considerar uma forma curta para revisões rotineiras.

### M. IMP, Internal Monitoring Plan (v1.0)

**Identificação.** Pilar Controles Operacionais, Apêndice M. Nove páginas: A finalidade, B fronteira do plano, C checagens no escopo (as 12 da tese mais duas linhas livres), D agenda, revisor e amostra, E critérios (execução, evidência, efetividade), F gatilhos de revisão antecipada, G destino de cada resultado, H prontidão, I mudanças no plano. Fase: aprovado antes da primeira inclusão, revisto por mudança. Construído do zero e concluído pelo autor em 31/10. Pela seção 4.7, entra a partir do hospital não acadêmico (no nível mínimo, o patrocinador ou o próprio IMC fazem o papel).

**O que a tese promete.** Tabela 4.3: definir como o site se monitora; entradas: as doze checagens, os riscos do site que cada uma cobre e os registros que cada uma lê; fixar momento, revisor, amostra, critérios e gatilhos de revisão antecipada; saída: o plano que o IMC executa. Seção 4.4.1: as doze checagens nomeadas; frequência, amostra, revisor e gatilho definidos antes da inclusão; revisor diferente de quem fez o trabalho (ou colega treinado, ou sob supervisão documentada do PI num time pequeno); revisão por período ou por gatilho, com todas ou parte das checagens. Fig. 4.4: não carrega controle de domínio (só apoio a CtQ4, CtQ5, CtQ9, CtQ10); direto para DR4, apoio a DR5.

**Aderência à tese.** Completa.

| Elemento prometido | Situação | Onde |
|---|---|---|
| As doze checagens da tese | Cumpre | C, 1 a 12, com os mesmos nomes de 4.4.1 |
| Riscos do SRR cobertos por cada checagem | Cumpre | C ("an SRR control with no check here is a gap to raise") |
| Registros lidos | Cumpre | C e E |
| Momento, revisor, amostra, expansão | Cumpre | D, com regra de população pequena revista por inteiro |
| Critérios | Cumpre | E, com as três perguntas que o IMC aplica |
| Gatilhos de revisão antecipada | Cumpre | F |
| Revisor independente | Cumpre | D ("does not review work they did"); a alternativa de supervisão documentada pelo PI em time pequeno não está escrita |
| Regras fixadas antes dos resultados | Cumpre | A e I ("a result already seen is never the reason to loosen a rule") |

**Integração.** Lê SRR, delegação e treino, CIP e manuais; G liga cada resultado do IMC a um destino (registro dono, CAPA, POT, SART, SRR). A coluna "SRR risk IDs covered" é o elo previsto pela tese entre o registro de risco e a verificação.

**Exemplo simulado.** O raciocínio é bom (checagem 11 adiada com motivo, quem concordou e condição de inclusão; checagem 13 acrescentada depois do caso do explante; CH-04 corrige um revisor que revisava as próprias entradas). Mas o exemplo não conversa com os outros instrumentos:

- **Importante.** Role IDs incompatíveis com o RACI: "Research nurse (P-04)" (no RACI, P-04 é a ligação com a radiologia), "Sub-I (P-02)" (P-02 é o cirurgião), "OR nurse lead (P-08)" e "Radiology research tech (P-09)" (não existem; o RACI vai de P-01 a P-07); "TRE-014-11 for P-09" (o TRE-014-11 é da avaliadora funcional).
- **Importante.** IDs de risco "R-01" a "R-19" e "SRR R-17", quando o SRR numera "SRR-001" a "SRR-006"; "SRR-014 v3" e "delegation log rev. 7", quando o SRR é r3 e o RACI é r2.
- **Menor.** "IMC-014-01 held 30 Sep 2026 after inclusion 3"; o SRR cita o IMC-014-01 em 30/07 com três casos já operados.
- **Importante (regra de tempo da tese).** O IMP-014 v1.0 foi aprovado em 12/08/2026, mas o SIFSL registra o primeiro participante incluído em 24/06/2026. O instrumento diz "written and approved before the first participant is included", e a tese faz disso uma das quatro regras de tempo (Gap 4). O exemplo mostra exatamente o que a regra proíbe.
- **Menor.** "CAPA-014-003", um quarto formato de ID de CAPA no conjunto.

**Problemas de desenho e forma.**

- **Menor.** No fim da página 1, a faixa "First review · due after the first 3" ficou incompleta (falta a unidade, provavelmente "inclusions") e repete o campo de H.
- **Menor.** A tese aceita, em time pequeno, a revisão por colega treinado ou sob supervisão documentada do PI; D só diz que o revisor não revisa o próprio trabalho. Uma frase com a alternativa ajuda o nível mínimo.
- **Menor.** "IMP v1.0" (modelo) e "Version v1.1" (plano do site) lado a lado, outra vez a confusão de notação.

**Pontos fortes.** Amostragem explícita com regra de expansão; critérios escritos "para que dois revisores cheguem à mesma resposta"; separação execução, evidência e efetividade; a regra contra afrouxar uma regra depois de ver o resultado.

**Recomendações.** (1) Alinhar Role IDs, IDs de risco e de revisão com RACI e SRR. (2) Completar a faixa da página 1. (3) Escrever a alternativa de revisão para time pequeno.

### N. IMC, Internal Monitoring Checklist (v1.5)

**Identificação.** Pilar Controles Operacionais, Apêndice N. Sete páginas por revisão: A finalidade, B guia de classificação (execução, evidência, efetividade) e combinações, C o que cada checagem procura, D escopo e amostra, E revisão de cada checagem, F sinais entre checagens, G log de ações, H resultado, I checagem de efetividade das ações, J certificação do revisor. Fase: condução e close-out, na agenda do IMP. Concluído pelo autor em 31/10, com as mesmas doze checagens do IMP v1.0. Presente nos três níveis (no nível mínimo, sem o IMP, é ele que fixa a revisão).

**O que a tese promete.** Tabela 4.3: executar a revisão periódica que o IMP define, incluindo a autoinspeção programada do site; avaliar execução, evidência e efetividade checagem por checagem; saída: achados, ações, dono, prazo e verificação de cada uma. Seção 4.4.1: registrar se o controle foi feito e se o registro confirma, depois se funcionou; achado negativo ou incerto leva a ação ou registro ligado, seguida de checagem da efetividade da correção; achados que exigem correção vão para o CAPA. Fig. 4.4: apoia vários domínios sem carregar controle; direto para DR4 e DR5.

**Aderência à tese.** Completa.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Três dimensões avaliadas em separado | Cumpre | B e E |
| Achado ou ação para todo resultado negativo ou incerto | Cumpre | B ("always needs a finding, limitation or action") e J |
| Dono, prazo e verificação | Cumpre | G e I ("closed only when later evidence shows it worked") |
| Autoinspeção programada | Cumpre | Tipo de revisão e agenda do IMP |
| Envio ao CAPA | Cumpre | F e G |
| Revisor independente | Cumpre | J ("I did not do the work I reviewed", com exceção registrada no POT) |

**Integração.** Cita a versão do IMP usada e não muda regra depois de ver o resultado; manda sinais para POT, SRR, CAPA, PIR e CSST; o guia C é geral e o IMP E prevalece. O desenho é coerente com o IMP.

**Exemplo simulado.** Achados realistas (tarefas feitas antes da liberação, kit sem liners de prova, erros de transcrição do Constant). Problemas:

- **Importante.** O revisor é "Dr Lena Ortiz / Sub-investigator (P-02)". Ela não existe no RACI, P-02 é o cirurgião, e o SRR e o SART chamam o Sub-I de "Dr R. Teixeira". O conjunto tem dois Sub-Is diferentes e nenhum no RACI.
- **Importante.** "S-03 ... before release on 6 Oct (TRE-014-11)". S-03 é o código de cirurgião do SLCT (Teixeira, TRE-014-03, liberação condicional desde 29/09 no RACI), e o TRE-014-11 é da avaliadora funcional. Não fica claro quem é "S-03" nem qual liberação faltava.
- **Menor.** O resultado "Not effective" das checagens 2 e 5 foi enviado ao POT e ao SRR, mas o IMP do mesmo site (seção G) manda "Not effective" para o CAPA log. O próprio exemplo contraria o plano que diz seguir.
- **Menor.** D trata a checagem 13 (explantes) como existente ("check stays in the IMP"), mas ela só entrou no IMP v1.1 em 04/11, depois desta revisão de 21/10 feita com o IMP v1.0.
- **Menor.** "Segunda revisão trimestral" em 21/10, três semanas depois da primeira (IMC-014-01 em 30/09, segundo o IMP); e o SRR cita o IMC-014-01 em 30/07.

**Problemas de desenho.** Nenhum relevante. B e C juntos ocupam duas páginas de guia que se repetem em cada cópia; num site pequeno, separar o guia (uma vez) da folha de revisão economiza papel sem perder nada.

**Pontos fortes.** Regra de que um registro de ausência nunca prova execução; combinações que mudam a resposta (feito e registrado, mas não efetivo); checagem de efetividade das ações da revisão anterior; certificação de independência.

**Recomendações.** (1) Pôr o Sub-I no RACI com Role ID próprio e usar o mesmo nome em IMC, SRR e SART. (2) Corrigir "S-03" e o TRE citado. (3) Seguir no exemplo a regra G do IMP. (4) Tirar a checagem 13 desta revisão. (5) Considerar separar o guia da folha.

### O. SIRR, Site Imaging Readiness Record (v0.6)

**Identificação.** Pilar Controles Operacionais, Apêndice O. Cinco páginas: A finalidade, B o que o site verifica, C resposta local a cada categoria de imagem, D requisitos do charter e implementação local (IDs fixos IMG-01 a IMG-08), E equipamento, transferência e arquivo, F pessoas e fronteira da revisão, G caminho de cada conjunto de imagens, H lacunas e ações, I conclusão do site, J histórico, K atestação e referências do patrocinador. Fase: viabilidade e start-up; reaberto por mudança. Concluído em 31/10. Pela seção 4.7, só no nível acadêmico (nos outros, o charter do patrocinador faz o papel).

**O que a tese promete.** Tabela 4.3: autoavaliação de que o arranjo local de imagem atende ao charter do patrocinador; mapear cada requisito contra a capacidade local e registrar a lacuna; saída: decisão de prontidão antes de submeter ao patrocinador ou à CRO. Seção 4.4.2: avaliação antes da ativação, que continua decisão do patrocinador; pessoas qualificadas e treinadas; **concordância entre avaliadores testada antes do primeiro participante quando a medida depende do avaliador**; manutenção e calibração; revisor local, critérios e tratamento de imagem não conforme definidos antes da primeira imagem; agendamento num momento em que a posição seja reprodutível. Fig. 4.4: carrega CtQ9, apoia CtQ1 e CtQ8; direto para DR7.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Mapeamento requisito por requisito com lacuna | Cumpre | D, com ID estável e regra "nunca reescrever o charter" |
| Decisão de prontidão; ativação pelo patrocinador | Cumpre | I e K |
| Pessoas qualificadas e treinadas | Cumpre | F (cita delegação e TRE, sem autorizar ninguém) |
| Manutenção e calibração | Cumpre | E |
| Revisor local, critérios, imagem não conforme | Cumpre | C e G |
| Concordância entre avaliadores antes do primeiro participante | **Ausente** | Nenhum campo; também não está no IQL nem no TRE do exemplo |
| Momento com posição reprodutível | Parcial | D tem janela e posicionamento, mas não pergunta se a posição é viável naquele momento (o problema do dia 1 com tipoia só aparece depois, no SRR-005) |

**Integração.** Os IDs IMG-xx são feitos para serem citados por IQL, PFVR e IMC; C define a resposta e o IQL a aplica. A fronteira com a leitura central está clara.

**Exemplo simulado.** Coerente por dentro (transfer test que falha com CT acima de 500 cortes e passa na segunda vez; pergunta ao patrocinador sobre a incidência de Velpeau; conclusão "pronto com observação", divulgada na carta de submissão). Datas compatíveis com o MRL e o SRR (ativação em 16/06), e não com POT, CCDM e RACI (start-up em setembro). Incoerências de pessoas e IDs:

- **Importante.** Elena Martin ("P-09") e Dr Helen Meyer não estão no RACI, onde a função P-04 é da Helena Duarte, com Pedro Lopes de substituto. "TRE-014-07" e "TRE-014-08" pertencem, no RACI, ao Tomás Ferreira (data QA) e à Helena Duarte. "Delegation log rev. 5" não bate com o RACI r2.
- **Menor.** O texto do próprio instrumento chama o IQL de "Image Quality Log" (seção A); o nome oficial é "Imaging Quality Log".

**Problemas de desenho.**

- **Importante.** Falta o teste de concordância entre avaliadores, que a tese coloca antes do primeiro participante. Pode ser uma linha em F ("Inter-assessor agreement test: method, result, date") para as medidas que dependem do avaliador.
- **Menor.** Acrescentar em D uma coluna ou pergunta "posição reprodutível viável neste momento?" para cada requisito pós-operatório.

**Pontos fortes.** Instrumento enxuto e bem focado; separação entre autoavaliação do site e ativação pelo patrocinador; lacuna que bloqueia a submissão até ser fechada com evidência; histórico de reavaliações com gatilhos.

**Recomendações.** (1) Linha de concordância entre avaliadores. (2) Pergunta de viabilidade da posição. (3) Corrigir o nome do IQL. (4) Alinhar pessoas e IDs do exemplo com o RACI.

### P. IQL, Imaging Quality Log (v0.6)

**Identificação.** Pilar Controles Operacionais, Apêndice P. Quatro páginas no modelo em branco (cinco no preenchido, com duas folhas de log): A finalidade, B guia de classificação, C log de conjuntos de imagem (uma linha por conjunto, ligada a PSEAR, ICDL ou PFVR), D resumo do período e encaminhamento, E resolução de cada conjunto com problema, F conclusão do período, G revisão e assinatura. Fase: enrollment, cirurgia e seguimento. A v0.6 foi revista a partir da v0.5 e concluída em 31/10; a v0.5 continua no acervo. Presente nos três níveis.

**O que a tese promete.** Tabela 4.3: decidir se cada imagem ou exame exigido foi adquirido, está completo e pode ser usado; conferir janela, aceitabilidade técnica, completude e rastreabilidade; saída: decisão de qualidade e, quando preciso, rota para correção, nova aquisição ou escalonamento. Seção 4.4.2: cada conjunto registrado na aquisição com momento, qualidade técnica e referência de recuperação; o conjunto insuficiente leva a repetição ou segunda revisão enquanto ainda dá tempo; horário que não permite posição reprodutível é levado ao patrocinador. Fig. 4.4: carrega CtQ9, apoia CtQ8 e CtQ11; direto para DR6 e DR7.

**Aderência à tese.** Completa.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Janela, completude, qualidade técnica, rastreabilidade | Cumpre | C, avaliadas em separado |
| Decisão de uso local | Cumpre | C ("Usable / Limited use / Pending / Not usable"), com aviso de que aceite local não é aceite central |
| Repetição ou segunda revisão | Cumpre | E e regra de "Related set" (o original fica como foi registrado) |
| Horário sem posição reprodutível levado ao patrocinador | Cumpre | Linha própria em D |
| Contagens para FUCR e PIR | Cumpre | D |

**Integração.** Ligações corretas com PSEAR, ICDL, PFVR e SART; o caso do SART-014-005 aparece aqui (conjunto 02 é a única imagem pós-operatória antes da luxação) e no SRR-005 com o mesmo ID (IQL-014-10, R01). Falta, porém, a ligação com o SIRR:

- **Importante.** O SIRR diz que "o IQL, o PFVR e o IMC citam o SIRR ID e o requirement ID". O log C do IQL não tem coluna para o requisito (IMG-01 a IMG-08). Sem ela, a conferência "este conjunto atende a qual requisito do charter" depende de memória.

**Exemplo simulado.** Rico e coerente por dentro (ausência da incidência axilar por dor e repetição dentro da janela; projeção errada de um técnico novo; dia 52 fora da janela, que vira desvio e chega ao FUCR pelo PFVR). Incoerências com outros instrumentos:

- **Importante.** Pessoas: "Dr Lena Ortiz / Radiologist" é a revisora aqui, mas é "Sub-investigator (P-02)" no IMC; o SIRR tem outra radiologista (Dr Helen Meyer). "Tom Reyes / Radiology research tech (P-09)" aqui, "Elena Martin (P-09)" no SIRR; nenhum dos dois está no RACI.
- **Menor.** Janela de triagem "XR 4 views + CT within 60 d pre-op"; o SIRR fixa três incidências em até 30 dias e TC em até 90 dias.
- **Menor.** Formatos de ID de visita diferentes: "PFVR-014-0003-W6" aqui, "PFVR-014-014 to -024" no IMC.

**Problemas de forma.**

- **Menor (defeito visível).** As duas folhas de log do preenchido saem com o rodapé "Page 2 of 4", e a conclusão sai como "Page 4 of 4", num arquivo de cinco páginas.
- **Menor.** Estilo diferente do resto (travessão no título "IQL — Imaging Quality Log", títulos de seção em Title Case).

**Pontos fortes.** O "propósito" de cada conjunto (elegibilidade, checagem pós-operatória, seguimento) evita julgar uma imagem fora do uso pretendido; a regra de nunca reescrever o original e ligar a repetição; o resumo do período por aspecto, com contagem de conjuntos afetados sobre N.

**Recomendações.** (1) Coluna "SIRR requirement ID" em C. (2) Corrigir a paginação das folhas de continuação. (3) Alinhar pessoas e janelas com SIRR e RACI. (4) Uniformizar o estilo.

### Q. PSEAR, Participant Screening and Eligibility Assessment Record (v0.94)

**Identificação.** Pilar Controles Operacionais, Apêndice Q. Sete páginas por candidato: A finalidade, B portões antes da triagem (CIP, consentimento, delegação, entrada no SIFSL), C atividades de triagem, D achados clínicos e funcionais, E1 imagem e exames, E2 o que as imagens significam para a elegibilidade, F indicação e procedimento planejado, G cada critério contra sua evidência, H pendências e exceções, I decisão, J inclusão e passagem, K assinaturas. Fase: enrollment, no momento clínico. Concluído em 31/10 (arquitetura A a K mantida; H antes de I). Presente nos três níveis.

**O que a tese promete.** Tabela 4.3: decidir a elegibilidade de um candidato, conferindo a evidência contra cada critério e mandando a incerteza não resolvida para esclarecimento; saída: decisão, fontes e passagem. Seção 4.4.3: critério a critério contra o CIP vigente, com a fonte e a data em que a evidência ficou disponível; consentimento antes de qualquer avaliação que o exija; decisão registrada antes da inclusão; **critérios que dependem de interpretação de imagem ou de várias fontes recebem uma segunda revisão independente**; divergência vai ao PI e a inclusão espera; o investigador assina. Fig. 4.4: carrega CtQ2, CtQ3 e CtQ11; direto para DR7, apoio a DR8.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Critério a critério, com fonte e data | Cumpre | G |
| Consentimento antes da avaliação | Cumpre | B, com hora do consentimento e da primeira atividade |
| Decisão antes da inclusão | Cumpre | J (horários de decisão e de inclusão) |
| Segunda revisão independente para imagem ou várias fontes | **Parcial** | G diz "a second reviewer only where the CIP or site pathway requires it", o que enfraquece a regra da tese |
| Divergência ao PI, inclusão espera | Cumpre | H e regra "no participant is eligible while an item in H is open" |
| Assinatura do investigador | Cumpre | K |

**Integração.** Liga-se ao SIFSL (linha e código do candidato), ao IQL (imagens) e ao ICDL (próximo registro aberto); a chave de identificação fica separada.

**Exemplo simulado.** Muito bom como caso clínico (divergência B2 versus B3 resolvida pelo PI; histórico de infecção completado por carta do médico de família). Problemas:

- **Importante (regra da tese).** A exclusão 2 (infecção) depende de várias fontes (C-7, C-8, E1-3) e não tem segunda revisão. Pela tese, deveria ter.
- **Importante (externo).** O participante é "014-007" aqui e "014-0007" no IQL. Pelo PSEAR, a triagem foi em agosto (TC e raio X em 14/08), a inclusão em 21/08 e a cirurgia em 02/10; no IQL, o conjunto de triagem do 014-0007 é de 14/10, depois da cirurgia.
- **Importante (externo).** O PSEAR cita as imagens como "IQL-014-012" e "IQL-014-013", como se cada imagem fosse um registro do IQL. No IQL v0.6, o registro é por período ("IQL-014-10") e cada imagem é um "Set ID" (01 a 10). Os dois instrumentos usam esquemas de ID diferentes para a mesma coisa.
- **Menor.** A seção A chama o IQL de "Image Quality Log".
- **Menor.** "Delegation log rev. 6" (o RACI é r2); "ICDL-014-007" em 02/10, enquanto o SLCT tem o caso de 02/10 como ICDL-014-C03.

**Pontos fortes.** O melhor desenho de "portão" do conjunto: B (antes da triagem), H (nada elegível com item aberto) e I (cada portão com o que o confirma); E2 separa achado de imagem e interpretação para elegibilidade; J documenta a sequência decisão, inclusão e próximo registro.

**Recomendações.** (1) Tornar a segunda revisão obrigatória para critérios de imagem ou multifonte, como diz a tese (o CIP pode acrescentar outros). (2) Definir um único esquema de ID para referenciar imagens do IQL (registro + Set ID). (3) Corrigir datas e códigos de participante no exemplo.

### R. SIFSL, Subject Identification and Failure Screening Log (v0.5)

**Identificação.** Pilar Controles Operacionais, Apêndice R. Cinco páginas: A finalidade, B status e categorias de não inclusão, C registro de candidatos (uma linha por pessoa codificada, em várias folhas), D reconciliação no corte, E contagens para o PIR, F revisão e arquivo. Fase: enrollment. Concluído em 31/10. Pela seção 4.7, só no nível acadêmico.

**O que a tese promete.** Tabela 4.3: reconciliação administrativa de todo candidato triado, qualquer que seja o desfecho; registra o resultado e o motivo e agrega o padrão; saída: contagens reconciliadas e uma visão de onde e por que a triagem falha. Seção 4.4.3: todos sob código, com a chave de identidade guardada à parte (ISO 14155:2026 exige o log dos incluídos e permite incluir os pré-triados); reconciliação com os registros de elegibilidade a cada revisão; motivos de não inclusão alimentam o indicador de qualidade da inclusão. Fig. 4.4: carrega CtQ2, apoia CtQ11 e CtQ12; apoio a DR7 e DR8.

**Aderência à tese.** Completa.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Todo candidato sob código, chave à parte | Cumpre | C ("codes only") e cabeçalho com local da chave |
| Desfecho e motivo | Cumpre | B e C (categoria administrativa; o motivo clínico fica no PSEAR) |
| Reconciliação com PSEAR e inclusão | Cumpre | D, com cinco checagens e log de problemas |
| Contagens para o indicador de inclusão | Cumpre | E, enviadas ao PIR |
| Retirada (withdrawal) | Parcial | Só a retirada antes da inclusão; a retirada depois da inclusão fica fora (provavelmente PFVR/FUCR, mas isso não está dito) |

**Integração.** Ligação exata com o PSEAR (o PSEAR-014-019 e a linha 19 batem em datas, códigos e desfecho). Fronteiras bem ditas: o SIFSL não decide elegibilidade (PSEAR) nem calcula taxas (PIR).

**Exemplo simulado.** As contagens conferem: 23 candidatos; 8 incluídos, 6 não elegíveis, 4 retirados, 1 encerrado por outro motivo, 2 considerados, 1 em triagem, 1 aguardando decisão; 18 PSEAR; categorias somam 11. As duas pendências de reconciliação (linha parada sem seguimento; data de inclusão diferente do EDC) são exemplos realistas. Incoerências com outros instrumentos:

- **Importante.** O primeiro participante foi incluído em 24/06/2026, mas o MRL registra a liberação para incluir (M1, "before first enrollment") só em 03/07, e POT, CCDM e RACI põem o start-up em meados de setembro.
- **Menor.** Códigos de participante com três dígitos ("014-007", igual ao PSEAR) e com quatro dígitos no IQL, SART e CSST ("014-0005").
- **Menor.** A seção A chama o PIR de "Performance Indicator Review"; o nome oficial é "Performance Indicator Record".

**Pontos fortes.** Status e categorias controlados; "Awaiting eligibility decision" nunca tratado como elegível; contagens que se conferem por construção ("equals the last line number"); privacidade por desenho.

**Recomendações.** (1) Dizer em B onde fica a retirada depois da inclusão. (2) Corrigir o nome do PIR. (3) Harmonizar o exemplo com a data de liberação para incluir e com o formato de código de participante.

### S. PFVR, Participant Follow-up Visit Record (v0.7)

**Identificação.** Pilar Controles Operacionais, Apêndice S. Cinco páginas por visita: A finalidade, B guia de componentes, C momento da visita e contatos, D componentes exigidos (completude e janela avaliadas em separado), E usabilidade de imagens e exames, F o que o participante relata, G avaliação clínica, H quem avaliou, I exceções e resposta, J classificação da visita, K assinatura. Fase: follow-up, no momento clínico. Concluído em 31/10; a v0.4 também está no acervo como publicação adicional autorizada. Pela seção 4.7, só no nível acadêmico (nos outros níveis, o registro de visita do CRF faz o papel).

**O que a tese promete.** Tabela 4.3: registrar uma visita de um participante; comparar o que foi obtido (imagem, exames, PROMs, avaliação) com o exigido naquele momento; saída: status, completude e exceções. Seção 4.4.3: se a visita ocorreu na janela e quais componentes do CIP foram feitos; resultado de cada componente, exceções e ação; a visita só conta como utilizável quando as avaliações CtQ daquele momento foram feitas pelo método e dentro da janela ("attendance alone does not show"); motivo e efeito de atraso ou falta; achados e queixas vão à revisão clínica e, se for o caso, à rota de segurança. Fig. 4.4: carrega CtQ7, CtQ8 e CtQ11; apoio a DR7 e DR8.

**Aderência à tese.** Completa.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Janela e componentes do CIP | Cumpre | C e D |
| Resultado por componente | Cumpre | D, E e G |
| Utilizável só com método e janela | Cumpre | D ("completion and timing are rated separately") e J |
| Motivo e efeito de atraso ou falta | Cumpre | C e I |
| Queixa do participante à rota clínica ou de segurança | Cumpre | F ("a report is not classified as an adverse event here") e I |
| Troca de avaliador registrada | Cumpre e vai além | H (importante para DR7) |

**Integração.** Alimenta o FUCR com contagens por componente, liga-se ao IQL e ao SIRR (IMG-05) e manda achados ao SART e ao SCML. No exemplo, a nova instabilidade vira SART-014-003 (grau I) e SCML-014-09, como no CSST (subluxação aos 3 meses no participante 002, ligada ao kit sem liner de prova).

**Exemplo simulado.** Bem feito por dentro (janela correta: cirurgia em 08/07, dia 90 em 06/10, visita no dia 86; ASES terminado em segundo contato dentro da janela; queixa nas palavras do participante). Incoerências:

- **Importante.** A mesma visita aparece de outro jeito no IQL: para o 014-0002 aos 3 meses, o IQL registra raio X em 22/10, não conforme e não utilizável, com repetição marcada para 04/11; o PFVR registra raio X em 02/10, adequado (IQL-014-024).
- **Importante.** Quem pontuou o Constant foi uma enfermeira de pesquisa (Nadia Costa) e, nesta visita, Grace Park. No CCDM e no RACI, ROM e PROMs (T06) são da avaliadora funcional (P-05, Ana Ribeiro, substituta Jamie Park). O exemplo mostra uma tarefa feita fora da delegação sem que nenhum instrumento perceba. "TRE-014-09" para Grace Park também colide com o RACI (Pedro Lopes).
- **Menor.** A seção A chama o IQL de "Image Quality Log".

**Pontos fortes.** A separação entre completude e janela por componente; a marca "critical to quality?" em cada componente, que define o que torna a visita utilizável; a regra de que uma exceção não torna a visita inutilizável por si; o registro de quem avaliou, ligado ao controle de variância de medida.

**Recomendações.** (1) Alinhar PFVR e IQL do participante 002. (2) Corrigir no exemplo quem faz os PROMs, ou usar o caso para mostrar uma exceção de delegação. (3) Corrigir o nome do IQL.

### T. ICDL, Intraoperative Checklist and Device Log (v0.15)

**Identificação.** Pilar Controles Operacionais, Apêndice T. Seis páginas por procedimento: A finalidade, B liberação para começar, C passos críticos, D tempos e dados de caso para o SLCT, E componentes e rastreabilidade, F mudanças, substituições e exceções, G complicações e desempenho do dispositivo, H revisão logo após a cirurgia, I fechamento do caso, J ações abertas, K assinaturas e arquivo. Fase: cirurgia, preenchido durante o procedimento. Concluído em 31/10. Presente nos três níveis (é o único registro-fonte que o framework acrescenta).

**O que a tese promete.** Tabela 4.3: preservar o registro do procedimento e do dispositivo no momento em que acontece; entradas: prontidão da sala, passos críticos, componentes; registrar tempos, componentes, UDI e lote, substituições e configuração final durante o caso; saída: evidência do procedimento e do dispositivo e a rota de exceção quando preciso. Seção 4.4.4: o ICDL é a fonte dos dados que capta primeiro e remete à nota operatória e à contabilidade do dispositivo para o resto, sem substituí-las; se dois registros divergem, a fonte prevalece e a divergência vira achado da verificação interna. Fig. 4.4: carrega CtQ4, CtQ5, CtQ11 e CtQ12, apoia CtQ6 e CtQ10; direto para DR6.

**Aderência à tese.** Completa.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Preenchido durante o caso | Cumpre | A ("not afterwards") e E ("never fill a missing identifier later") |
| Prontidão da sala e liberação do cirurgião | Cumpre | B (SCR, delegação, consentimento, PSEAR, kit, esterilidade, imagens de planejamento) |
| Passos críticos | Cumpre | C |
| Tempos e dados do SLCT | Cumpre | D |
| Componentes com UDI e lote, configuração final | Cumpre | E, com reconciliação antes do fechamento |
| Substituições e desvios | Cumpre | F, sem substituir o registro formal de desvio |
| Revisão imediata e rota de exceção | Cumpre | G, H, I e J |
| Fonte dos dados que capta primeiro | Cumpre | A |

**Integração.** É o instrumento que mais alimenta os outros: SLCT (caso e duração), contabilidade (componentes), SCML e SART (eventos), IQL (imagem pós-operatória), desvio e CAPA. O primeiro item de B corresponde ao gatilho 1 do POT (cirurgia por cirurgião não liberado). No exemplo, a falta de liners de prova no kit (F-1) reaparece no IMC de outubro, no CSST (subluxação aos 3 meses no mesmo participante) e no MRL (R04), o que mostra bem a cadeia evento → revisão → decisão da tese.

**Exemplo simulado.** Correto por dentro (duração 08:22 a 10:31 = 2 h 9 min; o PSEAR-014-003 do participante 014-002 bate com a linha 3 do SIFSL; data 08/07 bate com o PFVR). Problemas de pessoas e termos:

- **Importante.** A cirurgiã é "Dr Lena Ortiz (S-02), Sub-investigator". No conjunto de exemplos, a mesma pessoa aparece como cirurgiã (ICDL), radiologista (IQL), avaliadora da triagem (PSEAR) e revisora da monitoria interna (IMC), e não está no RACI. Para um leitor atento, é um sinal de que os exemplos não foram conferidos entre si.
- **Menor.** "Ana Ruiz / OR nurse lead" preenche o ICDL; no RACI a equipe do bloco é Sofia Mendes (titular) e Inês Rocha (substituta). As iniciais "AR" também são da avaliadora funcional do RACI.
- **Menor.** Complexidade "Level 1 (SLCT definitions v1)"; o SLCT define os níveis como "Lower / Standard / Higher".
- **Menor.** "IQL-014-005" como ID de uma imagem, quando o IQL v0.6 usa registro por período e Set ID.

**Problemas de desenho.** Nenhum relevante. Uma observação de uso: seis páginas no bloco é muito; vale dizer em A quais seções são preenchidas na sala (B a G) e quais logo depois (H a K), para não parecer que tudo é feito com o campo aberto.

**Pontos fortes.** A regra de nunca preencher um identificador depois; a liberação para começar como portão explícito; o fechamento do caso em três estados com ação aberta rastreada; a fronteira clara com nota operatória e contabilidade.

**Recomendações.** (1) Corrigir pessoas do exemplo segundo o RACI. (2) Usar os níveis de complexidade do SLCT. (3) Dizer em A o que se preenche na sala e o que se completa depois.

### U. PIR, Performance Indicator Record (v1.0)

**Identificação.** Pilar Supervisão de Desempenho, Apêndice U. Seis páginas por período: A finalidade, B fronteira da revisão, C folha de regras (assinada uma vez antes do primeiro participante e anexada a cada PIR), D resultados ao longo dos períodos, E ligações entre indicadores, F ações de melhoria, G efetividade de ações anteriores, H conclusão do período. Fase: toda a condução e close-out. Aceito pelo autor em 31/10. Pela seção 4.7, entra a partir do hospital não acadêmico.

**O que a tese promete.** Tabela 4.3: decidir se os seis indicadores mostram controle, tendência ou necessidade de ação; ler cada indicador contra sua regra fixa e entre períodos, e procurar ligações entre indicadores; saída: interpretação e, quando preciso, escalonamento. Seção 4.5: regras e valores fixados antes do primeiro participante e nunca mudados depois de conhecido o resultado; valores provisórios, calibrados com a experiência; **contagem com denominador, percentagem só quando o denominador é grande o bastante**. Seções 4.5.1 a 4.5.6 descrevem, para cada indicador, o que conta como controle, revisão mais próxima e ação. Fig. 4.4: apoia vários domínios; direto para DR8, apoio a DR3.

**Aderência à tese.** O desenho geral cumpre; as regras de cada indicador, não.

| Elemento prometido | Situação | Onde |
|---|---|---|
| Seis indicadores com regra fixada antes | Cumpre no desenho | C, com regra para mudança de versão |
| Leitura entre períodos | Cumpre | D |
| Ligações entre indicadores | Cumpre, e é o ponto mais original | E ("a shared pattern is a lead to test, not a proof of cause") |
| Contagem com denominador | Cumpre | D |
| Percentagem só com denominador estável | Parcial | D mostra "(100%)" em denominadores de 1 a 3 |
| Valores provisórios, calibrados com a experiência | Ausente | Nenhuma nota em C |
| Regras de cada indicador iguais às de 4.5.1 a 4.5.6 | **Diverge** | Ver abaixo |

**Divergências entre C e o texto da tese (importante).**

- **Desvios (4.5.2).** A tese pede o indicador por área, cada uma com seu denominador, e diz que **qualquer desvio importante exige ação**. O PIR usa um denominador único (procedimentos) e classifica "um desvio importante no período" como revisão mais próxima; a ação só vem se o mesmo tipo se repetir depois de uma correção.
- **Inclusão (4.5.1).** A tese manda para revisão mais próxima a evidência completada depois da decisão e antes da cirurgia, e para ação qualquer erro de elegibilidade achado depois da inclusão. O PIR põe "a clarification after enrollment" em revisão mais próxima e só fala de "important eligibility deviation" para ação.
- **Seguimento (4.5.3).** A tese define quatro contagens (na janela; completas; faltando componente de desfecho; perdidos apesar de esforço documentado) e regras próprias para componente de desfecho e perda. O PIR reduz a uma taxa só ("in window with all components: 90% or more").
- **Consistência do cirurgião (4.5.5).** A tese usa sinais (causa pouco clara, duração fora do esperado, lacuna na documentação da posição do implante; ação se o mesmo sinal ocorre duas vezes no período, se dispositivo ou técnica é suspeito numa complicação precoce, ou duração fora em duas revisões). O PIR conta "eventos não planejados nos últimos 5 casos" (1, 2, 3 ou mais).
- **Dados críticos (4.5.6).** A tese define três medidas por período (campos completados no intervalo, consultas abertas com idade mediana, notas operatórias no prazo) e a concordância amostral. O PIR usa só a concordância e as consultas acima de 10 dias.
- **Segurança (4.5.4).** Alinhado em geral.

Ou o PIR passa a usar as regras do texto, ou o texto da tese é ajustado ao PIR. Hoje um avaliador que compare os dois encontra regras diferentes para o mesmo indicador.

**Exemplo simulado.** A seção E é excelente (instabilidade concentrada nos casos sem liner de prova; lacunas de seguimento e erros de transcrição nas semanas em que a enfermeira estava de licença). Mas:

- **Importante (regra de tempo da tese).** A folha de regras foi aprovada em 11/08 e vale desde 12/08/2026; pelo SIFSL, o primeiro participante foi incluído em 24/06. É justamente a regra de tempo do Gap 5 ("indicator rules fixed before the first participant").
- **Importante.** Pontualidade da notificação: em outubro, o SART-014-005 foi enviado com 27 h de atraso. Pela regra C do próprio PIR ("any late report") isso é "Action required", mas D marca "Not assessable (only 2 cases)".
- **Menor.** Formatos de ID: "SRR R-09", "SRR R-13" e "CAPA-014-04" (o SRR numera SRR-001...; o CAPA log, CAPA-014-01...).

**Pontos fortes.** Leitura entre indicadores com contagem dos casos que compartilham a causa; a regra "done is not the same as effective" em G; o aprendizado do período escrito em linguagem direta em H.

**Recomendações.** (1) Alinhar a folha C com 4.5.1 a 4.5.6 (ou o texto com a folha). (2) Nota sobre valores provisórios e calibração. (3) Não mostrar percentagem para denominadores pequenos. (4) Corrigir no exemplo a data da folha de regras e a classificação do indicador 4.

### V. FUCR, Follow-up Compliance Review (v0.9)

**Identificação.** Pilar Supervisão de Desempenho, Apêndice V. Cinco páginas por período: A finalidade, B as quatro medidas contra a regra, C mapa de visitas (participante x momento), D componentes por momento, E distância do alvo, F causas e onde se concentram, G ações e ações anteriores, H conclusão. Fase: follow-up. Revisto e exportado em 31/10 a pedido do autor. Presente nos três níveis.

**O que a tese promete.** Tabela 4.3: medir o seguimento por coorte e período, não visita a visita; entradas: PFVR **e IQL** dos participantes e do período; agregar visitas esperadas, feitas, perdidas, atrasadas e incompletas, com o motivo de cada lacuna; saída: métricas e a ação que indicam. Seção 4.5.3: quatro contagens com denominador próprio (na janela / esperadas; completas / feitas; faltando componente de desfecho / que o exigiam; participantes não obtidos apesar de esforço documentado / devidos); atribuição da causa ao participante, ao processo do site ou ao desenho do protocolo; regras: controle quando a proporção na janela fica acima do valor fixado e nenhum componente de desfecho falta; revisão mais próxima entre os dois valores **ou quando uma visita perde um componente de desfecho**; ação abaixo do valor mais baixo, **com duas ou mais visitas sem componente de desfecho, ou com um participante perdido apesar de esforço documentado**. Fig. 4.4: apoia CtQ7 e CtQ8; direto para DR8.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Quatro contagens com denominador próprio | Cumpre | B, com os mesmos nomes da tese |
| Esperadas, feitas, perdidas, atrasadas, incompletas | Cumpre | C (mapa) e E (distância do alvo) |
| Causa atribuída a participante, site ou protocolo | Cumpre | F |
| Uso do IQL | Parcial | As entradas citam PFVR, CIP, contato e PIR; o IQL não aparece (a imagem só entra pelo PFVR) |
| Regras de 4.5.3 | **Diverge** | Ver abaixo |

**Regras (importante).** O FUCR inverte duas regras da tese. A medida 3 (uma visita sem componente de desfecho) é "Action required" no exemplo, quando a tese diz revisão mais próxima para uma visita e ação a partir de duas. A medida 4 (um participante não visto apesar de esforço) é "Closer review", quando a tese diz ação. Além disso, a regra de B (escala por tamanho de N: N de 1 a 9 exige 100%, e assim por diante) não é a mesma do PIR para o indicador 3 (90%, 80 a 89%, abaixo de 80%), embora o FUCR diga que "feeds indicator 3". O mesmo indicador tem duas regras no conjunto. Por fim, a medida 4 da tese fala de participante cujo seguimento não pôde ser obtido; o exemplo conta uma visita perdida por viagem, o que não é perda de seguimento.

**Exemplo simulado.** As contas fecham (7 visitas no período, 17 até a data; 6 de 7 na janela; mediana +3 dias às 6 semanas). Incoerências:

- **Importante.** O FUCR marca a visita de 6 semanas do 014-004 como atrasada (+9 dias) e a do 014-003 como completa. O IQL e o CSST dizem o contrário: a visita de 6 semanas fora da janela é a do 014-0003 (dia 52).
- **Menor.** F atribui a falha do PFVR-014-002-M3 à ausência da enfermeira; o próprio PFVR diz que o participante teve de sair e que o ASES foi completado na janela, sem perda de dados.
- **Menor.** Dono do documento: enfermeira de pesquisa aqui; no RACI, o dono do FUCR é P-07 (data QA).
- **Menor.** Visita de 2 semanas com imagem (7/7), sem requisito correspondente no SIRR.

**Pontos fortes.** O mapa participante x momento torna visível onde os problemas se juntam; a distância do alvo antecipa a saída da janela; o teste "lá versus no resto" em F é simples e honesto para números pequenos; as regras por faixa de N são uma solução boa para o problema de denominadores pequenos que a tese descreve.

**Recomendações.** (1) Alinhar as regras das medidas 3 e 4 com 4.5.3 (ou o texto com o instrumento). (2) Usar uma única regra para o indicador 3 em FUCR e PIR. (3) Incluir o IQL entre as entradas. (4) Corrigir no exemplo qual participante atrasou às 6 semanas.

### W. CAPA, Corrective and Preventive Action Log (v1.0)

**Identificação.** Pilar Supervisão de Desempenho, Apêndice W. Sete páginas por revisão: A finalidade, B classificações (categoria, criticidade, status), C registro de CAPAs do período, D reconciliação com a fonte autoritativa e distribuição, E padrões entre CAPAs, F CAPAs ativos, G efetividade, fechamento e reabertura, H saídas e conclusão. Fase: aberto desde o primeiro caso; revisões periódicas e no close-out. Aceito pelo autor em 31/10. Pela seção 4.7, entra a partir do hospital não acadêmico (no nível mínimo, o POT faz o papel).

**O que a tese promete.** Tabela 4.3: tratar problema sistêmico, recorrência ou tendência que exige correção e prevenção; entradas: gatilho de indicador, sinal confirmado, desvio recorrente ou revisão da curva de aprendizagem; **registrar a extensão do problema, a causa raiz, a ação corretiva e preventiva, o dono e o prazo**; saída: resposta controlada e evidência de que funcionou. Seção 4.5.7: passos adaptados da ISO 13485 (rever o problema e achar a causa; decidir se há ação; planejar e documentar; **verificar que a ação não compromete o CIP nem a segurança do participante**; rever a efetividade); ação só fecha quando efetiva ou com limitação documentada; ação preventiva segue os mesmos passos; fraqueza de processo entra no SRR. Fig. 4.4: carrega CtQ12 e apoia todos os outros; direto para DR5, apoio a DR2.

**Aderência à tese.** O instrumento mudou de natureza: na v1.0 ele é um **log de portfólio** que lê os CAPAs em conjunto e manda o conteúdo de cada um para "o seu próprio registro" (no exemplo, o QMS do hospital).

| Elemento prometido | Situação | Onde |
|---|---|---|
| Extensão do problema e causa raiz | **Ausente** | C tem só o problema em uma frase; a causa fica fora do instrumento |
| Ação corretiva e preventiva | Parcial | F tem o próximo passo; o plano fica fora |
| Verificar que a ação não compromete o CIP nem a segurança | **Ausente** | Nenhum campo |
| Dono e prazo | Cumpre | C e F |
| Efetividade e fechamento só com evidência ou limitação | Cumpre | G e B ("Closed with limit" com risco residual aceito pelo PI) |
| Distinção corretiva e preventiva | Ausente | Não há campo de tipo |
| Fraqueza de processo entra no SRR | Cumpre | H |

**Por que isso importa.** Num hospital com QMS institucional, o log de portfólio é uma ótima solução (DR11: usar o que existe). Numa clínica pequena sem QMS, não há "registro próprio" de cada CAPA, e a causa raiz e o plano não ficam em lugar nenhum. A tese descreve o CAPA como o lugar onde a causa e a ação são registradas e onde se aplicam os passos da ISO 13485. Ou o instrumento ganha uma folha por CAPA (problema, extensão, causa, ação, checagem de impacto no CIP e na segurança, critério de efetividade) para quem não tem QMS, ou a tese precisa dizer que o CAPA log é um índice e que o registro de cada CAPA fica no sistema de qualidade do site.

**Integração.** Muito boa com IMC, PIR e MRL: CAPA-014-01 (reaberto pelo IMC-014-02), CAPA-014-03 (transcrição, IMC check 9) e CAPA-014-04 (kit sem liners, PIR E-1, MRL R04) batem entre si. A reconciliação com a fonte autoritativa (D) é uma boa ideia.

**Exemplo simulado.** Coerente por dentro (o CAPA-014-01 reaberto porque o primeiro fechamento veio antes de a checagem poder mostrar algo). Mas o log afirma que o período tem exatamente quatro CAPAs, conferidos com o QMS, e outros instrumentos citam CAPAs que não estão aqui:

- **Importante.** "CAPA-014-2026-003" (substituição não escalada, setembro) no POT, no DTRM e no CCDM; "CAPA-014-2026-004" (escalonamento com o PI de licença, novembro) no SART; "CAPA-014-002 (reopened)" para a dupla checagem de UDI no SRR. Nenhum aparece no registro C, e os formatos de ID também são outros.
- **Menor.** "SRR-014 v4" e "SRR R-13" (o SRR usa r3 e SRR-001...).

**Pontos fortes.** A leitura de padrões entre CAPAs (E-1: dois CAPAs nascidos de listas de checagem que ninguém revisou quando pessoas ou kits mudaram) é exatamente o tipo de aprendizado que a tese quer; reabertura com o mesmo ID; "done is not the same as effective".

**Recomendações.** (1) Acrescentar uma folha individual de CAPA (ou declarar na tese que o registro individual fica no sistema de qualidade do site, com o conteúdo mínimo exigido). (2) Campo de tipo (corretiva ou preventiva) e de checagem de impacto no CIP e na segurança. (3) Harmonizar os CAPAs do exemplo com POT, DTRM, SART e SRR.

### X. PIDLR, Post-Investigation Debrief and Lessons Record (v0.4)

**Identificação.** Pilar Supervisão de Desempenho, Apêndice X. Sete páginas: A finalidade, B entradas usadas, C revisão por fase, D revisão por domínio, E lições (tipo, evidência, destino, prioridade), F transferência das lições, G limitações residuais, H implementação das lições, I fechamento do debrief. Fase: melhoria contínua (fase 7), depois do close-out. Concluído pelo autor em 31/10 (só pós-investigação; foco na implementação das lições). Presente nos três níveis.

**O que a tese promete.** Tabela 4.3: transformar o que o site aprendeu numa lição controlada, não numa memória informal; reconstruir o que funcionou e o que não funcionou e dizer quem é dono de cada mudança; saída: lições encaminhadas a processo, risco, treino ou desenho da próxima investigação. Seção 4.6.1: no fecho, o site junta os achados das ações corretivas e o registro de risco para revisar os procedimentos permanentes; registrar as mudanças permite que equipes futuras usem as lições mesmo sem as pessoas originais (DR10); a fase 7 fecha quando as lições viraram procedimento e não há CAPA aberto (Fig. 4.1). Fig. 4.4: apoia todos os domínios; direto para DR10, apoio a DR5.

**Aderência à tese.**

| Elemento prometido | Situação | Onde |
|---|---|---|
| Reconstruir o que funcionou e o que não | Cumpre | C (por fase) e D (por domínio) |
| Lição com dono e destino | Cumpre | E e F |
| Destinos: processo, risco, treino, próxima investigação | Cumpre | F (site, estudo futuro, patrocinador) |
| Lição aplicada e registrada para equipes futuras | Cumpre | H (registro, versão e data) |
| Junta CAPA e SRR | Cumpre | B |
| Saída da fase 7: nenhum CAPA aberto | Parcial | I fecha "com transferências rastreadas", sem conferir o status dos CAPAs; o MRL (M7) faz essa checagem, mas o PIDLR não remete a ela |

**Integração.** Cita MRL, PIR, IMC, CAPA, SRR, SART, SCML, CSST, FUCR e SLCT e não reclassifica eventos nem substitui o CAPA. A transferência para o patrocinador e para outro estudo do site (HUMERA-02) é um bom detalhe.

**Exemplo simulado.** As lições são boas e rastreáveis, mas o debrief não fecha com a própria linha do tempo:

- **Importante.** O debrief é de setembro de 2028 e cobre o estudo de junho de 2026 a junho de 2028, mas as entradas param em outubro e novembro de 2026 (PIR de julho a outubro de 2026, IMC-01 e -02, CAPA review 2, FUCR até outubro de 2026, SRR v4). Dois anos de condução ficam fora; "Only 2 cases for S-03" no fechamento contradiz o SLCT, que já tinha 10 casos em outubro de 2026.
- **Importante.** A segurança é listada como ponto forte: "2 of 2 within the CIP interval (PIR indicator 4)". O SART-014-005 foi enviado com 27 h de atraso.
- **Menor.** "MRL-014, milestones 1 to 3"; o MRL tem M0 a M7 e decisões R01 a R04. "3 such cases in the whole investigation" em G contra "2 cases" em E (L-06).

**Pontos fortes.** Tipos de lição claros (Keep, Change, Add, Stop, Escalate, Limit); a lição "Limit" preserva uma incerteza em vez de inventar uma conclusão; H separa aplicar a mudança de verificar se ela funciona (isso fica no registro que recebe); fechamento com transferências rastreadas, sem esperar o patrocinador.

**Recomendações.** (1) Em I, acrescentar a checagem "CAPAs: none open, or each open CAPA has a receiving record" (saída da fase 7). (2) Refazer as entradas do exemplo para cobrir o estudo inteiro (ou mudar o exemplo para um debrief de encerramento antecipado). (3) Corrigir o ponto forte de segurança.
