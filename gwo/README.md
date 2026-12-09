# Grey Wolf Optimizer: Fundamentos, Aplicações e Exemplo Prático

Artigo no formato SBC sobre o Grey Wolf Optimizer (GWO), preparado como seminário da disciplina **Pesquisa e Ordenação** (UTFPR, Santa Helena).

> **Este é um estudo teórico e de revisão.** O artigo explica o método e o ilustra com um exemplo didático feito à mão (a função esfera com cinco lobos). **Não há implementação do GWO nem experimentos neste trabalho**, e por isso esta pasta não tem código nem resultados medidos. A implementação e a comparação com PSO e Differential Evolution aparecem no artigo apenas como trabalho futuro.

## Resumo

O Grey Wolf Optimizer (GWO) é uma metaheurística populacional inspirada na hierarquia social e no comportamento de caça dos lobos cinzentos. Proposto por Mirjalili, Mirjalili e Lewis em 2014, o método representa soluções candidatas como lobos e conduz o processo de busca por meio dos indivíduos alfa, beta, delta e omega. Este artigo apresenta a origem, os objetivos, o principal uso, as áreas de pesquisa, os problemas resolvidos e um exemplo prático do GWO. A discussão também relaciona o GWO a outros métodos de otimização, como Particle Swarm Optimization e Differential Evolution, e destaca a importância da avaliação comparativa em razão do Teorema No Free Lunch. O estudo indica que o GWO é utilizado principalmente em otimização contínua e possui aplicações em projetos de engenharia, seleção de atributos, escalonamento, sistemas de energia e aprendizado de máquina. Como exemplo prático, descreve-se a aplicação do GWO na minimização de uma função objetivo simples, ilustrando os conceitos de exploração, explotação e atualização de posições orientada por líderes.

**Palavras-chave:** Grey Wolf Optimizer; metaheurísticas; inteligência de enxames; otimização; algoritmos bioinspirados.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [`artigo-gwo.pdf`](artigo-gwo.pdf) | Artigo compilado |
| [`main.tex`](main.tex) | Fonte LaTeX |
| [`referencias_gwo.bib`](referencias_gwo.bib) | Referências do artigo (BibTeX) |
| [`base_referencias_gwo.csv`](base_referencias_gwo.csv) | Base de referências usada na pesquisa, com tema, contribuição e status de cada fonte |
| `sbc-template.sty`, `sbc.bst` | Modelo e estilo bibliográfico da SBC |

## Compilar

Com uma distribuição TeX (TeX Live ou MiKTeX), dentro desta pasta:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Autor: Gustavo Romagnoli Mazur.
