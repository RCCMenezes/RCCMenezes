# Ronaldo Menezes

[English summary](#english-summary)

**Encontro problemas escondidos em dados e processos, e construo a solução.**

A tecnologia só tem valor quando resolve um problema de negócio. Trabalho em tecnologia desde os anos 80: comecei nos sistemas empresariais e hoje junto-lhes a Inteligência Artificial (IA) e os dados geográficos.

## O que faço

- **IA aplicada e previsão:** previsão de vendas, sistemas de recomendação, visão por computador e respostas de IA apoiadas em documentos.
- **Dados geográficos:** imagens de satélite, mapas e análise espacial, com mestrado em Ordenamento do Território e Sistemas de Informação Geográfica (Universidade NOVA de Lisboa).
- [**Process mining**](https://github.com/RCCMenezes/process-mining) (análise de processos a partir dos registos de eventos): sobretudo a fase de descoberta, para encontrar gargalos e deficiências, com bupaR e PM4Py.
- **Mainframe** (z/OS, iSeries, DB2, VSAM): análise e melhoria de desempenho. Ver a secção [Mainframe](#mainframe).

## Experiência

**MADER** (07/2026 – presente): Data Scientist & GeoAI Specialist

- Uso modelos públicos para identificar clientes em possível churn (que podem deixar de comprar).
- Faço previsão de séries temporais com o Chronos, um modelo público da Amazon.
- Desenvolvo agentes de IA com smolagents.

**Roundb, Innovation Consulting & Engineering** (07/2024 – 07/2026): mapeamento de superfícies de ruas em 6 cidades da Alemanha

- Extraí 500.000 imagens com coordenadas geográficas, a partir de dezenas de vídeos recolhidos nas ruas.
- Segmentei-as com o Mask2Former em asfalto, tijolo e relva.
- Treinei um Vision Transformer com milhares de imagens segmentadas, separadas em treino e teste, com precisão superior a 90 % nas imagens de teste.

**Interface gráfica para z/OS** (2007)

- Desenvolvi uma interface gráfica para gerir discos, ficheiros e catálogos no z/OS. Com ela venci, em conjunto com uma empresa, uma candidatura ao programa português de incentivos QREN-NITEC.

## Mainframe

Trabalhei na Fininvest de 1984 a 1988, onde fui coordenador de equipa (TSO, ROSCOE, JCL e VSAM).

- **Ao longo da carreira:** TSO, ROSCOE, JCL, VSAM, DB2, MAINVIEW, SMS e SMB.
- **Documentação de processos:** gerei mais de 10.000 fluxos de JCL (as instruções dos trabalhos em lote) com Graphviz, a partir do MAINVIEW, para esclarecer reinícios e corrigir desvios.
- **Desempenho:** um trabalho noturno passou de 2 horas para 15 minutos, só por retirar dois ficheiros que ainda não eram precisos.

## Projetos principais

> **Aviso:** estes repositórios reúnem aplicações que desenvolvi ao longo do tempo, algumas há vários anos, atualizadas e publicadas no GitHub em dezembro de 2026.

| Projeto | Que problema resolve |
|---|---|
| [**S-CHAIN**](https://github.com/RCCMenezes/S-CHAIN) | Quanto se vai vender nos próximos 6 meses, por armazém e por produto? Previsão com o modelo Chronos-2, da Amazon, testada em 4 períodos passados. Dados fictícios. |
| [**process-mining**](https://github.com/RCCMenezes/process-mining) | Onde é que um processo pára, e o que se deve fazer? Dois estudos em R, com bupaR: participações a uma seguradora (dados simulados) e licenças ambientais (dados reais, de um município anónimo). |
| [**churn-clientes**](https://github.com/RCCMenezes/churn-clientes) | Que clientes podem parar de comprar ou comprar menos, e porquê? Previsão a 6 meses com modelos públicos (CatBoost, LightGBM e Cox), comparada com regras simples. É mais útil a prever quem vai comprar menos do que quem vai parar. Dados fictícios. |
| [**SAM**](https://github.com/RCCMenezes/SAM) | Como recortar um objeto de uma imagem sem o contornar à mão? Basta um clique: o SAM (Segment Anything Model), um modelo público da Meta, encontra o contorno. Guarda o recorte e a máscara, que podem servir para treinar outro modelo. As imagens não saem do computador. |
| [**ukraine-osint-thermal-monitor**](https://github.com/RCCMenezes/ukraine-osint-thermal-monitor) | Que focos de incêndio na Ucrânia podem estar ligados a ataques? Cruza satélites da NASA com fontes públicas e ordena os focos por prioridade. São indícios para verificar, não provas. |
| [**gdal-studio**](https://github.com/RCCMenezes/gdal-studio) | Como tratar dados geográficos sem sair do navegador? Abre, converte, recorta e calcula imagens e mapas no próprio computador. |

## Contacto

[LinkedIn](https://www.linkedin.com/in/ronaldo-menezes-7800b911/)

## English summary

**I find problems hidden in data and processes, and I build the solution.**

Technology only has value when it solves a business problem. I have worked in IT since the 1980s, and I combine applied AI and forecasting, geographic data, [process mining](https://github.com/RCCMenezes/process-mining) (mainly discovery, with bupaR and PM4Py) and mainframe systems.

**Experience**

- **MADER** (07/2026 – present), Data Scientist & GeoAI Specialist: I use public models to identify customers at risk of churn, forecast time series with Chronos, a public model from Amazon, and develop AI agents with smolagents.
- **Roundb, Innovation Consulting & Engineering** (07/2024 – 07/2026): street surface mapping in 6 German cities. I extracted 500,000 geotagged images from dozens of street videos, segmented them with Mask2Former into asphalt, brick and grass, and trained a Vision Transformer on thousands of segmented images, split into training and test sets, with over 90% accuracy on the test images.
- **Graphical interface for z/OS** (2007): I developed a graphical interface to manage disks, files and catalogs on z/OS. With it, together with a company, I won an application to the Portuguese incentive programme QREN-NITEC.

**Mainframe**

I worked at Fininvest from 1984 to 1988, where I was a team coordinator (TSO, ROSCOE, JCL and VSAM).

- **Throughout my career:** TSO, ROSCOE, JCL, VSAM, DB2, MAINVIEW, SMS and SMB.
- **Process documentation:** I generated more than 10,000 JCL (batch job instructions) flow diagrams with Graphviz, from MAINVIEW, to clarify restarts and correct deviations.
- **Performance:** a nightly job went from 2 hours to 15 minutes, just by removing two files that were not needed yet.

**Projects**

> **Note:** these repositories bring together applications I developed over time, some of them several years ago, updated and published on GitHub in December 2026.

Main projects: [S-CHAIN](https://github.com/RCCMenezes/S-CHAIN) (six-month sales forecast by warehouse, on fictitious data), [process-mining](https://github.com/RCCMenezes/process-mining) (where a process stalls and what to do about it: insurance claims, simulated data, and environmental permits, real data from an anonymous municipality), [churn-clientes](https://github.com/RCCMenezes/churn-clientes) (which customers may stop buying or buy less, and why, using public models on fictitious data), [SAM](https://github.com/RCCMenezes/SAM) (one-click image cut-outs with Meta's public Segment Anything Model, running on your own computer), [ukraine-osint-thermal-monitor](https://github.com/RCCMenezes/ukraine-osint-thermal-monitor) (which fires in Ukraine may be linked to attacks) and [gdal-studio](https://github.com/RCCMenezes/gdal-studio) (geographic data in the browser).

Contact: [LinkedIn](https://www.linkedin.com/in/ronaldo-menezes-7800b911/)
