FROM ubuntu:24.04

RUN apt update && apt-get install curl -y

COPY script.sh .

RUN chmod +x script.sh

CMD ["./script.sh"]
