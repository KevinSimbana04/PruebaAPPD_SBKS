FROM python:latest

COPY . .

RUN pip install flask
RUN pip install mysql-connector-python

EXPOSE 5001

CMD ["python", "app2.py"]