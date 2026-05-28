# ==============================================================
# Node.js Backend — PG Dissertation Management System (Server)
# ==============================================================
FROM node:20-alpine

# Set working directory inside the container
WORKDIR /app

# Copy dependency manifests first for Docker layer caching
COPY package*.json ./

# Install only production dependencies (skip devDependencies)
RUN npm ci --omit=dev

# Copy the rest of the server source code
COPY . .

# Create the uploads directory (needed for dissertation file uploads)
# This ensures the directory exists even on a fresh container
RUN mkdir -p uploads/dissertations

# Expose the backend API port
EXPOSE 5000

# Health check — lets Docker know when the service is ready
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD wget -q -O /dev/null http://localhost:5000/api/health || exit 1

# Start the Express server
CMD ["node", "server.js"]
