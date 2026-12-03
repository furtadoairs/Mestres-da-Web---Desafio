# 📍 Rastreador de Equipes

### Monitoramento geográfico e inteligência operacional com Power BI e SQL Server

## 📌 Sobre o projeto

O **Rastreador de Equipes** é um projeto desenvolvido por **Felipe Santana Carvalho Ribeiro Furtado e Matheus**, com o objetivo de aprimorar o acompanhamento e o controle de equipes de campo por meio da análise de dados de localização.

A solução utiliza informações geográficas, como latitude e longitude, para apresentar os registros de deslocamento das equipes em um dashboard interativo no Power BI.

O principal diferencial do projeto está no aproveitamento estratégico de dados que já existiam na estrutura de banco de dados, mas que não eram utilizados de maneira integrada para o acompanhamento operacional.

## 🎯 Objetivos

- Visualizar a localização geográfica das equipes.
- Acompanhar os registros de deslocamento.
- Identificar possíveis desvios de rota.
- Organizar as informações por equipe e regional.
- Melhorar o controle operacional das equipes terceirizadas.
- Fornecer informações para análises operacionais e financeiras.

## 🛠️ Tecnologias utilizadas

- **SQL Server:** consulta, extração e consolidação dos dados.
- **Power BI:** desenvolvimento do dashboard e visualização geográfica.
- **DAX:** criação de medidas e indicadores.
- **Power Query:** transformação e preparação dos dados.

## ⚙️ Funcionalidades

- Mapa geográfico com localização das equipes.
- Identificação das equipes e setores.
- Filtros por equipe, regional e período.
- Filtros de horário.
- Visualização dos registros de localização.
- Análise dos deslocamentos das equipes.

## 📊 Estrutura dos dados

O projeto utiliza as seguintes informações:

| Campo | Descrição |
|---|---|
| DeviceTimestamp | Data e hora do registro |
| Latitude | Coordenada geográfica |
| Longitude | Coordenada geográfica |
| SectorId | Identificação do setor |
| Equipe | Identificação da equipe |
| Nota | Identificação da ordem de serviço |

## 💡 Impacto e aplicação

A solução contribui para ampliar a visibilidade das operações em campo, permitindo analisar os deslocamentos realizados pelas equipes e identificar situações que merecem atenção.

Além do benefício operacional, as informações podem apoiar a gestão de contratos terceirizados, análises de produtividade e avaliações de custos.

## 🧪 Dados demonstrativos

Este repositório utiliza um dataset com **dados fictícios**, criado exclusivamente para demonstração e testes.

Nenhuma informação corporativa, localização real de equipes ou conexão com bancos de dados internos da empresa está incluída nesta versão pública.

## 👨‍💻 Desenvolvedores

- **Felipe Santana Carvalho Ribeiro Furtado**
- **Matheus**

Projeto desenvolvido como aplicação
