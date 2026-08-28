# CarrosEletricos

Um notebookLM criado para tirar dúvidas sobre veículos elétricos no Brasil e no mundo.

# LINK:
https://notebook.google.com/notebook/dae9e936-2024-4e1e-bf31-dd1effaf926e



## 1. Contexto e Objetivos

O tema surgiu do meu interesse pessoal por veículos elétricos e da curiosidade em compreender, de forma mais estruturada e baseada em fontes confiáveis, como essa tecnologia funciona, quais são suas vantagens e desvantagens e como está ocorrendo sua adoção no Brasil e no mundo.

O objetivo deste caderno temático é utilizar o NotebookLM como ferramenta de apoio à pesquisa e aprendizagem sobre veículos elétricos, consolidando informações técnicas, dados de mercado e políticas públicas em um único ambiente. Além de compreender os fundamentos dos veículos elétricos, o estudo busca desenvolver uma visão crítica sobre as informações disponíveis, comparando diferentes fontes e identificando limitações e divergências.
Como objetivo complementar, quero explorar técnicas de engenharia de prompts para obter respostas mais precisas e contextualizadas.

## 2. Curadoria de Fontes

Fonte 1 — IEA Global EV Data 2025
GEVO2025Policy Explorer.pdf
https://www.iea.org/data-and-statistics/data-product/global-ev-outlook-2025
diretrizes governamentais que impulsionam a transição para a mobilidade elétrica em diversos continentes - Ano 2025 


Fonte 2 — IEA Global EV Data 2026
GEVO2026 Policy Explorer.pdf
https://www.iea.org/data-and-statistics/data-product/global-ev-outlook-2026
diretrizes governamentais que impulsionam a transição para a mobilidade elétrica em diversos continentes - Ano 2026

Fonte 3 — IEA Global EV Outlook 2025
GlobalEVOutlook2025.pdf
https://www.iea.org/reports/global-ev-outlook-2025
Relatório anual sobre o estado atual e o futuro da mobilidade elétrica em escala mundial - Ano de 2025

Fonte 4 — IEA Global EV Outlook 2026
GlobalEVOutlook2026.pdf
https://www.iea.org/reports/global-ev-outlook-2026
Relatório anual sobre o estado atual e o futuro da mobilidade elétrica em escala mundial - Ano de 2026

Fonte 5 — ABVE
https://abve.org.br/veiculo-eletrico-conheca-todos-os-tipo-de-carregadores/
Matéria sobre os tipos de carregadores existentes

Fonte 6 — ABVE
http://abve.org.br/de-cada-100-veiculos-leves-vendidos-no-brasil-no-primeiro-semestre-16-foram-eletrificados/
Matéria sobre as vendas de carros elétricos no Brasil

## 3. Engenharia de Prompts e "Cicatrizes"

Prompt 1: Me explique como funcionam os carros elétricos.

Sobre a Resposta:

A resposta ficou boa mas meio genérica acredito pela quantidade limitada de fontes mas conseguiu dar um panorama geral sobre o carro elétrico, falou um pouco sobre a bateria e seu funcionamento. Não detalhou muito  componentes do veículo.

Prompt melhorado:

Com base exclusivamente nas fontes fornecidas, explique como funciona um veículo elétrico a bateria (BEV). Estruture a resposta em bateria, BMS, inversor, motor elétrico, sistema de regeneração e carregador. Para cada componente, explique sua função e como ele se relaciona com os demais."

Sobre a Resposta:

A resposta já foi mais estruturada, mais detalhada. Permitiu compreender o funcionamento do veículo como um todo, como um sistema.

Prompt 2: Qual carro elétrico tem maior autonomia?

Prompt melhorado:

Compare os fatores que determinam a autonomia de um veículo elétrico. Diferencie autonomia declarada pelo fabricante de autonomia observada em condições reais e explique quais fatores podem causar essa diferença.

Sobre a Resposta:

Novamente a resposta já foi melhor, com mais informações e detalhes. Uma resposta melhor estruturada

## 5. Miniguia de Estudo 📚

### 1. Fundamentos

O que é um BEV?

Veículo elétrico a bateria, que utiliza um motor elétrico como sistema de propulsão e uma bateria recarregável como fonte de energia.

 Principais componentes
- bateria;
- BMS;
- inversor;
- motor elétrico;
- carregador embarcado;
- sistema de regeneração;
- sistema térmico.

### 2. Baterias 

Conceito e Explicação.

