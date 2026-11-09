FROM mcr.microsoft.com/mssql/server:2025-latest

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && ACCEPT_EULA=Y apt-get upgrade -y \
    -o Dpkg::Options::="--force-confdef" \
    -o Dpkg::Options::="--force-confold" \
    && apt-get install -y --no-install-recommends \
    sssd-ad \
    libnss-sss \
    adcli \
    && apt-get purge -y gdb \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/* /opt/mssql-extensibility /opt/mssql/bin/launchpadd /opt/mssql/bin/setnetbr \
    && mkdir -p /var/opt/mssql/secrets /var/lib/sss/db /var/lib/sss/pipes /var/run/sssd \
    && chown -R mssql:mssql /var/opt/mssql

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 1433

ENTRYPOINT ["/entrypoint.sh"]
