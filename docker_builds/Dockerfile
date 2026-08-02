FROM jenkins/ssh-agent:latest

COPY authorized_keys /home/jenkins/.ssh/authorized_keys

RUN chown jenkins:jenkins /home/jenkins/.ssh/authorized_keys && \
    chmod 600 /home/jenkins/.ssh/authorized_keys
