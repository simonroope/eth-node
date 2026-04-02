FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    curl \
    ca-certificates \
    gnupg \
    && rm -rf /var/lib/apt/lists/*

# Install Prysm
RUN curl https://raw.githubusercontent.com/prysmaticlabs/prysm/master/prysm.sh > /prysm.sh \
    && chmod +x /prysm.sh

EXPOSE 4000 13000

CMD ["/prysm.sh"]