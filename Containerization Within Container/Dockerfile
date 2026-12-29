FROM centos
RUN yum install wget -y
RUN wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
RUN rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
RUN yum install java -y
RUN yum install jenkins -y
RUN yum install git -y
RUN yum install sudo -y

RUN echo -e "jenkins ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers
USER jenkins
ENV USER jenkins

# Persist Jenkins jobs, plugins, and configuration outside the container layer.
VOLUME ["/var/lib/jenkins"]

# Make the web interface discoverable to container runtimes.
EXPOSE 8080

# Report startup and availability through Docker's health status.
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD wget -q --spider http://127.0.0.1:8080/login || exit 1

CMD java -jar /usr/lib/jenkins/jenkins.war
