FROM node:20-alpine

# Set working directory
WORKDIR /usr/src/app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install --production

# Copy rest of the backend files
COPY . .

# Expose API port (your server runs on 8080)
EXPOSE 8080

# Start the backend server
CMD ["node", "server.js"]
