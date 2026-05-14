# Use Node.js LTS
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY backend/package*.json ./

# Install dependencies
RUN npm install

# Copy all files
COPY backend/ .

# Run tests (optional)
# RUN npm test

# Expose the app port
EXPOSE 5000

# Start the app
CMD ["npm", "start"]
