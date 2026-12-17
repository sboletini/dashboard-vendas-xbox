# 🎮 Dashboard de Vendas Xbox | Excel

Projeto desenvolvido para o desafio **Criando um Dashboard de Vendas do Xbox**, da **DIO**. O objetivo é transformar uma base de registros de assinaturas em indicadores e gráficos claros para apoiar a análise de resultados.

## 📁 Arquivos

- `dashboard_xbox.xlsx`: dashboard concluído, base organizada, cálculos e instruções.
- `base_original.xlsx`: arquivo de referência fornecido para o desafio, preservado sem alterações.
- `README.md`: documentação do projeto.

## 📊 Indicadores

- **Faturamento total:** soma do campo `Total Value`, em R$.
- **Assinaturas:** contagem de registros de assinaturas da base.
- **Ticket médio:** faturamento dividido pelo número de registros.
- **Cupons concedidos:** soma do campo `Coupon Value`.
- **Faturamento por plano:** Core, Standard e Ultimate.
- **Renovação automática:** faturamento segmentado por `Yes` e `No`.
- **Evolução mensal:** agrupamento por mês da data de início.

A base disponibilizada possui **295 registros** com datas de início em **2024**, e o faturamento total de referência é **R$ 7.633,00**. São informações do material didático, não números oficiais de vendas da Microsoft.

## 🧰 Tecnologias

- Microsoft Excel (`.xlsx`)
- Fórmulas `SOMA`, `SOMASE`, `SOMASES`, `CONT.SE`, `CONT.SES` e operações equivalentes usadas no arquivo
- Gráficos de barras, rosca e linha
- Validação de dados para filtragem por periodicidade da assinatura

## ▶️ Como reproduzir e explorar

1. Baixe `dashboard_xbox.xlsx` e abra com o **Microsoft Excel**.
2. Na aba **Dashboard**, visualize os indicadores gerais.
3. Na célula **F7**, escolha `Todos`, `Monthly`, `Quarterly` ou `Annual` para atualizar os indicadores e gráficos.
4. Consulte **Base de dados** para visualizar os registros, **Análises** para os cálculos e **Leia-me** para as definições.
5. Para usar dados novos, substitua os registros da base e **ajuste os intervalos das fórmulas** caso o número de linhas mude. Abra/recalcule no Excel para atualizar os gráficos.

## 🗂️ Estrutura do arquivo

| Aba | Função |
| --- | --- |
| Dashboard | KPIs, seletor de periodicidade e gráficos |
| Base de dados | Registros originais, com coluna auxiliar de mês |
| Análises | Cálculos por plano, renovação e mês |
| Leia-me | Notas de uso e definições |

## ⚠️ Premissas

- Trata-se de dados do desafio da DIO; nenhuma informação é apresentada como relatório financeiro oficial.
- **Assinaturas** significa registros da planilha, não assinantes ativos em uma data específica.
- A série mensal usa a **data de início da assinatura**, não o momento de reconhecimento contábil da receita.
- O filtro da célula F7 atua sobre a coluna `Subscription Type` da base.

## 📤 Entrega na DIO

1. Crie um repositório público no GitHub, por exemplo, `dashboard-vendas-xbox`.
2. Envie este `README.md`, `dashboard_xbox.xlsx` e `base_original.xlsx`.
3. Copie o endereço do repositório e entregue-o na plataforma da DIO.
