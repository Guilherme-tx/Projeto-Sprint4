# Mapa de oportunidades de IA: Beta Bank

Resumo: avaliei três áreas e recomendo começar pela **comunicação com clientes em risco de churn**. É a que tem maior ligação com o dinheiro já identificado na Sprint 3, o menor custo e o menor risco, e a que mais perde a cada semana de atraso. As outras duas ficam em recomendações diferentes: atendimento como iniciativa estrutural com piloto e crédito como "aguardar e preparar".

---

## Parte 1. As quatro condições

Escala: **Presente**, **Parcial** ou **Ausente**. As justificativas usam só o que está no contexto operacional.

### Área 1. Atendimento ao cliente

| Condição | Avaliação | Justificativa |
|---|---|---|
| Repetição | Presente | 3.200 contatos por mês e 58% são perguntas repetidas sobre saldo, tarifas, bloqueio de cartão e segunda via. |
| Dados disponíveis | Parcial | Existe uma planilha manual com as 20 perguntas mais frequentes, mas atualizada só a cada dois meses. As respostas sobre tarifas e lançamentos estão espalhadas em três sistemas. |
| Impacto mensurável | Presente | Já se mede volume, tempo médio (8 min, 13 min no pico) e quantos atendentes ficam presos nas perguntas repetidas (4 de 12). |
| Tolerância ao erro | Parcial | Uma resposta errada sobre tarifa gera reclamação e pode gerar problema regulatório. Bloqueio de cartão é uma ação sensível e não deve ser feita sem confirmar a identidade. |

**Conclusão:** oportunidade real, mas com preparação (organizar a base de respostas) antes de qualquer automação.

### Área 2. Aprovação de crédito

| Condição | Avaliação | Justificativa |
|---|---|---|
| Repetição | Presente | Todos os analistas seguem o mesmo checklist de 14 itens e fazem a mesma conferência em três bureaus. |
| Dados disponíveis | Parcial | Os bureaus e as fichas são estruturados, mas os documentos enviados pelo cliente chegam em formatos variados e o contexto não diz se há integração com os bureaus. |
| Impacto mensurável | Parcial | Há dados de prazo (4 dias úteis, 2 só na triagem) e de rejeição (31%), mas não consta o número de processos por mês, então não dá para calcular horas ou euros. |
| Tolerância ao erro | Ausente | É decisão de crédito de pessoa física. Um erro prejudica o cliente e expõe o banco, e esse tipo de decisão é regulado na União Europeia (proteção de dados e regras para IA de alto risco). |

**Conclusão:** só uma parte do processo (a conferência de documentos na abertura) passa no filtro. A decisão em si não passa.

### Área 3. Comunicação com clientes em risco de churn

| Condição | Avaliação | Justificativa |
|---|---|---|
| Repetição | Presente | Toda segunda-feira a mesma exportação de lista e a mesma redação de e-mails, individualmente, por cada relacionador. São 180 clientes por mês, indo para 400. |
| Dados disponíveis | Presente | O CRM já gera a lista e a Sprint 3 já definiu os segmentos de risco. Já existe um template. |
| Impacto mensurável | Parcial | O volume é conhecido, mas **não há registro de qual versão da mensagem gerou resposta**. Hoje não existe linha de base para medir melhoria. |
| Tolerância ao erro | Presente | O e-mail é um rascunho que o relacionador revisa antes de enviar. Um erro é pego antes de chegar ao cliente. |

**Conclusão:** oportunidade real. A condição parcial (medição) é resolvida pela própria iniciativa, que passa a registrar a versão enviada e a resposta.

---

## Parte 2. Os três mapas

### Iniciativa A. Assistente de respostas para o time de atendimento

