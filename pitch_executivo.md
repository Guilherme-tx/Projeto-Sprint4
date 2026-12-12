# Pitch executivo: Mensagens de retenção mais rápidas e mensuráveis

**Para:** Diretoria do Beta Bank

## 1. O problema
Toda segunda-feira, nossos relacionadores recebem a lista de clientes em risco de sair e escrevem cada e-mail do zero, cada um do seu jeito. Hoje são 180 clientes por mês e, com a expansão do programa de retenção, serão 400 no segundo semestre. Ninguém registra qual texto gerou resposta, então não sabemos o que funciona.

## 2. A solução proposta
O sistema prepara um primeiro rascunho personalizado para cada cliente da lista. O relacionador revisa, ajusta e envia, e passamos a registrar qual versão gerou resposta.

## 3. O impacto esperado
- **Tempo:** de ~30 h por mês para ~9 h com 180 clientes, e de ~67 h para ~20 h com 400 (estimativa de 10 min por mensagem hoje contra 3 min com rascunho e revisão; vamos medir na semana 1).
- **Retenção:** cada cliente retido preserva ~€3.000 de receita por ano. O ganho de retenção ainda não está medido, e é isso que o piloto vai mostrar.

## 4. O custo e o prazo
Implementação de ~€9.000 (faixa de €7.000 a €12.000) e custo recorrente de ~€150 por mês (faixa de €100 a €300). Prazo de 6 semanas, sendo 4 de preparação e 2 de teste. São estimativas a confirmar com TI. O investimento se paga com ~4 clientes a mais retidos no primeiro ano.

## 5. O risco principal
Uma mensagem inadequada chegar a um cliente sensível. Nenhuma mensagem é enviada sem aprovação do relacionador, e o sistema recebe só nome, segmento e motivo provável de risco, sem saldo nem dados financeiros.

## 6. O próximo passo
Aprovar hoje o piloto de 6 semanas, com orçamento de até €9.000. A gerente de relacionamento inicia na próxima segunda-feira, com 2 relacionadores e uma meta de resposta definida no fim da primeira semana.

---

# As três perguntas mais difíceis de um diretor financeiro

**1. "Qual é o retorno e em quanto tempo se paga?"**
Em tempo economizado, o ganho é modesto: cerca de 21 horas por mês hoje e 47 por mês com 400 clientes. Esse ganho sozinho não justifica o investimento. O argumento é a receita: cada cliente retido vale ~€3.000 por ano, então precisamos de ~4 clientes a mais retidos no ano (€9.000 de implementação mais €1.800 de custo recorrente, dividido por €3.000) para empatar. Com 400 clientes por mês em risco, essa é uma barra baixa. Mas é uma meta, não uma garantia, e o piloto serve para medir se ela é realista.

**2. "Como vamos saber que foi a IA, e não o programa de retenção, que trouxe o resultado?"**
Não vamos saber sem um teste bem montado. No piloto, parte da lista recebe a mensagem do jeito de hoje (template adaptado à mão) e outra parte recebe o rascunho assistido, com clientes parecidos nos dois grupos. Comparamos a taxa de resposta e de permanência. Se não houver diferença, o ganho fica só no tempo economizado e decidimos se vale continuar.

**3. "E se a IA errar ou expuser dados de clientes?"**
Sobre erros, o relacionador revisa 100% das mensagens, e a IA nunca envia nada sozinha. Sobre dados, o sistema recebe apenas nome, segmento e motivo provável de risco, sem saldo, documento ou histórico. Antes de começar, o jurídico e a área de proteção de dados devem confirmar que o fornecedor escolhido respeita as regras europeias de proteção de dados (RGPD) e não usa os dados para treinar modelos. Isso é um pré-requisito do piloto, e se não for cumprido ele não inicia.
