# Trabalho de Conclusão de Curso - BCC - IME-USP - 2026

# Visualizing Responsibility Distribution in the Linux Kernel Codebase

This project focuses on the development of an optimized visualization tool to map how responsibilities are shared within the Linux Kernel codebase.

## 👥 Authors
* **Guilherme Luiz Pereira de Almeida**
* **Rodrigo Dassie Paneto**
* **Supervisor:** Arthur Pilone Maia da Silva
* **Co-Supervisor:** Paulo Meirelles

---

## 📝 Abstract

Free/Libre and Open Source Software (FLOSS) projects often depend on a small number of contributors, and the departure of one of them can leave parts of a codebase without anyone who knows them. The Pony Factor measures this knowledge concentration for each file and directory of a repository, and a previous study by Pilone et al. presented it as an interactive treemap built with Plotly. That implementation, however, does not scale: as repositories grow, loading and every interaction become slower, reaching tens of seconds on the largest repositories of the sample. This work presents a new implementation of the visualization, built with Flask and D3.js, designed so that its rendering cost depends on what is visible rather than on the size of the repository. It draws only the tiles that can be seen, renders them progressively, and caches both the data and the layouts, while also adding search and preserving the proportions between directories and their contents. Both implementations were compared on ten repositories, from 965 to about 420 thousand nodes. The new implementation loads every repository in under 2.5 s and completes drill-down and zoom-out in under one second on all of them, meeting the response-time limits that the reference implementation fails on seven of the ten repositories. Finally, the new treemap was integrated into DUKS, a public dashboard of Linux kernel development statistics.

**Keywords:** Knowledge Concentration. Treemaps. Free/Libre and Open Source Software. Pony Factor.

## 📝 Resumo

Projetos de Software Livre e de Código Aberto (FLOSS, do inglês Free/Libre and Open Source Software) frequentemente dependem de um pequeno número de contribuidores, e a saída de um deles pode deixar partes do código sem ninguém que as conheça. O Pony Factor mede essa concentração de conhecimento para cada arquivo e diretório de um repositório, e um estudo anterior de Pilone et al. o apresentou como um treemap interativo construído com Plotly. Essa implementação, no entanto, não escala: à medida que os repositórios crescem, o carregamento e cada interação ficam mais lentos e chegam a dezenas de segundos nos maiores repositórios da amostra. Este trabalho apresenta uma nova implementação da visualização, construída com Flask e D3.js, projetada para que seu custo de renderização dependa do que está visível, e não do tamanho do repositório. Ela desenha apenas os blocos que podem ser vistos, renderiza-os de forma progressiva e armazena em cache tanto os dados quanto os layouts. Além disso, adiciona busca e preserva as proporções entre os diretórios e seu conteúdo. As duas implementações foram comparadas em dez repositórios, de 965 a cerca de 420 mil nós. A nova implementação carrega todos os repositórios em menos de 2,5 s e conclui as operações de drill-down e zoom-out em menos de um segundo em todos eles. Com isso, atende aos limites de tempo de resposta que a implementação de referência não cumpre em sete dos dez repositórios. Por fim, o novo treemap foi integrado ao DUKS, um painel público de estatísticas sobre o desenvolvimento do kernel Linux.

**Palavras-chave:** Concentração de Conhecimento. Treemaps. Software Livre. Pony Factor.

---

## 📂 Resources

* [📄 Project Proposal (PDF)](pdfs/proposal.pdf)
* [📘 Final Monograph (PDF)](pdfs/final_monograph_1.pdf)
* [💻 Source Code](https://github.com/rodrigo271113/tcc-dev)
