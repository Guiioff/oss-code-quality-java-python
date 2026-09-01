# Pacote de Reprodutibilidade - Avaliação de Qualidade de Código em OSS

Este repositório contém o dataset, arquivos de configuração e scripts de análise utilizados no artigo:

**"Avaliação de Qualidade de Código em Projetos Open Source"**

O objetivo deste pacote é garantir transparência metodológica e permitir a reprodução integral das análises estatísticas e figuras apresentadas no estudo.

## 📊 Dataset

O dataset utilizado na pesquisa está disponível em:

```
data/resultados_metricas.csv
```

Ele contém métricas coletadas de 122 projetos Open Source (Java e Python), incluindo:

- Linguagem
- Linhas de Código (LOC)
- Número de Contribuidores
- Duplicação de Código (%)
- Code Smells
- Code Smells por HLOC
- Bugs
- Bugs por HLOC
- Débito Técnico (minutos)
- Débito Técnico por HLOC (minutos)
- Quality Gate
- Violações PMD / Issues Prospector (Total)
- Violações/ Issues por HLOC
- Nota de Confiabilidade
- Nota de Segurança
- Nota de Manutenibilidade

Quando aplicável, as métricas foram normalizadas por 100 linhas de código (HLOC), conforme descrito no artigo.

## 🛠️ Ambiente de Análise Estática

A análise estática foi realizada utilizando:

- SonarQube (perfil padrão "Sonar Way")
- PMD (configuração padrão)
- Prospector (configuração padrão)

Para o PMD (projetos Java) e o Prospector (projetos Python), foram utilizadas as configurações padrão disponibilizadas pelas próprias ferramentas, sem ativação ou desativação manual de regras adicionais.

O arquivo de configuração do SonarQube utilizado no estudo está disponível em:

```
sonar/config_sonar.json
```

Para executar o SonarQube localmente em conjunto com banco de dados, execute:

```Bash
cd docker
docker compose up -d
```

## 📈 Cálculo das Correlações e Geração dos Heatmaps

O notebook:

```
notebooks/analise_reprodutibilidade.ipynb
```

contém o script responsável por:

- Carregar o dataset consolidado;
- Realizar a limpeza e preparação das métricas;
- Calcular as correlações de Pearson;
- Gerar os heatmaps apresentados no artigo.

## 📌 Escopo do Repositório

Este repositório disponibiliza:

- O dataset consolidado utilizado nas análises;
- As configurações das ferramentas de análise estática;
- O notebook responsável pelo cálculo das correlações e geração das visualizações.

A coleta original das métricas foi realizada previamente utilizando as ferramentas descritas no artigo. O repositório não executa automaticamente a coleta das métricas nos repositórios Open Source analisados.

## 📖 Citação

Caso utilize este dataset ou o material disponibilizado neste repositório, favor citar:

> PEREIRA, Guilherme; ALBUQUERQUE, Matheus; FERREIRA, Victor; SILVA, Gabriel; SANTOS, Jonas; RITO, Pedro. **Avaliação de Qualidade de Código em Projetos Open Source**. *Anais do Computer on the Beach*, v. 17, p. 473–480, 2026. DOI: [10.14210/cotb.v17.p473-480](https://doi.org/10.14210/cotb.v17.p473-480).

**Artigo:** https://periodicos.univali.br/index.php/acotb/article/view/22273
