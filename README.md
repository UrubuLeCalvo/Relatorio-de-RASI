Projeto: Aplicação Flask com Docker e Orquestração Multi-container
Este repositório documenta a evolução de uma aplicação web, partindo de um único container (Flask) até uma arquitetura de produção orquestrada com Docker Compose, incluindo banco de dados MySQL e servidor web Apache atuando como Proxy Reverso. O projeto foi desenvolvido com base nas diretrizes da disciplina de Redes e Administração de Sistemas (RASI).

Arquitetura Final
A aplicação é composta por três containers independentes que comunicam através de uma rede interna do Docker:

Apache HTTP Server (httpd:2.4): Recebe as requisições na porta 80 do host e atua como Proxy Reverso, encaminhando o tráfego para o Flask.

Flask (python:3.14-slim): Processa a lógica da aplicação e as rotas (/, /sobre, /contato, /alunos).

MySQL (mysql:8.0): Armazena os dados persistentes da aplicação no volume mysql_data.

Estrutura do Projeto
text
projeto-flask/
├── app/
│   ├── app.py               # Código da aplicação Flask
│   └── requirements.txt     # Dependências Python (Flask e MySQL)
├── Dockerfile               # Instruções de build da imagem Flask
├── compose.yaml             # Orquestração dos 3 containers
├── httpd.conf               # Configuração do Apache (Proxy Reverso)
├── .env                     # Variáveis de ambiente (senhas)
└── .gitignore               # Arquivos que não devem ir para o Git
🚀 Como Executar o Projeto
1. Preparação do Ambiente
Certifica-te de que o Docker e o Docker Compose estão instalados na tua VM (Ubuntu Server) e que o utilizador tem as devidas permissões (grupo docker).

bash
docker --version
docker compose version
2. Configurar as Variáveis de Ambiente (.env)
Cria o ficheiro .env na raiz do projeto com as tuas senhas. Não partilhes este ficheiro no GitHub.

env
MYSQL_ROOT_PASSWORD=Troque_Esta_Senha_Root
MYSQL_PASSWORD=Troque_Esta_Senha_Flask
3. Iniciar a Orquestração
Constrói a imagem do Flask e inicia os três serviços em segundo plano:

bash
docker compose up -d --build
4. Validar os Serviços
Verifica se os três containers estão a correr e se o MySQL está saudável (healthy):

bash
docker compose ps
5. Acesso à Aplicação
O acesso deve ser feito através do Apache (porta 80), e não diretamente ao Flask (porta 5000).

Página Inicial: http://IP_DA_VM/

Sobre: http://IP_DA_VM/sobre

Contato: http://IP_DA_VM/contato

Alunos (Banco de Dados): http://IP_DA_VM/alunos

💻 Códigos Principais
compose.yaml
yaml
services:
  db:
    image: mysql:8.0
    restart: unless-stopped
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
      timeout: 5s
      retries: 10
      start_period: 30s

  flask:
    build:
      context: .
    restart: unless-stopped
    environment:
      DB_HOST: db
      DB_PORT: "3306"
      DB_NAME: meu_banco
      DB_USER: flaskuser
      DB_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - ./app:/app
    expose:
      - "5000"
    depends_on:
      db:
        condition: service_healthy

  server:
    image: httpd:2.4
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./httpd.conf:/usr/local/apache2/conf/httpd.conf:ro
    depends_on:
      - flask

volumes:
  mysql_data:
Dockerfile
dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY app/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

EXPOSE 5000

CMD ["python", "app.py"]
httpd.conf (Proxy Reverso)
apache
ServerRoot "/usr/local/apache2"
Listen 80
ServerName localhost

LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule unixd_module modules/mod_unixd.so
LoadModule log_config_module modules/mod_log_config.so
LoadModule mime_module modules/mod_mime.so
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so

User daemon
Group daemon

TypesConfig conf/mime.types

ErrorLog /proc/self/fd/2
LogLevel warn
CustomLog /proc/self/fd/1 common

<VirtualHost *:80>
    ProxyRequests Off
    ProxyPreserveHost On

    ProxyPass / http://flask:5000/
    ProxyPassReverse / http://flask:5000/
</VirtualHost>
app/app.py
python
import os
import mysql.connector
from flask import Flask

app = Flask(__name__)

