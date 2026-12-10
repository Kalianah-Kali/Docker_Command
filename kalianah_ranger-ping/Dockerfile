FROM kalilinux/kali-rolling

RUN apt update && apt upgrade -y \
&& apt install -y iputils-ping nano \
&& apt install -y ranger

ADD . /app/
