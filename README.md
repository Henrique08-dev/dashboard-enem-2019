# Impactos da Origem Social, Racial e Econômica no Desempenho do ENEM 2019

Análise interseccional dos microdados do ENEM 2019 (INEP), com dashboard em Power BI, versão interativa em HTML/CSS/JS e artigo científico com base em teorias sociológicas.

> A pergunta central: **o desempenho no ENEM é só mérito individual?** O projeto cruza cor/raça autodeclarada, renda familiar, tipo de escola e escolaridade dos pais, sempre em conjunto, e não de forma isolada.

**Autor:** Henrique Araujo | Analista de Dados | Business Intelligence

---

## Destaques dos resultados

- **70,79%** dos inscritos nas três menores faixas de renda (até R$ 1.497,00) são pretos, pardos ou indígenas (PPI).
- Candidatos brancos têm nota média de **546,43** contra **503,88** dos PPI: uma diferença de **42,54 pontos**.
- Em **nenhuma** das 17 faixas de renda a nota média de PPI alcança a dos brancos. Na faixa mais rica (acima de R$ 19.960,00), a diferença ainda é de **18,24 pontos**.
- A distância entre brancos em escola privada (**612,52**) e PPI em escola pública (**491,32**) é de **121 pontos**.
- A taxa de treineiros é de **15,86%** entre brancos e **7,40%** entre pretos.
- A maior diferença percentual entre brancos e PPI por estado está no Distrito Federal (**9,02%**).

> PPI = pretos, pardos e indígenas, conforme autodeclaração no ENEM.

---

## Arquivos disponíveis neste repositório

| Arquivo | Conteúdo |
|---|---|
| [Artigo_Analise_ENEM2019.pdf](https://github.com/Henrique08-dev/dashboard-enem-2019/blob/main/Artigo_Analise_ENEM2019.pdf) | Artigo científico completo: referencial teórico, metodologia, auditoria do modelo de dados, resultados e discussão. |
| [Resultados_Brutos_Projeto_Enem.pdf](https://github.com/Henrique08-dev/dashboard-enem-2019/blob/main/Resultados_Brutos_Projeto_Enem.pdf) | Resultados brutos de cada página do dashboard, organizados por visual e por segmentação de renda. |
| [Dashboard_ENEM_2019.pdf](https://github.com/Henrique08-dev/dashboard-enem-2019/blob/main/Dashboard_ENEM_2019.pdf) | Exportação das páginas do dashboard em Power BI. |

---

## Arquivos que não estão no repositório

A **base de dados** e o **dashboard em Power BI (.pbix)** não estão neste repositório por causa do tamanho dos arquivos. Os dois estão disponíveis para download no Google Drive:

| Arquivo | Download |
|---|---|
| Base de dados do ENEM 2019 | [Baixar no Google Drive](https://drive.google.com/file/d/1CxCvqNTnxanLrRQbNL3oDQ39wz7RwX8v/view?usp=drive_link) |
| Dashboard em formato .pbix | [Baixar no Google Drive](https://drive.google.com/file/d/1xbTuJ-XNm3UTHZPt5St_gjO6ERqMhFTW/view?usp=drive_link) |

Para abrir o arquivo `.pbix`, use o **Power BI Desktop** (Windows).

---

## Dashboard interativo

Para explorar os resultados sem instalar nada, acesse a versão interativa em HTML, CSS e JavaScript:

**[dashboard-enem-2019.netlify.app](https://dashboard-enem-2019.netlify.app/)**

---

## Estrutura do dashboard

| Página | Pergunta que responde |
|---|---|
| 1. Panorama Geral | Qual é a dimensão da desigualdade e como as etnias se distribuem pelas faixas de renda? |
| 2. O Abismo Racial | A brecha racial resiste mesmo nas rendas mais altas? |
| 3. A Escola como Amplificador | A escola privada reduz ou amplia a desigualdade? |
| 4. Dinheiro Resolve? | A renda, sozinha, elimina a diferença entre etnias? |
| 5. Mapa da Desigualdade | Como a desigualdade se distribui pelos estados? |

As Páginas 2 e 3 têm segmentação por classe de renda (A a E, conforme a divisão do IBGE).

---

## Como o projeto foi construído

- **Fonte:** Microdados do ENEM 2019 (INEP), com 5,1 milhões de inscritos.
- **Modelo de dados:** arquitetura dimensional em floco de neve (*snowflake*) no Power BI, com uma tabela fato de notas (cerca de 25,5 milhões de linhas, uma por candidato e área de prova) e dimensões de etnia, tipo de escola, renda, escolaridade e ocupação dos pais, entre outras.
- **Medidas DAX:** mais de 40 medidas, entre elas notas médias cruzadas, brechas absolutas e percentuais, índices de privilégio e vulnerabilidade acumulada e quartis para a distribuição das notas.
- **Auditoria técnica:** as medidas e os resultados foram validados diretamente sobre o modelo semântico. O detalhamento está na Seção 4 do artigo.
- **Versão interativa:** HTML, CSS e JavaScript, com gráficos em ECharts.

---

## Base teórica

O projeto dialoga com Pierre Bourdieu (capital econômico, cultural e social), François Dubet (crítica à meritocracia), Silvio Almeida (racismo estrutural), Florestan Fernandes (mito da democracia racial) e Kimberlé Crenshaw (interseccionalidade), além de dados do IBGE sobre desigualdades por cor ou raça.

---

## Limitações

- As análises mostram **associações**, e não relações de causa e efeito.
- O recorte é de **um único ano** (2019).
- Cor/raça é **autodeclarada**.
- O projeto não incorpora dados de **oferta escolar** (infraestrutura, corpo docente, investimento por aluno).

---

## Como citar

ARAUJO, Henrique. *Impactos da origem social, racial e econômica no desempenho do ENEM 2019: uma análise interseccional de dados à luz da Sociologia da Educação e das teorias raciais críticas*. 2026.
