FROM python:3.9-slim
WORKDIR /app
COPY . .
RUN pip install flask
EXPOSE 5007
CMD ["python", "app.py"]