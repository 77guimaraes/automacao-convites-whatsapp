# 📩 Automação de Convites via WhatsApp

Pipeline de automação local desenvolvido para gerenciar e disparar convites personalizados via WhatsApp de forma automatizada, integrando orquestração de fluxos com mensageria.

## 🛠️ Tecnologias Utilizadas

- **[Docker](https://www.docker.com/) & Docker Compose** — Conteinerização e orquestração do ambiente local.
- **[n8n](https://n8n.io/)** — Orquestração dos fluxos de automação (workflows).
- **[Evolution API](https://doc.evolution-api.com/)** — Integração com o WhatsApp para disparo das mensagens.

## 📂 Estrutura do Projeto

```text
├── .env.example        # Modelo das variáveis de ambiente necessárias
├── .gitignore          # Arquivos e credenciais ignorados pelo Git
├── docker-compose.yml  # Configuração dos containers (n8n e Evolution API)
└── README.md           # Documentação do projeto
```

## 🚀 Como Executar Localmente

### Pré-requisitos
- [Docker](https://www.docker.com/get-started) e Docker Compose instalados na máquina.

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/77guimaraes/automacao-convites-whatsapp.git](https://github.com/77guimaraes/automacao-convites-whatsapp.git)
   cd automacao-convites-whatsapp
   ```

2. **Configure as variáveis de ambiente:**
   Crie um arquivo `.env` na raiz do projeto com base no modelo `.env.example` e preencha com as suas chaves e credenciais:
   ```bash
   cp .env.example .env
   ```

3. **Suba os containers:**
   ```bash
   docker compose up -d
   ```

4. **Configure o fluxo:**
   - Acesse a interface do **n8n** no navegador (conforme a porta definida no `docker-compose.yml`).
   - Conecte a instância do WhatsApp pela **Evolution API**.
   - Ative o workflow de disparo de convites.

## 🔒 Segurança

As credenciais sensíveis (chaves de API, tokens e senhas) não são versionadas neste repositório e devem ser mantidas exclusivamente no arquivo `.env` local.

## 👨‍💻 Autor

Desenvolvido por **Irã Guimarães** — [GitHub](https://github.com/77guimaraes) | [LinkedIn](https://www.linkedin.com/in/iraguimaraes/)
