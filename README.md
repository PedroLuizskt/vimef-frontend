
---

# romaneio-digital-vimef

**Sistema Serverless de Coleta, Cálculo e Visualização Dinâmica de Romaneios Florestais**

---

## Sumário

* [Resumo](https://www.google.com/search?q=%23resumo)
* [Objetivo Central](https://www.google.com/search?q=%23objetivo-central)
* [Motivação e Desafios](https://www.google.com/search?q=%23motiva%C3%A7%C3%A3o-e-desafios)
* [Diferenciais Arquiteturais](https://www.google.com/search?q=%23diferenciais-arquiteturais)
* [Arquitetura do Projeto](https://www.google.com/search?q=%23arquitetura-do-projeto)
* [Regras de Negócio e Matemática](https://www.google.com/search?q=%23regras-de-neg%C3%B3cio-e-matem%C3%A1tica)
* [Fluxo de Dados (Pipeline)](https://www.google.com/search?q=%23fluxo-de-dados-pipeline)
* [Requisitos e Execução](https://www.google.com/search?q=%23requisitos-e-execu%C3%A7%C3%A3o)
* [Reprodutibilidade e Segurança](https://www.google.com/search?q=%23reprodutibilidade-e-seguran%C3%A7a)
* [Referências](https://www.google.com/search?q=%23refer%C3%AAncias)
* [Autor](https://www.google.com/search?q=%23autor)
* [Licença](https://www.google.com/search?q=%23licen%C3%A7a)

---

## Resumo

Este repositório contém uma aplicação web *front-end* e *serverless* desenvolvida para digitalizar o fluxo de coleta, cálculo e apresentação de romaneios florestais (toras e lenha). O sistema é dividido em dois módulos independentes, porém comunicáveis via `JSON`:

1. **Preenchimento (Campo):** Ferramenta tática offline-first com persistência local para lançamento de diâmetros, cálculo de volume em tempo real e upload de fotos.
2. **Consulta Pública (Dashboard):** Visualizador de leitura gerado de forma estática, focado no cliente final, contendo KPIs, gráficos gerados com Chart.js e carrossel de fotos da supressão/pátio.

## Objetivo Central

A digitalização de romaneios florestais frequentemente esbarra na dependência de conectividade em campo e em planilhas sujeitas a erros de formatação. O objetivo deste projeto é fornecer uma **ferramenta de alta confiabilidade matemática e operacional**, que funcione 100% no navegador (sem necessidade de backend ou banco de dados), eliminando erros de digitação e padronizando a entrega visual dos dados ao cliente final através de um dashboard interativo.

## Motivação e Desafios

O desenvolvimento deste sistema foi motivado pela necessidade de conciliar **precisão biométrica** com as **práticas operacionais de campo**. Muitas planilhas comerciais simplificam fórmulas ou exigem dados completos (quatro medições de diâmetro por tora), o que nem sempre reflete a realidade do pátio de estocagem.

O desafio central superado foi a modelagem de um algoritmo em JavaScript capaz de ser **tolerante a vazios (missing data)**, interpretando dinamicamente quando uma peça florestal possui apenas uma medição na base e uma no topo, e adaptando o cálculo da fórmula de Smalian sem distorcer as médias matemáticas.

## Diferenciais Arquiteturais

| Aspecto | Abordagem |
| --- | --- |
| **Arquitetura Serverless** | 100% executado no lado do cliente (navegador). Não requer infraestrutura de nuvem, banco de dados ou APIs restritas. |
| **Offline-First** | O módulo de campo utiliza `localStorage` para salvamento assíncrono. Imune a perdas de conexão e crashes do navegador. |
| **Image Downscaling** | Processamento de imagens via HTML5 Canvas nativo, reduzindo fotos de campo (megabytes) para base64 ultra-leves (kilobytes) antes da exportação. |
| **Portabilidade JSON** | Todo o estado da obra (cabecalhos, arrays de dados e fotos) é serializado num único artefato `.json` de fácil tráfego (e-mail, WhatsApp). |
| **Integração Deploy** | A interface de consulta é preparada para receber injeção direta de dados, ideal para deploys estáticos no GitHub Pages ou provedores similares. |

## Arquitetura do Projeto

```text
romaneio-digital-vimef/
├── docs/                 # Diretório de build/deploy (GitHub Pages)
│   └── index.html        # Módulo de Consulta Pública (Visualização)
├── src/
│   ├── preenchimento.html # Módulo de Campo (Coleta e exportação JSON)
│   └── consulta.html      # Template base do módulo de consulta
├── examples/
│   └── romaneio_exemplo_2026.json # Payload gerado pelo sistema
└── README.md

```

## Regras de Negócio e Matemática

O coração do sistema é o motor de cálculo que opera nos *inputs* em tempo real. Foram implementadas fórmulas rigorosas para dois tipos de produto florestal:

### 1. Toras (Fórmula de Smalian Exata)

A aplicação implementa a demonstração algébrica simplificada da fórmula de Smalian, onde a divisão clássica por 2 (da média das áreas) e o divisor 4 (da área do círculo) são combinados matematicamente, assumindo a entrada de dados em **metros**:

$$Volume (m^3) = \frac{\pi \times (Dm_1^2 + Dm_2^2)}{8} \times C$$

**Tolerância a falhas:** O algoritmo calcula a média da base ($Dm_1$) e do topo ($Dm_2$) através da contagem dinâmica de campos preenchidos. Se apenas $D_1$ e $D_3$ forem inseridos, o sistema assume $Dm_1 = D_1$ e $Dm_2 = D_3$, mantendo o rigor matemático sem subestimar a cubagem ao dividir por zeros.

### 2. Lenha (Fator de Empilhamento)

Cálculo de volume estéreo (st) com suporte a múltiplas medições para obter dimensões médias (até 3 alturas e 2 larguras por pilha). A conversão volumétrica utiliza fator de empilhamento consolidado:


$$Volume (m^3) = Volume (st) \times 0.725$$

## Fluxo de Dados (Pipeline)

1. **Coleta (Campo/Escritório):** O operador abre `preenchimento.html` no navegador. Preenche cabeçalhos, lauda as peças e anexa imagens.
2. **Exportação:** O sistema compila o estado atual, converte imagens em `base64` (reduzidas) e baixa um payload `.json`.
3. **Injeção:** O administrador abre o código-fonte de `consulta.html`, substitui a variável `let DADOS = null;` pelo conteúdo estruturado do `.json`.
4. **Deploy:** O arquivo de consulta é feito commit para o ambiente de produção (ex: filial `gh-pages`), renderizando o dashboard instantaneamente para o cliente final.

## Requisitos e Execução

Por ser um projeto puramente estático baseado na tríade Web (HTML/CSS/JS), **não há necessidade de Node.js, Python ou servidores locais** para execução primária.

**Para uso de campo:**

1. Clone o repositório ou baixe os arquivos.
2. Dê duplo-clique no arquivo `preenchimento.html`. Ele rodará em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).

**Para Deploy (Consulta):**

1. Insira os dados recebidos do campo na variável `DADOS` no arquivo `consulta.html`.
2. Hospede em qualquer servidor de arquivos estáticos (GitHub Pages, Vercel, Netlify, AWS S3).

## Reprodutibilidade e Segurança

* **Privacidade nativa:** Nenhuma medição ou dado de cliente transita em redes ou servidores de terceiros no momento do preenchimento. Tudo ocorre na máquina local do engenheiro.
* **Backups de Sessão:** O script possui uma rotina assíncrona (`setInterval`) que grava o estado da aplicação no `localStorage` a cada 30 segundos. Atualizações acidentais da página (F5) não resultam em perda de dados.

## Referências

* Campos, J. C. C., & Leite, H. G. (2017). *Mensuração Florestal: Perguntas e Respostas* (5ª ed.). Editora UFV.
* Husch, B., Beers, T. W., & Kershaw, J. A., Jr. (2003). *Forest Mensuration* (4ª ed.). John Wiley & Sons.

## Autor

**Pedro Luiz R. Vaz de Melo**
Engenheiro Florestal e Cientista de Dados na EnvironBIT.

* GitHub: [@PedroLuizskt](https://github.com/PedroLuizskt)

