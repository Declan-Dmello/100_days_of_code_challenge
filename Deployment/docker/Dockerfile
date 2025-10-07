FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt requirements.txt
COPY new_model.py new_model.py

RUN pip install -r requirements.txt

CMD ["python", "new_model.py"]