# Projeto-Ferramenta-de-Simulacao-de-Investimentos

📊 Simulador de Investimentos em Fundos Imobiliários

📌 Sobre o projeto

Este projeto consiste em uma planilha desenvolvida no Microsoft Excel
para simular investimentos em Fundos de Investimento Imobiliário (FIIs).

A ferramenta foi estruturada para permitir que o usuário informe valores
relacionados à sua realidade financeira e visualize projeções de
crescimento do patrimônio ao longo do tempo. Além da simulação dos
aportes, a planilha apresenta uma sugestão de distribuição dos
investimentos de acordo com diferentes perfis de investidor.

Embora o projeto tenha como foco os Fundos Imobiliários, sua estrutura
pode ser adaptada para outras situações que envolvam planejamento
financeiro, projeções, análise de cenários e distribuição de recursos.

🎯 Objetivo

O objetivo do projeto é criar uma ferramenta simples e automatizada que
facilite a visualização do impacto de aportes mensais, taxas de
rendimento e tempo de investimento sobre o patrimônio acumulado.

A proposta também é demonstrar, por meio do Excel, como fórmulas,
funções de pesquisa e organização de dados podem ser utilizadas para
transformar informações inseridas pelo usuário em uma simulação prática.

⚙️ Funcionalidades

Definição do salário do investidor;
Cálculo de uma sugestão de investimento mensal;
Definição do valor do aporte mensal;
Definição do período de investimento;
Definição da taxa de rendimento mensal;
Projeção do patrimônio acumulado;
Estimativa de dividendos mensais;
Simulação de diferentes períodos de investimento;
Comparação de cenários de 2, 5, 10 e 30 anos;
Seleção de perfil de investidor;
Distribuição do aporte mensal entre diferentes tipos de FIIs.

📈 Cenários de investimento

A planilha apresenta projeções para diferentes períodos:

Período   Finalidade da simulação

2 anos    Visualização de um cenário de curto prazo
5 anos    Visualização de um cenário de médio prazo
10 anos   Visualização de um cenário de longo prazo
30 anos   Visualização de um cenário de longo prazo ampliado

A comparação entre os períodos permite observar como o tempo e a
constância dos aportes podem influenciar o patrimônio projetado.

👤 Perfis de investidor

O projeto utiliza três perfis para definir diferentes estratégias de
distribuição:

Conservador
Moderado
Agressivo

A escolha do perfil altera automaticamente os percentuais sugeridos para
cada categoria de FII, utilizando uma planilha auxiliar como base para
os parâmetros.

🏢 Tipos de FII considerados

A distribuição dos investimentos contempla seis categorias:

Papel
Tijolo
Híbridos
FOFs (Fundos de Fundos)
Desenvolvimento
Hotelaria

A partir do perfil selecionado e do valor mensal definido para
investimento, a ferramenta calcula quanto seria destinado a cada
categoria de acordo com os percentuais cadastrados.

🧮 Recursos e fórmulas utilizados

O projeto utiliza recursos do Microsoft Excel para automatizar os
cálculos e atualizar os resultados conforme os parâmetros informados.

Entre os principais recursos utilizados estão:

FV --- utilizada para projeção do valor futuro dos investimentos;

VLOOKUP --- utilizada para buscar os percentuais correspondentes
ao perfil e ao tipo de FII selecionados;

Operações matemáticas para cálculo de aportes e dividendos
estimados;

SUM --- utilizada para totalização dos valores distribuídos;

Referências entre células e entre planilhas;

Organização de dados em uma planilha auxiliar para alimentar
automaticamente a simulação principal.

🗂️ Estrutura do projeto

O arquivo é composto por duas abas principais:

Simulação de Investimentos

É a interface principal da ferramenta. Nela são inseridos os parâmetros
da simulação e apresentados os resultados, incluindo patrimônio
acumulado, dividendos estimados, cenários e distribuição dos
investimentos.

Planilha auxiliar

Contém os parâmetros utilizados para relacionar cada perfil de
investidor aos respectivos tipos de FII e seus percentuais sugeridos.

Essa separação permite manter os dados de referência organizados e
facilita a atualização da ferramenta.

💡 Possíveis aplicações

Apesar de desenvolvido com foco na simulação de investimentos em FIIs, o
modelo pode ser adaptado para diferentes necessidades, como:

Planejamento financeiro pessoal;
Simulação de investimentos;
Projeção de patrimônio;
Planejamento de metas financeiras;
Comparação de cenários;
Distribuição de recursos entre categorias;
Estudos acadêmicos e demonstrações de conceitos financeiros;
Outras situações que utilizem projeções e análise de dados.

🛠️ Ferramenta utilizada

Microsoft Excel
