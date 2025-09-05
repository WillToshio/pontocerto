# Rotisserie App - Ambiente Docker

## 📋 Pré-requisitos
- Docker instalado
- Docker Compose instalado
- Git (opcional)

## 🚀 Configuração Rápida

### 1. Clone ou baixe o projeto
```bash
git clone <url-do-repositorio>
cd rotisserie-app
```

### 2. Configure as variáveis de ambiente
```bash
cp .env.example .env
```

### 3. Edite o arquivo `.env`
```bash
# Abra o arquivo .env e configure as variáveis:

DB_NAME=rotisserie_db
DB_USERNAME=rotisserie_user
DB_PASSWORD=suasenha_segura_aqui
DB_ROOT_PASSWORD=suasenha_root_segura_aqui
```

### 4. Inicie os containers
```bash
docker-compose up -d
```

### 5. Acesse a aplicação
Abra seu navegador em: http://localhost

## 📊 URLs de Acesso

- **Aplicação**: http://localhost
- **Banco de Dados**: localhost:3306
- **Logs da aplicação**: `docker-compose logs app`

## 🛠 Comandos Úteis

```bash
# Ver status dos containers
docker-compose ps

# Parar todos os containers
docker-compose down

# Reiniciar containers específicos
docker-compose restart app

# Ver logs em tempo real
docker-compose logs -f app

# Acessar terminal do container
docker-compose exec app sh

# Instalar dependências Composer
docker-compose exec app composer install

# Fazer backup do banco
docker-compose exec db mysqldump -u root -p$DB_ROOT_PASSWORD $DB_NAME > backup.sql
```

## 📁 Estrutura do Projeto
```bash
    rotisserie-app/
    ├── app/ # Código CodeIgniter (a ser instalado)
    ├── docker/
    │ ├── nginx/
    │ │ └── default.conf # Configuração Nginx
    │ └── php/
    │ └── Dockerfile # Configuração PHP-FPM
    ├── .docker/
    │ └── mysql/
    │ └── init.sql # Script inicial do banco
    ├── .env # Variáveis de ambiente (NÃO versionar)
    ├── .env.example # Modelo de variáveis
    ├── .gitignore # Arquivos ignorados pelo Git
    ├── docker-compose.yml # Orquestração Docker
    └── README.md # Este arquivo
```

## ⚠️ Troubleshooting

### Problema: Porta 80 já está em uso
```bash
# Verifique qual processo está usando a porta
sudo lsof -i :80

# Ou altere a porta no docker-compose.yml para:
ports:
  - "8080:80"
```

### Problema: Permissões de arquivo
```bash
# Corrigir permissões dos arquivos
sudo chown -R $USER:$USER .
chmod -R 755 app/storage
```

### Problema: Container não inicia
```bash
# Ver logs detalhados
docker-compose logs

# Reconstruir containers
docker-compose up -d --build
```

## 🔒 Segurança

- Nunca commit o arquivo `.env` no Git
- Altere as senhas padrão em produção
- Use SSL em ambiente de produção

## 📞 Suporte

Em caso de problemas:
1. Verifique os logs: `docker-compose logs`
2. Confirme se todas as portas estão disponíveis
3. Verifique se o Docker está em execução

```