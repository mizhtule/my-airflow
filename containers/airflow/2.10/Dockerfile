FROM apache/airflow:slim-2.10.5-python3.10

COPY --chown=airflow:root prebuildfs /
RUN pip install --no-cache-dir "apache-airflow==${AIRFLOW_VERSION}" -r "${HOME}/requirements.txt"
