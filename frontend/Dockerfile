FROM node:18.9.1

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

EXPOSE 5173

# Use sh -c to avoid shell operator issues
CMD ["sh", "-c", "npm run dev"]