| Campo | Preenchimento |
|---|---|
| 1. Nome | Assistente de respostas para perguntas frequentes (para os atendentes, numa primeira fase) |
| 2. Problema resolvido | "No fim do mês metade da equipe fica respondendo as mesmas perguntas e a gente abre três sistemas para achar uma tarifa." |
| 3. Área e processo | Atendimento ao cliente, resposta a contatos de chat, e-mail e telefone. |
| 4. Tipo de contribuição | **Augmentation.** A IA sugere a resposta com base na base de perguntas frequentes e o atendente confirma. Numa segunda fase, resposta direta ao cliente só nas perguntas simples. |
| 5. Eixos | **Impacto: alto.** São ~1.856 contatos repetidos por mês (58% de 3.200) e ~250 horas de atendimento (1.856 × 8 min). No pico, 4 de 12 pessoas ficam nisso. **Complexidade: média.** Responder FAQ é simples, mas tarifas e lançamentos exigem dados de três sistemas, e é preciso organizar e manter a base de respostas. **Custo: médio.** Não é só licença de ferramenta, também é trabalho de organizar o conteúdo e integrar sistemas. |
| 6. Recomendação | **Iniciativa estrutural com piloto.** Piloto só com as 20 perguntas já listadas, sem acesso a dados do cliente. |
| 7. Próximo passo e responsável | Gestor de atendimento transforma a planilha das 20 perguntas em respostas aprovadas, com as tarifas atualizadas, em 3 semanas. Em seguida, piloto de 4 semanas com 3 atendentes e medição de tempo por contato. |

### Iniciativa B. Pré-checagem de documentos na abertura do pedido de crédito

| Campo | Preenchimento |
|---|---|
| 1. Nome | Checagem de documentação completa na abertura do pedido de crédito |
| 2. Problema resolvido | "Quase 1 em cada 3 pedidos volta para o cliente porque faltou documento, e a gente só descobre depois de 2 dias de triagem." |
| 3. Área e processo | Crédito pessoa física, triagem inicial e abertura do pedido. |
| 4. Tipo de contribuição | **Aceleração de decisão**, limitada à verificação de completude. **A decisão de crédito continua com o analista.** |
| 5. Eixos | **Impacto: alto.** A triagem consome metade do prazo de 4 dias e 31% dos processos voltam. Faltam o volume mensal de pedidos e o custo do analista para quantificar em euros. **Complexidade: alta.** Documentos em formatos variados, integração com três bureaus e exigências regulatórias. **Custo: alto.** Integração, revisão jurídica e de conformidade, e testes mais longos. |
| 6. Recomendação | **Aguardar e preparar.** Duas condições (dados e tolerância ao erro) não estão prontas. |
| 7. Próximo passo e responsável | Gerente de crédito levanta, em 4 semanas, o volume mensal de pedidos e os principais motivos dos 31% de rejeição. Em paralelo, e sem IA, publica uma lista clara de documentos exigidos no formulário de abertura. Isso pode reduzir a rejeição sozinho e deixa o processo pronto para uma IA depois. Reavaliar em 2 meses. |

### Iniciativa C. Rascunho personalizado de mensagens para clientes em risco

| Campo | Preenchimento |
|---|---|
| 1. Nome | Rascunho assistido de mensagens de retenção, com registro de resultados |
| 2. Problema resolvido | "Toda segunda eu recebo a lista e escrevo cada e-mail do zero, cada um do meu jeito, e ninguém sabe qual texto funcionou. Com 400 clientes vai ficar impossível." |
| 3. Área e processo | Relacionamento, contato semanal com os clientes em risco, a partir da lista exportada do CRM. |
| 4. Tipo de contribuição | **Augmentation.** A IA redige o primeiro rascunho a partir do template, do segmento e do motivo provável de risco. O relacionador revisa, ajusta e envia. |
| 5. Eixos | **Impacto: alto.** Sustenta o programa de retenção da Sprint 3 (€1,02 M por ano de receita em risco só no segmento crítico) e economiza tempo: se hoje cada mensagem leva ~10 min (hipótese a medir), são ~30 h por mês com 180 clientes e ~67 h com 400. O ganho de retenção ainda precisa ser medido. **Complexidade: baixa.** Texto curto, template existente, lista que já sai do CRM, sem integração profunda. **Custo: baixo.** O consumo de IA para 400 mensagens por mês é de poucos euros, e o custo principal é a configuração inicial. |
| 6. Recomendação | **Quick win.** |
| 7. Próximo passo e responsável | Gerente de relacionamento, em 2 semanas, cronometra o tempo real por mensagem e define as 3 variantes de tom a testar. Em 4 semanas, piloto com 2 relacionadores. Cada mensagem passa por revisão humana, e se registra a versão enviada e se houve resposta. |

---

## Parte 3. Priorização

