# 🏛️ Arquitetura do Sistema — Triagem ADH

Este documento detalha as decisões arquiteturais, a topologia de ambientes, a estrutura de diretórios e a pilha tecnológica do **Triagem ADH**, sistema desenvolvido para otimizar o fluxo de triagem, cadastramento e geração de relatórios da Associação de Doentes e Hipertensos (ADH) de Vitória da Conquista.

---

## 1. Visão Geral e Padrão Arquitetural

O sistema foi construído sobre o framework **Django**, adotando o padrão arquitetural **MVT (Model-View-Template)**:

* **Model:** Camada de abstração e persistência de dados via Django ORM, garantindo integridade referencial, validações e isolamento contra *SQL Injection*.
* **View:** Camada de regras de negócio e controle de fluxo, responsável pelo processamento das requisições, controle de permissões e geração de documentos.
* **Template:** Camada de apresentação, renderizando interfaces responsivas e dinâmicas para os operadores e administradores da associação.

---

## 2. Topologia de Ambientes (Multi-Environment)

Para conciliar a necessidade de operação real com a disponibilidade pública para testes, avaliações acadêmicas e portfólio — sem comprometer a integridade ou a privacidade dos dados reais (em conformidade com as boas práticas da LGPD) — o sistema opera em dois ambientes isolados:

```text
                       [ Repositório GitHub ]
                        (CI/CD Automatizado)
                                 │
                 ┌───────────────┴───────────────┐
                 ▼                               ▼
     🚀 AMBIENTE DE PRODUÇÃO         🧪 AMBIENTE DE DEMONSTRAÇÃO
        (Uso Oficial ADH)                 (Sandbox / Testes)
                 │                               │
        ┌────────┴────────┐             ┌────────┴────────┐
        │ Hospedagem:     │             │ Hospedagem:     │
        │ Vercel          │             │ Render          │
        ├─────────────────┤             ├─────────────────┤
        │ Banco de Dados: │             │ Banco de Dados: │
        │ PostgreSQL      │             │ SQLite          │
        │ (Neon Cloud)    │             │ (Embarcado)     │
        └─────────────────┘             └─────────────────┘
```

### Detalhamento dos Ambientes

| Característica | Ambiente de Produção | Ambiente de Demonstração (Sandbox) |
| :--- | :--- | :--- |
| **Provedor Cloud** | Vercel (Serverless) | Render (Web Service) |
| **Banco de Dados** | PostgreSQL (Neon) | SQLite (`db.sqlite3`) |
| **Persistência** | Alta durabilidade em nuvem dedicada | Efêmera / local para simulação |
| **Público-Alvo** | Equipe autorizada da ADH Conquista | Avaliadores, recrutadores e testes livres |
| **Configuração (`DEBUG`)** | `False` (Segurança estrita) | Controlado via variáveis de ambiente |

---

## 3. Estrutura de Diretórios e Módulos

O projeto segue uma arquitetura modularizada em *Django Apps*, permitindo que novas funcionalidades (como gestão de insumos, prontuários e novos eventos) sejam acopladas no futuro sem refatoração estrutural:

```text
siteADH/
│
├── dia14/                      # Núcleo da aplicação Django
│   ├── dia14/                  # Configurações globais do projeto
│   │   ├── settings.py         # Gerenciamento de variáveis, bancos e middlewares
│   │   ├── urls.py             # Roteamento principal da aplicação
│   │   └── wsgi.py             # Ponto de entrada WSGI para servidores cloud
│   │
│   ├── formulario/             # App de Triagem e Cadastramento
│   │   ├── models.py           # Entidades de pacientes/participantes e triagem
│   │   ├── views.py            # Regras de validação e submissão de cadastros
│   │   └── templates/          # Formulários de entrada de dados
│   │
│   ├── login/                  # App de Autenticação e Controle de Acesso
│   │   └── ...                 # Gerenciamento de sessões e proteção de rotas
│   │
│   ├── relatorios/             # App de Inteligência e Exportação
│   │   └── ...                 # Consolidação de dados e geração de PDFs (ReportLab)
│   │
│   ├── db.sqlite3              # Banco de dados embarcado (usado no ambiente Demo)
│   └── manage.py               # CLI administrativa do Django
│
├── .env                        # Variáveis de ambiente locais (não versionado)
├── .gitignore                  # Regras de exclusão do controle de versão
├── requirements.txt            # Manifesto de dependências Python
├── ARCHITECTURE.md             # Documentação arquitetural (este arquivo)
└── README.md                   # Documentação de entrada e guia de instalação
```

---

## 4. Stack Tecnológica e Decisões de Engenharia

* **Linguagem & Framework:** **Python 3.12+** e **Django 6.1** — Escolhidos pela maturidade do ecossistema, segurança nativa (proteção contra CSRF, XSS e Clickjacking) e produtividade no desenvolvimento orientado a modelos.
* **Isolamento de Configurações (`python-decouple`):** Todas as credenciais sensíveis (`SECRET_KEY`, `DATABASE_URL`, `ALLOWED_HOSTS`, `DEBUG`) são injetadas em tempo de execução via variáveis de ambiente, mantendo o código-fonte agnóstico ao ambiente.
* **Conectividade de Dados (`dj-database-url` + `psycopg`):** Permite alternar de forma transparente entre o SQLite local/demonstração e o PostgreSQL em nuvem (Neon) apenas alterando a variável `DATABASE_URL`.
* **Servimento de Estáticos (`WhiteNoise`):** Elimina a necessidade de um servidor web separado (como Nginx) ou buckets externos (como S3) para arquivos estáticos em ambientes *serverless*, compactando e servindo CSS/JS diretamente pela aplicação.
* **Geração de Documentos (`ReportLab`):** Utilizado no módulo de relatórios para emissão dinâmica de comprovantes, fichas e listagens em formato PDF.

---

## 5. Roadmap de Escalabilidade (Próximas Fases)

A arquitetura atual foi projetada para suportar a expansão do sistema para um **ERP Social completo** para a ADH, contemplando:

1. **Módulo Multi-Eventos:** Suporte dinâmico para criação e gestão de múltiplas campanhas de saúde e mutirões simultâneos.
2. **Prontuário e Histórico Longitudinal:** Acompanhamento contínuo de pacientes atendidos pela associação ao longo do tempo.
3. **Gestão de Estoque e Insumos:** Controle de entrada, saída e rastreabilidade de doações e materiais médicos/hospitalares.