def conectar_banco():
    return mysql.connector.connect(
        host=os.environ["DB_HOST"],
        port=int(os.environ.get("DB_PORT", "3306")),
        database=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"]
    )

@app.route("/")
def home():
    return """
    <h1>Minha primeira aplicação Flask</h1>
    <p>Aplicação executando dentro de containers Docker!</p>
    <p>
        <a href="/sobre">Sobre</a> |
        <a href="/contato">Contato</a> |
        <a href="/alunos">Alunos</a>
    </p>
    """

@app.route("/sobre")
def sobre():
    return """
    <h1>Sobre a aplicação Python/Flask</h1>
    <p>Projeto da disciplina de Redes e Administração de Sistemas.</p>
    """

@app.route("/contato")
def contato():
    return """
    <h1>Contato com os alunos do projeto</h1>
    <p>Instituto Federal de São Paulo, Campus Campos do Jordão (IFSP-CJO).</p>
    """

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
    app.run(host="0.0.0.0", port=5000, debug=True)
📝 Respostas para a Atividade de Recuperação
Abaixo estão as respostas teóricas referentes à Parte 2 e Parte 3 da atividade de recuperação da disciplina.

Parte 2 — Banco de Dados
1. Comando para acessar o MySQL pelo Docker Compose:

bash
docker compose exec db mysql -u flaskuser -p meu_banco
(Nota: Será solicitada a senha definida em MYSQL_PASSWORD no .env).

2. Função dos comandos SQL:

CREATE TABLE: Cria a estrutura da tabela e define as colunas (ex: id, nome).

INSERT: Adiciona novos registos (linhas) com dados na tabela.

SELECT: Consulta e recupera os dados armazenados na tabela.

3. Por que o Flask usa DB_HOST=db em vez de localhost?
No Docker, cada container tem a sua própria rede isolada (seu próprio localhost). O db é o nome do serviço definido no compose.yaml. O Docker Compose cria uma rede interna onde os containers se comunicam usando os nomes dos serviços como hostname. Portanto, para o Flask alcançar o MySQL, ele usa db.

4. Persistência de dados:
Para demonstrar que os dados persistem, executa-se docker compose down (sem a flag -v) e depois docker compose up -d. O volume mysql_data não é apagado, logo, os registos permanecem na base de dados.

Parte 3 — Arquitetura
1. Função dos três containers:

Apache (httpd:2.4): Atua como "rececionista" (Proxy Reverso). Recebe o tráfego externo (porta 80) e redireciona-o internamente para o Flask.

Flask (python:3.14-slim): É o cérebro da aplicação. Processa as regras de negócio, as rotas e gera o HTML.

MySQL (mysql:8.0): É o armazém. Guarda os dados da aplicação (neste caso, a tabela de alunos) de forma persistente.

2. ports vs expose:

ports: - "80:80": Publica a porta do container para o exterior (host/máquina hospedeira). Permite que o utilizador aceda pelo navegador.

expose: - "5000": Declara que o container escuta na porta 5000, mas apenas para a rede interna do Docker. O Flask só é acessível pelo Apache, não diretamente pelo exterior.

3. Função do compose.yaml:
É o orquestrador. Define a arquitetura de todos os serviços, as redes, as variáveis de ambiente e as dependências entre eles, permitindo iniciar a infraestrutura completa com um único comando.

4. httpd.conf e diretivas ProxyPass:
O httpd.conf configura o servidor Apache.

ProxyPass / http://flask:5000/: Diz ao Apache: "Tudo o que chegar à raiz /, envia para o endereço interno http://flask:5000".

ProxyPassReverse: Garante que os redirecionamentos gerados pelo Flask sejam passados de volta corretamente para o cliente.

5. Volume mysql_data:
É um espaço de armazenamento gerido pelo Docker no disco rígido da máquina hospedeira. Ele garante que os dados do MySQL não se percam quando o container é destruído e recriado.

6. Atualizar código Python e dependências:

Se alterares apenas o app.py: Como o volume ./app:/app está mapeado no compose.yaml, a alteração é refletida automaticamente no container. Com debug=True, o Flask reinicia sozinho.

Se alterares dependências (requirements.txt) ou o Dockerfile: Precisas de reconstruir a imagem com o comando: docker compose up -d --build.
