# Dockerfile for service-a and service-b
FROM python:3.12-slim

WORKDIR /app

# Copy your app
COPY app.py .

# Install Flask
RUN pip install --no-cache-dir flask

# Expose port 5000
EXPOSE 5000

# Run the app
CMD ["python", "app.py"]