LFP:	Química de bateria baseada em fosfato de ferro-lítio
NMC:	Química baseada em níquel, manganês e cobalto
BMS:	Sistema que monitora e gerencia a bateria
SOC:	Estado de carga
SOH:	Estado de saúde da bateria
Degradação:	Perda gradual de capacidade/desempenho
C-rate:	Relação entre corrente de carga/descarga e capacidade

### 3. Carregamento 

1. AC — Corrente Alternada:
No carro elétrico, o carregador embarcado no próprio veículo converte AC em DC para armazenar energia na bateria.
Carregar o carro em uma tomada ou wallbox residencial geralmente é AC.

2. DC — Corrente Contínua:
É o tipo de corrente que a bateria utiliza diretamente.
Nos carregadores rápidos, a conversão de AC para DC acontece no próprio carregador, antes de chegar ao carro. Por isso, eles conseguem fornecer muito mais potência.

3. Carregamento lento:
É o carregamento com baixa potência, normalmente em tomadas convencionais ou carregadores AC de baixa potência. Uma Tomada residencial → 2,2 kW Pode levar muitas horas para carregar uma bateria grande.
Não significa necessariamente que seja "ruim": para quem deixa o carro carregando durante a noite, pode ser perfeitamente adequado.

4. Carregamento rápido
Normalmente se refere ao carregamento DC de alta potência (100 Kw). Pode adicionar uma quantidade significativa de autonomia em poucos minutos.
Atenção: 100 kW não significa que a bateria receberá 100 kW durante todo o carregamento. É aí que entra a curva de carregamento.

5. Potência — kW
É a velocidade com que a energia está sendo fornecida. Pense em uma torneira, o kW seria a velocidade com que a água está entrando.


6. Capacidade da bateria — kWh
É a quantidade de energia que a bateria consegue armazenar. Pense no tamanho do tanque, o kWh é tamanho do "tanque" elétrico.

7. Curva de carregamento
É a forma como a potência de carregamento varia ao longo do processo.
Imagine um carro que aceita até 100 kW, ele pode fazer algo assim:
10% → 100 kW
30% → 100 kW
50% → 80 kW
70% → 50 kW
80% → 30 kW
90% → 15 kW

Ou seja, não basta saber que o carro suporta 100 kW. A potência geralmente diminui conforme a bateria se aproxima de 100%, para proteger a bateria e controlar temperatura/tensão.

## 6. Glossário

BEV — Battery Electric Vehicle. Veículo totalmente elétrico alimentado por bateria.
PHEV — Plug-in Hybrid Electric Vehicle. Híbrido que pode ser carregado externamente.
HEV — Hybrid Electric Vehicle. Híbrido convencional.
LFP — Lithium Iron Phosphate.
NMC — Nickel Manganese Cobalt.
BMS — Battery Management System.
SOC — State of Charge.
SOH — State of Health.
kW — unidade de potência.
kWh — unidade de energia.
Regeneração — recuperação de energia durante desaceleração/frenagem.
TCO — Total Cost of Ownership.
WLTP — procedimento padronizado de teste de consumo/autonomia.


7. Prompts reutilizáveis

 Exploração

"Explique [conceito] utilizando exclusivamente as fontes disponíveis. Comece com uma explicação para iniciantes e depois apresente uma explicação técnica."

 Comparação

"Compare [A] e [B] considerando funcionamento, vantagens, limitações, custo, eficiência e aplicações. Indique a fonte utilizada para cada afirmação."

 Verificação

"Analise a afirmação '[afirmação]'. Determine se ela é sustentada, parcialmente sustentada ou contradita pelas fontes disponíveis. Apresente as evidências utilizadas."

 Identificação de incerteza

"Quais informações sobre [tema] não podem ser determinadas com segurança a partir das fontes disponíveis? Diferencie fatos, inferências e informações ausentes."

 Fontes conflitantes

"Identifique possíveis divergências entre as fontes sobre [tema]. Apresente as diferentes informações, indique suas respectivas fontes e explique possíveis razões para a divergência."


## O que aprendi sobre engenharia de prompts:

Uma Pergunta genérica gera resposta genérica;
Uma Pergunta contextualizada gera uma resposta mais relevante;
Restringir as fontes aumenta a rastreabilidade da resposta;
Ao solicitar uma estrutura a resposta vem mais organizada;
Se solicitar comparação se tem uma maior profundidade da resposta;
Se solicitar evidências e fontes obtém uma maior confiabilidade no resultado
