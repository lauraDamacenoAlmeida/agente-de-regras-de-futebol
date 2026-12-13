# ⚽ Agente de IA — Regras do Futebol com RAG

Um agente inteligente desenvolvido para responder dúvidas sobre as regras do futebol, utilizando **Retrieval-Augmented Generation (RAG)** e como fonte de conhecimento as regras e documentações da Federação Paulista de Futebol (FPF).

O projeto foi desenvolvido como parte dos estudos em Inteligência Artificial Generativa, com base nos conhecimentos adquiridos em um curso da Alura.

## 🎯 Sobre o projeto

Já teve alguma dúvida sobre uma regra do futebol e precisou procurar em diferentes páginas para encontrar a resposta?

Este projeto propõe uma solução para esse problema: um agente de IA capaz de responder perguntas sobre regras do futebol a partir de uma base de conhecimento específica.

Em vez de depender exclusivamente do conhecimento prévio de um modelo de linguagem, o agente utiliza uma abordagem RAG para recuperar informações relevantes da documentação de referência e utilizá-las como contexto na elaboração das respostas.

**Objetivo:** desenvolver um assistente especializado em regras do futebol, capaz de interpretar perguntas em linguagem natural e fornecer respostas contextualizadas com base nos documentos disponibilizados.

## 💡 Como funciona?

O projeto utiliza uma arquitetura RAG (*Retrieval-Augmented Generation*), que combina mecanismos de recuperação de informações com modelos de linguagem.

O fluxo geral funciona da seguinte maneira:

1. **Base de conhecimento:** documento contendo as regras do futebol são utilizados como fonte de informação.
2. **Processamento dos documentos:** o conteúdo é extraído, tratado e dividido em pequenos trechos (*chunks*).
3. **Vetorização:** os trechos são transformados em representações numéricas (*embeddings*).
4. **Recuperação de contexto:** quando o usuário faz uma pergunta, o sistema busca os trechos semanticamente mais relevantes.
5. **Geração da resposta:** o modelo de linguagem recebe a pergunta e o contexto recuperado para formular uma resposta.


## 📚 Fonte de conhecimento

A base de conhecimento utilizada no projeto é composta pelo documento oficial de regras relacionados às regras do futebol paulista, tendo como referência materiais da Federação Paulista de Futebol (FPF).

A qualidade das respostas está diretamente relacionada à qualidade, abrangência e atualização dos documentos utilizados na construção da base.

## 🚀 Como executar

1. Clone este repositório:

```bash
git clone [URL_DO_REPOSITORIO]
```

2. Acesse a pasta do projeto:

```bash
cd [NOME_DO_PROJETO]
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Configure as variáveis de ambiente necessárias, conforme indicado no arquivo `.env.example`.

5. Abra e execute o notebook:

```bash
jupyter notebook
```

## 🧪 Testes e validação

O agente pode ser avaliado a partir de perguntas relacionadas às regras do futebol, observando aspectos como:

- Relevância do contexto recuperado.
- Coerência e precisão das respostas.
- Aderência às informações presentes nos documentos.
- Capacidade de reconhecer quando não há informações suficientes para responder.

## 📌 Possíveis melhorias

- Implementar mecanismos de avaliação da qualidade do RAG.
- Aprimorar a estratégia de divisão dos documentos (*chunking*).
- Experimentar diferentes modelos de embeddings.
- Comparar estratégias de recuperação de contexto.
- Expandir a base de conhecimento com documentos adicionais.
- Criar uma interface para facilitar a interação com o agente.

## 📖 Aprendizados

Este projeto foi uma oportunidade de explorar, na prática, conceitos de Inteligência Artificial Generativa, especialmente a arquitetura RAG e sua aplicação na construção de agentes especializados.

Mais do que gerar respostas, a proposta é utilizar uma base de conhecimento de domínio específico para tornar as respostas mais contextualizadas e fundamentadas em documentação de referência.

---

**Projeto desenvolvido para fins educacionais e de aprendizado em IA Generativa.**

As respostas do agente não substituem a consulta aos regulamentos oficiais e documentos vigentes das entidades responsáveis pelo futebol.
