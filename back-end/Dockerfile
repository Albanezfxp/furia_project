FROM node:18-alpine

# Instala dependências do sistema
RUN apk add --no-cache openssl python3 make g++

# Configura o diretório de trabalho
WORKDIR /app

# 1. Copia apenas os arquivos necessários para instalação
COPY package*.json ./
COPY prisma ./prisma/

# 2. Instala dependências e gera Prisma Client
RUN npm install
RUN npx prisma generate

# 3. Copia todo o código fonte
COPY . .

# 4. Compila o projeto
RUN npm run build

# 5. Verifica a estrutura gerada (para debug)
RUN ls -la dist/

# 6. Configura module-alias
RUN npm install -g module-alias

# Expõe a porta
EXPOSE 3000

# 7. Comando corrigido para usar .js e module-alias
CMD ["node", "-r", "module-alias/register", "dist/main.js"]