# Pedro Christo Reis

**Analista de dados** · Python, SQL, Power BI e Excel, usando IA como ferramenta de trabalho · Porto Alegre, RS

Estudei Antropologia na UFSC (2011 a 2016, sem concluir) e venho do empreendedorismo, como autônomo na Kombuchas La Pacha. Hoje trabalho como analista de dados freelance: desenvolvi o painel de metas de vendas usado pela gestão de uma franqueada de cosméticos com 10 lojas.

Meus projetos partem de uma pergunta de negócio, usam dados oficiais e terminam em recomendações, com cada número conferido contra a fonte.

*Data analyst coming from entrepreneurship. End-to-end projects with Brazilian public data: Python, SQL, Power BI and Excel. Open to on-site, hybrid and remote roles.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pedro%20Christo%20Reis-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pedro-christo-reis-9001b62b4/)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL%20e%20DuckDB-336791?style=flat&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![D3.js](https://img.shields.io/badge/D3.js-F9A03C?style=flat&logo=d3dotjs&logoColor=white)

---

## Projetos em destaque

### [Quem usa IA no Brasil: a IA se espalha rápido, mas de forma desigual](https://github.com/pedrodalapacha/quem-usa-ia-no-brasil)

[![Relatório Power BI: quem usa IA no Brasil](https://raw.githubusercontent.com/pedrodalapacha/quem-usa-ia-no-brasil/main/docs/img/painel_tela1_introducao.png)](https://github.com/pedrodalapacha/quem-usa-ia-no-brasil)

**Pergunta:** quanto cresce o uso de IA no Brasil, e para quem?

- O Brasil está acima da média mundial no uso de IA (**20,2% contra 18,8%**), mas no meio da América Latina. Dentro do país, **escolaridade e idade** são o que mais separa quem usa de quem não usa: com o resto do perfil igual, ter curso superior soma **+28 pontos** na chance de usar. Nas empresas, o uso subiu de **12,9% para 17,5%** em um ano e chega a **49,5%** nas grandes.
- Microdados da **TIC Domicílios 2025 e da TIC Empresas 2024–2025** (Cetic.br) e dados da **Microsoft AI Diffusion**. As tabelas oficiais são reproduzidas até a **4ª casa decimal**.
- Margens de erro com **200 pesos de réplica**, e **regressão logística** com efeitos marginais e correção para múltiplos testes.
- Relatório em **Power BI** com 6 telas, gerado por script (PBIP), com [PDF](https://github.com/pedrodalapacha/quem-usa-ia-no-brasil/blob/main/docs/painel_quem_usa_ia.pdf) para quem não tem Power BI.

`Python` `pandas` `statsmodels` `DuckDB` `SQL` `Excel` `Power BI (PBIP)` `amostragem complexa`

### [Emprego no RS depois da enchente de 2024](https://github.com/pedrodalapacha/emprego-rs-pos-enchente)

[![Relatório Power BI: o choque no emprego](https://raw.githubusercontent.com/pedrodalapacha/emprego-rs-pos-enchente/main/powerbi/design/previas/tela_01_choque.png)](https://github.com/pedrodalapacha/emprego-rs-pos-enchente)

**Pergunta:** qual foi o impacto da enchente de maio de 2024 no emprego com carteira do RS, e quanto tempo levou a recuperação?

- O RS perdeu **30,6 mil empregos com carteira** em maio e junho de 2024. Nos 43 municípios mais atingidos, a perda a mais durou dois meses; no fim de 2025, eles tinham crescido tanto quanto os demais. A exceção é alojamento e alimentação.
- Microdados do **Novo CAGED e da RAIS**, carregados num **PostgreSQL em Docker**. A carga bate com a série oficial do MTE em **57 de 57 meses**.
- **Diferença em diferenças** com testes de robustez e uma enchente falsa (placebo) para mostrar que o método não inventa efeito.
- Relatório em **Power BI** com 8 páginas, cada uma com a conclusão no título.

`Python` `polars` `PostgreSQL` `Docker` `pytest` `Power BI (PBIP)` `inferência causal`

### [Pix no Brasil (2020 a 2026): o que ele substituiu e para onde cresce](https://github.com/pedrodalapacha/pix-brasil-analise)

[![Dashboard Power BI do Pix: visão geral](https://raw.githubusercontent.com/pedrodalapacha/pix-brasil-analise/main/docs/img/powerbi_01_visao_geral.png)](https://github.com/pedrodalapacha/pix-brasil-analise)

**Pergunta:** quanto o Pix cresceu e quais meios de pagamento ele substituiu?

- O Pix já responde por **56% das transações de pagamento** do país. Substituiu principalmente o dinheiro e as transferências antigas, estagnou o cartão de débito e não freou o crédito.
- Coleta pela **API de dados abertos do Banco Central**, consultas em **DuckDB** com CTE e window functions, notebook com nove perguntas e planilha em Excel.
- Dashboard em **Power BI** com modelo estrela (7 fatos, 6 dimensões), 37 medidas DAX e 6 páginas.

`Python` `API` `DuckDB` `SQL` `Excel` `Power BI` `DAX`

### [Painel de metas de vendas para uma rede de franquias](https://github.com/pedrodalapacha/painel-metas-vendas-franquias)

[![Painel de metas: meta diária](https://raw.githubusercontent.com/pedrodalapacha/painel-metas-vendas-franquias/main/docs/img/01_meta_diaria.png)](https://painel-metas-vendas-franquias.vercel.app)

Versão de portfólio do painel que desenvolvi como freelancer e que a gestão de uma franqueada com 10 lojas usa no dia a dia. Mostra quanto cada loja precisa vender por dia para fechar a meta, com previsão do fechamento do ano em três cenários, testada nos meses passados. Nesta versão, os dados são fictícios. **[Abrir o painel ao vivo](https://painel-metas-vendas-franquias.vercel.app)**

`JavaScript` `D3.js` `Python` `Vercel`

---

## Outros projetos

| Projeto | O que é | Ferramentas |
|---|---|---|
| [Dashboard de vendas Xbox Game Pass](https://github.com/pedrodalapacha/Dashboard-Excel-Xbox) | Dashboard de assinaturas com tabelas e gráficos dinâmicos e segmentação | Excel |
| [Simulador de investimentos em FIIs](https://github.com/pedrodalapacha/simulador-investimentos-fii) | Projeção de patrimônio e divisão de aportes por perfil de investidor | Excel (VF, PROCV com chave composta) |
| [Declare Fácil](https://github.com/pedrodalapacha/declare_facil) | Agregador de dados para a declaração do Imposto de Renda | Excel |

---

## Como eu trabalho

- **Pergunta de negócio primeiro**, recomendação no final.
- **Todo número conferido** contra a fonte oficial antes de entrar num gráfico.
- **Limitações escritas**, não escondidas: o que os dados não permitem afirmar.
- **Reprodutível**: qualquer pessoa roda o projeto do zero seguindo o README.
- **IA como ferramenta**, com uso documentado e resultados validados à mão.

📫 [LinkedIn](https://www.linkedin.com/in/pedro-christo-reis-9001b62b4/)
