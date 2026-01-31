# Use official Node.js 18 alpine image for smaller size
FROM node:18-alpine

# Set working directory inside container
WORKDIR /app

# Copy package files first for better Docker layer caching
COPY package*.json ./

# Install dependencies (production only to reduce image size)
RUN npm ci --only=production && npm cache clean --force

# Copy application source code
COPY server.js .

# Create non-root user for security
RUN addgroup -g 1001 -S nodejs && \
    adduser -S -D -H -u 1001 -h /app -s /sbin/nologin -G nodejs -g nodejs nodejs

# Change ownership of app directory
RUN chown -R nodejs:nodejs /app

# Switch to non-root user
USER nodejs

# Expose port 3000 (adjust if your server.js uses different port)
EXPOSE 3000

# Start the application
CMD ["node", "server.js"]

