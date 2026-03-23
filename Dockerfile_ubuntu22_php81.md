```
FROM ubuntu:22.04

# update, upgrade, locale, timezone
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install --no-install-recommends -y locales && \
    locale-gen en_US.UTF-8 && \
    update-locale LANG=en_US.UTF-8 && \
    DEBIAN_FRONTEND=noninteractive apt-get install --no-install-recommends -y tzdata && \
    ln -sf /usr/share/zoneinfo/Asia/Tokyo /etc/localtime && \
    echo Asia/Tokyo > /etc/timezone

# env
ENV LANG=en_US.utf8 \
    LC_ALL=en_US.UTF-8 \
    TZ=Asia/Tokyo

# basic, sshd
RUN apt-get install --no-install-recommends -y sudo vim less zip unzip curl ca-certificates openssl \
    openssh-server && mkdir /run/sshd

# apache2
RUN apt-get install --no-install-recommends -y apache2 && \
    echo -n "\nServerName localhost\n" >> /etc/apache2/apache2.conf

# supervisor
RUN apt-get install --no-install-recommends -y supervisor && \
    echo -n "[supervisord]\nnodaemon=true\n" > /etc/supervisor/conf.d/my_supervisord.conf && \
    echo -n "\n[program:sshd]\ncommand=/usr/sbin/sshd -D\n" >> /etc/supervisor/conf.d/my_supervisord.conf && \
    echo -n "\n[program:apache2]\ncommand=/usr/sbin/apachectl -D FOREGROUND\n" >> /etc/supervisor/conf.d/my_supervisord.conf

# git
RUN apt-get install --no-install-recommends -y git

# php8.1
RUN apt-get install --no-install-recommends -y php8.1 php8.1-mbstring php8.1-xml php8.1-bcmath php8.1-zip php8.1-curl php8.1-mysql php8.1-gd php8.1-redis && \
    sed -i -e "s/;date.timezone *=.*$/date.timezone = Asia\/Tokyo/" /etc/php/8.1/cli/php.ini

# composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# node20
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install --no-install-recommends -y nodejs

# mysql-client
RUN apt-get install --no-install-recommends -y mysql-client

# apt clean up
RUN apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# user1
RUN useradd -m user1 && \
    usermod -aG sudo user1

EXPOSE 22 80 5173

#CMD ["/usr/sbin/sshd", "-D"]
CMD ["/usr/bin/supervisord"]
```