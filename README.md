# FK Merchandising

## Descrição
Este é um projeto de site de merchandising desenvolvido com Django. O site apresenta uma página inicial responsiva com seções para serviços, equipe, depoimentos e formulário de contato.

## Funcionalidades
- Página inicial com design moderno
- Seções: Hero, Serviços, Sobre, Recursos, Equipe, Depoimentos, Contato
- Formulário de contato funcional
- Design responsivo usando Bootstrap

## Tecnologias Utilizadas
- **Backend**: Django 6.0
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 4
- **Banco de Dados**: PostgreSQL em produção (SQLite local)
- **Outros**: jQuery, Owl Carousel, Wow.js

## Pré-requisitos
- Python 3.12+
- Virtualenv (recomendado)

## Instalação e Configuração

1. **Clone o repositório** (se aplicável) ou navegue até a pasta do projeto.

2. **Crie um ambiente virtual**:
   ```
   python -m venv .env
   .env\Scripts\activate  # No Windows
   ```

3. **Instale as dependências**:
   ```
   pip install -r requirements.txt
   ```

4. **Ative as configurações locais de desenvolvimento**:
   - PowerShell: `$env:DEBUG = "True"`
   - Bash: `export DEBUG=True`

   Em desenvolvimento, sem `DATABASE_URL`, o projeto usa SQLite e uma chave local insegura.

5. **Execute as migrações**:
   ```
   python manage.py migrate
   ```

6. **Colete arquivos estáticos**:
   ```
   python manage.py collectstatic --no-input
   ```

7. **Execute o servidor**:
   ```
   python manage.py runserver
   ```

   Acesse em: http://127.0.0.1:8000/

## Deploy no Render

1. Crie um banco de dados PostgreSQL no Render, na mesma região do serviço web.
2. Crie um Blueprint a partir deste repositório usando `render.yaml`. Quando solicitado, informe em `DATABASE_URL` a **Internal Database URL** do banco criado.
3. O Blueprint instala as dependências, coleta os arquivos estáticos, executa as migrações e inicia Gunicorn. O Render gera `SECRET_KEY` e o serviço roda com `DEBUG` desativado.
4. O domínio padrão do Render é reconhecido automaticamente. Para usar um domínio próprio, configure `ALLOWED_HOSTS` com os hosts separados por vírgula e `CSRF_TRUSTED_ORIGINS` com as origens completas, por exemplo `https://www.exemplo.com`.

Em produção, o aplicativo exige `SECRET_KEY` e `DATABASE_URL`; sem essas variáveis, ele não inicia com uma chave ou banco local de fallback. Arquivos enviados pelos usuários não são persistidos entre implantações no disco local do serviço Render; configure armazenamento de objetos antes de adicionar uploads.

## Avisos de Segurança
- Não commite chaves secretas ou credenciais de banco no repositório.
- Nunca use a chave local de desenvolvimento em produção.
- Mantenha dependências atualizadas.

## Estrutura do Projeto
```
merchandising/
├── manage.py
├── requirements.txt
├── .gitignore
├── README.md
├── breckconf/          # Configurações do Django
├── core/               # App principal
│   ├── models.py
│   ├── views.py
│   ├── templates/
│   └── static/         # CSS, JS, Imagens
└── staticfiles/        # Arquivos estáticos coletados (ignorado)
```

## Contribuição
Para contribuir, faça um fork do projeto e envie um pull request.

## Licença
Este projeto é de uso pessoal. Verifique os termos de uso das bibliotecas incluídas.