| Iniciativa | Impacto | Complexidade | Custo | Recomendação |
|---|---|---|---|---|
| C. Mensagens de retenção | Alto | Baixa | Baixo | Quick win |
| A. Assistente de atendimento | Alto | Média | Médio | Estrutural com piloto |
| B. Checagem de documentos | Alto | Alta | Alto | Aguardar e preparar |

**Primeira prioridade: Iniciativa C.** Impacto parecido com as outras, menor complexidade e menor custo, e as quatro condições estão presentes ou têm solução dentro da própria iniciativa. A segunda opção é a A, e a B espera a preparação.

**Critério de desempate (custo de inação).** O impacto de A e C é alto, então comparei o que se perde a cada semana de espera:
- **C:** cerca de 341 clientes do segmento crítico devem sair por ano (Sprint 3), ou ~6,6 por semana. Cada um vale ~€3.000 de receita anual, então são **~€19,7 mil de receita anual em risco a cada semana**.
- **A:** ~250 horas por mês gastas em perguntas repetidas, ou ~57 horas por semana. É custo interno e não receita perdida. Não tenho o custo da hora para converter em euros.
- **B:** não dá para calcular, porque falta o volume mensal de pedidos.

C perde dinheiro de forma mais visível a cada semana. Ressalva honesta: o valor em risco em C só se recupera se a ação de retenção funcionar. A IA entra para executar essa ação com mais consistência e para medir o que funciona. O ganho atribuível à IA ainda é uma hipótese, e é por isso que o piloto inclui medição.

Nota: C depende da Sprint 3, ou seja, do piloto de reativação ter sido aprovado. Sem ele, a lista de clientes em risco não tem ação associada.

---

## Parte 4. Registro do uso de IA

**Rascunho.** Usei o prompt sugerido no enunciado (persona de analista de IA do Beta Bank, contexto de cada área, os sete campos e o formato), uma chamada por área. Revisei o rascunho campo a campo.

O que mudei em relação ao rascunho:
- **Problema resolvido:** o rascunho vinha com frases como "otimizar o tempo médio de atendimento". Reescrevi na voz de quem faz o trabalho (veja as aspas acima). O teste é se o atendente, o analista ou o relacionador reconheceria o problema.
- **Próximo passo:** o rascunho dizia "iniciar piloto" sem prazo nem responsável. Coloquei cargo e prazo em todos.
- **Recomendação:** o rascunho sugeria quick win para as três. Mudei A para estrutural com piloto porque depende de dados em três sistemas, e B para "aguardar e preparar" porque a tolerância ao erro é ausente. Essa foi a correção mais importante, porque o modelo tendia a concordar com tudo.

**Revisão crítica (prompt do diretor de operações).** Apliquei o prompt de revisão ao mapa antes de fechar. Pontos levantados pela revisão:

| Ponto levantado | O que fiz |
|---|---|
| Em C, "aumenta a retenção" não tem base: não existe linha de base de resposta | **Alterei.** Tirei a promessa de aumento de retenção do campo de impacto. Agora o impacto é tempo economizado (hipótese de 10 min por mensagem a medir) e a capacidade de medir qual versão funciona. A retenção entra como hipótese do piloto. |
| Em A, a metade das perguntas "resolvidas pela IA" não tinha base | **Alterei.** Removi a taxa de resolução prevista. Só afirmo o volume (1.856 contatos, ~250 horas) e deixo a taxa de resolução como o que o piloto vai medir. |
| Em B, impacto alto sem volume de processos | **Mantido, com ressalva.** Escrevi que faltam o volume mensal e o custo do analista, e transformei o levantamento no primeiro passo. |
| Próximos passos sem responsável ou prazo | **Corrigido** nos três mapas. |
| Bloqueio de cartão pelo assistente | **Alterado.** Na fase 1 o assistente só sugere respostas para o atendente, e ações sensíveis como bloqueio ficam fora do escopo. |

---

## Limitações
- Não tenho o custo por hora das equipes nem o volume mensal de pedidos de crédito. Por isso a priorização usa receita em risco e horas, não euros de economia interna.
- A hipótese de 10 minutos por mensagem na Iniciativa C é minha e precisa ser medida antes da aprovação final de orçamento.
- Os números de churn vêm do relatório da Sprint 3 e são estimativas do segmento crítico (487 clientes, ~70%).
