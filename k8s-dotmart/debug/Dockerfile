FROM almalinux:9
RUN dnf install telnet net-tools iputils bind-utils -y
RUN useradd dotmart
USER dotmart
CMD [ "sleep", "100000" ]