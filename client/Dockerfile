# ==============================================================
# Stage 1 — Build the React Application
# ==============================================================
FROM node:20-alpine AS builder

WORKDIR /app

# Copy dependency manifests first for better Docker layer caching
# If package.json hasn't changed, this layer is reused
COPY package*.json ./

# Install all dependencies (including devDependencies needed for build)
RUN npm ci --legacy-peer-deps

# Copy the rest of the source code
COPY . .

# Build Vite project — output goes to /app/dist
ARG VITE_API_URL=/api
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

# ==============================================================
# Stage 2 — Serve the built app with Nginx
# ==============================================================
FROM nginx:1.27-alpine

# Remove the default Nginx configuration
RUN rm /etc/nginx/conf.d/default.conf

# Copy our custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy the built React app from the builder stage
COPY --from=builder /app/dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start Nginx in foreground mode (required for Docker)
CMD ["nginx", "-g", "daemon off;"]
