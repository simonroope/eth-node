FROM ubuntu:22.04

# Install dependencies
RUN apt-get update && apt-get install -y \
    software-properties-common \
    curl \
    && add-apt-repository -y ppa:ethereum/ethereum \
    && apt-get update \
    && apt-get install -y geth \
    && rm -rf /var/lib/apt/lists/*

# Create data dir
RUN mkdir -p /data

EXPOSE 8545 30303 8551

CMD ["geth"]