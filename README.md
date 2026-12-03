Este repositório contém o projeto de uma aplicação web moderna, migrando de um ambiente simples para uma arquitetura de produção orquestrada com Docker Compose. O sistema é dividido em três containers independentes: Apache, Flask e MySQL.

Arquitetura
Navegador: Acede via HTTP na porta 80.

Apache (httpd:2.4): Atua como Proxy Reverso, recebendo o tráfego externo e encaminhando internamente para o Flask.

Flask (python:3.14-slim): Processa a lógica da aplicação e as rotas web.

MySQL (mysql:8.0): Armazena os dados da aplicação num volume persistente (mysql_data).

Estrutura de Ficheiros
text
projeto-flask/
├── app/
│   ├── app.py               # Código da aplicação Flask
│   └── requirements.txt     # Dependências (Flask e MySQL)
├── Dockerfile               # Instruções de build da imagem Flask
├── compose.yaml             # Orquestração dos 3 containers
├── httpd.conf               # Configuração do Proxy Reverso do Apache
├── .env                     # Senhas e variáveis de ambiente
└── .gitignore               # Ficheiros ignorados pelo Git
🚀 Como Executar
Configurar variáveis de ambiente:
Cria um ficheiro .env na raiz com as senhas:

env
MYSQL_ROOT_PASSWORD=sua_senha_root
MYSQL_PASSWORD=sua_senha_flask
Subir a infraestrutura:
O comando abaixo constrói a imagem do Flask e inicia os três serviços em segundo plano:

bash
docker compose up -d --build
Verificar o estado:

bash
docker compose ps
(Deves ver os 3 serviços ativos, com o MySQL em estado healthy).

Aceder à aplicação:

Página Inicial: http://IP_DA_VM/

Dados do MySQL: http://IP_DA_VM/alunos

Códigos Principais
1. compose.yaml
yaml
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: meu_banco
      MYSQL_USER: flaskuser
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p\"$${MYSQL_ROOT_PASSWORD}\" --silent"]
      interval: 10s
      retries: 5

  flask:
    build: .
    environment:
      DB_HOST: db
      DB_NAME: meu_banco
      DB_USER: flaskuser
      DB_PASSWORD: ${MYSQL_PASSWORD}
    expose:
      - "5000"
    depends_on:
      db:
        condition: service_healthy

  server:
    image: httpd:2.4
    ports:
      - "80:80"
    volumes:
      - ./httpd.conf:/usr/local/apache2/conf/httpd.conf:ro
    depends_on:
      - flask

volumes:
  mysql_data:
2. httpd.conf (Proxy Reverso)
apache
Listen 80
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so

<VirtualHost *:80>
    ProxyPreserveHost On
    ProxyPass / http://flask:5000/
    ProxyPassReverse / http://flask:5000/
</VirtualHost>
3. app/app.py (Integração com MySQL)
python
import os
import mysql.connector
from flask import Flask

app = Flask(__name__)

def conectar_banco():
    return mysql.connector.connect(
        host=os.environ["DB_HOST"],
        database=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"]
    )

@app.route("/alunos")
def alunos():
    conexao = conectar_banco()
    cursor = conexao.cursor(dictionary=True)
    try:
        cursor.execute("SELECT id, nome FROM alunos ORDER BY id")
        registros = cursor.fetchall()
        
        html = "<h1>Alunos cadastrados no MySQL</h1><ul>"
        for aluno in registros:
            html += f"<li>{aluno['id']} - {aluno['nome']}</li>"
        html += "</ul>"
        return html
    finally:
        cursor.close()
        conexao.close()

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
Notas de Arquitetura (Troubleshooting)
Comunicação Interna: O Flask liga-se ao MySQL usando o host db, e não localhost. O Docker Compose cria uma rede interna onde os nomes dos serviços funcionam como endereços.

Portas: O Apache publica a porta 80 (acessível de fora). O Flask usa apenas expose: 5000 (acessível apenas internamente pelo Apache).

Persistência: O volume mysql_data garante que os dados da base de dados não se perdem se os containers forem reiniciados ou recriados (docker compose down sem a flag -v).

Atualizações: Se alterares o app.py, o servidor Flask atualiza automaticamente (modo debug). Se alterares dependências no requirements.txt ou o Dockerfile, deves correr docker compose up -d --build para reconstruir a imagem.
