# ==========================================
# ETAPA 1: O Construtor (Builder)
# ==========================================
# Usamos a imagem do Node.js apenas para instalar dependências e "buildar" o código
FROM node:18 AS builder

# Criamos uma pasta dentro do container para trabalhar
WORKDIR /app

# Copiamos os arquivos de dependência primeiro (isso ajuda no cache do Docker)
COPY package*.json ./

# Instalamos as dependências de forma limpa
RUN npm ci

# Copiamos o resto do seu código (incluindo sua IA, componentes, etc)
COPY . .

# Rodamos o comando para gerar a versão de produção (geralmente cria a pasta 'dist' ou 'build')
RUN npm run build

# ==========================================
# ETAPA 2: A Produção (Runner)
# ==========================================
# Agora pegamos uma imagem super leve do Nginx (servidor web)
FROM nginx:alpine

# Copiamos APENAS os arquivos prontos da Etapa 1 para dentro do Nginx
# Obs: se usar Create React App, mude '/app/dist' para '/app/build'
COPY --from=builder /app/dist /usr/share/nginx/html

# Expondo a porta padrão da web
EXPOSE 80

# Comando para manter o Nginx rodando em segundo plano
CMD ["nginx", "-g", "daemon off;"]