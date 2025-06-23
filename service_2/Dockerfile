FROM python:3.10-slim


RUN apt-get update && apt-get install -y curl gcc && \
    pip install pipx && \
    pipx install uv && \
    apt-get clean

WORKDIR /app


COPY . .

RUN pipx run uv pip install flask --system

EXPOSE 8002

ENTRYPOINT ["pipx", "run", "uv", "run", "app.py"]
