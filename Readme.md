
# 🩺 Triagem ADH

![Status](https://img.shields.io/badge/Status-Em%20Produção-2ea44f?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.1-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Prod-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

## 📑 Índice

- [Descrição do projeto](#descrição-do-projeto)
- [Contexto da Ação](#contexto-da-ação)
- [Regras de Negócio e Controle de Acesso](#-regras-de-negócio-e-controle-de-acesso)
- [Funcionalidades](#-funcionalidades)
- [Status e Ambientes Disponíveis](#-status-e-ambientes-disponíveis)
- [Organização e Fluxo de Branches](#-organização-e-fluxo-de-branches)
- [Perspectivas de evolução](#-perspectivas-de-evolução)
- [Arquitetura](#-arquitetura)
- [Segurança e privacidade](#-segurança-e-privacidade)
- [Screenshots](#-screenshots)
- [Setup](#-setup)
- [Considerações finais](#considerações-finais)

## Descrição do projeto

O **Triagem ADH** é um sistema desenvolvido para auxiliar no cadastro e na triagem dos participantes da *Ação Comunitária de Educação e Conscientização do Diabetes*, promovida pela Associação de Diabéticos e Hipertensos de Vitória da Conquista. A aplicação permite o registro de medições de glicemia e pressão arterial, observações clínicas, além da geração de estatísticas e relatórios em PDF a partir dos dados coletados.

## Contexto da Ação

Durante a ação comunitária, os dados coletados também foram utilizados para identificar participantes que necessitavam de acompanhamento pela associação, considerando condições de saúde previamente informadas e medições de glicemia e pressão arterial que demandassem atenção.

A ADH desenvolve um trabalho social voltado à promoção da saúde, à educação em diabetes e ao apoio a pessoas que enfrentam dificuldades no acesso a um atendimento de saúde adequado.

## 🔐 Regras de Negócio e Controle de Acesso

Para garantir agilidade durante os eventos e preservar a integridade dos dados coletados, o sistema adota dois fluxos de acesso:

- **Fluxo público (sem autenticação):** permite que participantes e operadores voluntários acessem diretamente o formulário para cadastrar participantes e registrar medições, sem a necessidade de realizar login.
- **Fluxo restrito (autenticado):** o acesso ao painel de estatísticas, à visualização dos registros consolidados e à exportação de relatórios em PDF é restrito a usuários autenticados, destinados à equipe administrativa da associação.


## ⚙️ Funcionalidades 

- **Cadastro de participantes:** registro dos participantes e de suas informações de saúde coletadas durante a ação.
- **Geração de estatísticas:** consolidação e apresentação dos dados registrados, auxiliando na análise das informações coletadas.
- **Exportação de relatórios em PDF:** geração de documentos contendo os registros e as estatísticas da triagem. 
  - 📄 [Visualizar modelo de relatório](docs/Relatorio%20Exemplo.pdf)
 
    
## 🌐 Status e Ambientes Disponíveis

O sistema possui dois ambientes independentes, permitindo a utilização oficial pela associação e a exploração pública de suas funcionalidades.

| Ambiente | Hospedagem | Banco de Dados | Finalidade |
| :--- | :--- | :--- | :--- |
| **Produção** | Vercel | PostgreSQL (Neon) | Uso oficial pela equipe da ADH Conquista, com armazenamento dos dados operacionais. |
| **Demonstração** | Render | SQLite | Ambiente público destinado à exploração e avaliação das funcionalidades, sem interferência na base oficial. |

🔗 **[Acessar versão demonstrativa](https://adh-triagem.onrender.com)**

> **🔑 Acesso e comportamento da demonstração:**
> - **Credenciais de teste:** Usuário `admin` | Senha `admin`
> - **Tempo de carregamento:** Como esta instância está hospedada no plano gratuito do Render, a aplicação entra em modo de suspensão após períodos de inatividade. O primeiro acesso pode levar alguns segundos enquanto uma tela de espera da plataforma inicializa o servidor.
> - **Persistência e dados fictícios:** Os registros exibidos foram gerados artificialmente apenas para visualização. Por utilizar um banco SQLite embarcado em infraestrutura efêmera, **quaisquer dados inseridos durante os testes não são salvos permanentemente** e serão descartados quando o servidor reiniciar. Não insira informações reais ou pessoais.
> **Observação:** Os dados disponibilizados na versão demonstrativa são fictícios e foram gerados com auxílio de inteligência artificial, não correspondendo a registros reais de participantes.

> **Limitações da demonstração:** A instância demonstrativa destina-se exclusivamente à exploração das funcionalidades do sistema. Por se tratar de um ambiente de demonstração hospedado em infraestrutura que pode apresentar limitações de disponibilidade e persistência, os dados registrados durante os testes não devem ser considerados permanentes. A demonstração não deve ser utilizada para armazenar informações pessoais ou dados reais de saúde.

## 🌿 Organização e Fluxo de Branches

O repositório utiliza uma organização de branches para separar o desenvolvimento contínuo, a versão oficial de produção e o ambiente de demonstração.

- **`dev` — Desenvolvimento:** branch destinada ao desenvolvimento contínuo, recebendo novas funcionalidades, correções e melhorias antes de sua integração à versão principal.
- **`main` — Produção:** branch principal e estável do projeto, contendo o código validado e utilizado no ambiente oficial, hospedado na Vercel e integrado ao PostgreSQL (Neon).
- **`demo` — Demonstração:** branch destinada à configuração do ambiente público de demonstração, utilizando SQLite e hospedagem no Render. Mantém as funcionalidades da aplicação com adaptações específicas de infraestrutura.

## 🚀 Perspectivas de evolução

O sistema encontra-se em produção, mas seu desenvolvimento prevê futuras expansões para atender às novas necessidades da ADH. A evolução do software dependerá de um levantamento e refinamento dos requisitos, visando ampliar as funcionalidades e apoiar outras atividades da associação.

Entre as possíveis áreas de expansão, destacam-se:

- **Gerenciamento de associados:** organização de informações de contato, condições de saúde e tratamentos dos associados.
- **Gerenciamento de insumos:** controle dos insumos recebidos por meio de doações e de sua distribuição aos associados que necessitam.
- **Gerenciamento de eventos:** organização das informações referentes aos eventos promovidos pela associação, incluindo participantes e triagens realizadas.
- **Gerenciamento de triagens:** acompanhamento das triagens realizadas pelos associados, permitindo o registro e a consulta de medições e a observação da evolução de seus indicadores de saúde.

## 🏛️ Arquitetura

O sistema foi construído sobre o padrão **MVT (Model-View-Template)** do Django, estruturado em módulos independentes para autenticação, triagem e geração de relatórios, com isolamento completo entre os bancos de dados de produção (PostgreSQL) e demonstração (SQLite).

📄 **[Ver documentação completa da arquitetura](docs/ARCHITECTURE.md)** *(estrutura de diretórios, topologia de ambientes e decisões técnicas)*.
## 🔐 Segurança e privacidade

Por lidar com informações relacionadas à saúde, o sistema considera a proteção e a privacidade dos dados como aspectos importantes de seu desenvolvimento e utilização.

- **Separação de ambientes:** a versão demonstrativa é independente do ambiente de produção, evitando interferência nos dados operacionais da associação.
- **Controle de acesso:** o acesso às funcionalidades administrativas e aos registros é restrito por autenticação.
- **Dados demonstrativos:** a versão pública utiliza dados fictícios, não sendo destinada ao armazenamento de informações reais de participantes.
- **Privacidade dos dados:** informações relacionadas à saúde exigem cuidados específicos quanto ao acesso, armazenamento e utilização, considerando os princípios de privacidade e proteção de dados.

## 📸 Screenshots

*As capturas de tela a seguir foram realizadas a partir da versão demonstrativa do sistema.*

### Tela de login

![Tela de login](docs/images/Login.jpeg)

### Tela de cadastro

![Tela de cadastro](docs/images/Cadastro.jpeg)

### Tela de relatórios

![Tela de relatórios](docs/images/Relatorios.jpeg)

## 💻 Setup

### 1. Clonar o repositório

```bash
git clone https://github.com/Nuillexe/adh-triagem.git
cd adh-triagem
```

### 2. Configurar as variáveis de ambiente

Copie o arquivo de exemplo de variáveis de ambiente e configure os valores necessários para a execução local.

```bash
cp .env.example .env
```

### 3. Acessar o diretório da aplicação

```bash
cd dia14
```

### 4. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 5. Aplicar as migrações

```bash
python manage.py migrate
```

### 6. Executar o servidor local

```bash
python manage.py runserver
```

Após iniciar o servidor, a aplicação estará disponível localmente em:

http://127.0.0.1:8000/

## Considerações finais

O Triagem ADH representa uma iniciativa de aplicação da tecnologia em apoio às atividades sociais e de saúde desenvolvidas pela Associação de Diabéticos e Hipertensos de Vitória da Conquista. Além de auxiliar na organização dos dados coletados durante a ação comunitária, o projeto estabelece uma base para futuras melhorias e digitalização de outros processos da associação, acompanhando suas necessidades e possibilidades de expansão.
