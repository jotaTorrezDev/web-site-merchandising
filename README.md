# FK Merchandising

## Descrição
Este é um projeto de site de merchandising desenvolvido com Django. O site apresenta uma página inicial responsiva com seções para serviços, equipe, depoimentos e formulário de contato.

## Funcionalidades
- Página inicial com design moderno
- Seções: Hero, Serviços, Sobre, Recursos, Equipe, Depoimentos, Contato
- Formulário de contato funcional
- Design responsivo usando Bootstrap

## Tecnologias Utilizadas
- **Backend**: Django 2.2.5
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 4
- **Banco de Dados**: MySQL
- **Outros**: jQuery, Owl Carousel, Wow.js

## Pré-requisitos
- Python 3.7+
- MySQL Server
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

4. **Configure o banco de dados**:
   - Crie um banco de dados MySQL chamado `breckconfig`.
   - Atualize as configurações em `breckconf/settings.py` se necessário (usuário, senha, host).

5. **Execute as migrações**:
   ```
   python manage.py migrate
   ```

6. **Colete arquivos estáticos**:
   ```
   python manage.py collectstatic
   ```

7. **Execute o servidor**:
   ```
   python manage.py runserver
   ```

   Acesse em: http://127.0.0.1:8000/

## Deploy

Para deploy em produção, considere usar plataformas como Heroku, Railway ou DigitalOcean. Recomendações:

- Use variáveis de ambiente para configurações sensíveis (SECRET_KEY, banco de dados).
- Adicione `gunicorn` e `whitenoise` ao `requirements.txt` para produção.
- Configure `DEBUG = False` em produção.
- Use um banco de dados PostgreSQL em produção (mais robusto que MySQL para Django).

Exemplo de variáveis de ambiente em `settings.py`:
```python
import os
SECRET_KEY = os.getenv('SECRET_KEY')
DATABASES = {
    'default': dj_database_url.config(default=os.getenv('DATABASE_URL'))
}
```

## Avisos de Segurança
- Não commite chaves secretas ou credenciais de banco no repositório.
- Use `.env` para variáveis locais e ignore com `.gitignore`.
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