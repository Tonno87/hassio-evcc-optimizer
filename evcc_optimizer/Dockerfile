ARG BUILD_FROM
FROM ${BUILD_FROM}

ENV GUNICORN_CMD_ARGS="--workers 2 --max-requests 32 --no-control-socket --config python:optimizer.gunicorn_conf --access-logfile - --access-logformat '%(m)s %(U)s %(s)s %(D)s'"
