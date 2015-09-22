<p align="center">
<a href="https://jenkins-ci.org/"><img src="https://jenkins-ci.org/sites/default/files/jenkins_logo.png" width="350"/></a>
</p>

 + Verification (COM, Debug)
 + GHDL/ModelSim/Isim
 + VPS
 + Farm
 + Monitorization and analysis
 + Forms

 + [Gitlab](https://github.com/gitlabhq/gitlabhq) & [Gitlab CI](https://about.gitlab.com/gitlab-ci/) & [GitLab-Jenkins integration](http://doc.gitlab.com/ee/integration/jenkins.html)
 + [extensions.gnome-org: jenkins indicator](https://extensions.gnome.org/extension/399/jenkins-ci-server-indicator/)
 + https://www.youtube.com/watch?v=Q1l-WoJ7I7M

# Docker

 + [Docker](https://www.docker.com/)
 + [Running GUI Apps with Docker](http://fabiorehm.com/blog/2014/09/11/running-gui-apps-with-docker/)
 + [dockviz](https://github.com/justone/dockviz)
 + [boot2docker.io](http://boot2docker.io/) <- DEPRECATED in favor of [Docker Toolbox](https://www.docker.com/toolbox) ! [Issue when using -it on Windows](https://github.com/docker/docker/issues/12469)
 + [shipyard](https://github.com/shipyard/shipyard) | [Orchestrating a cluster of Docker servers with Shipyard](http://www.ovh.com/us/es/g1762.orchestrating_a_cluster_of_docker_servers_with_shipyard)
 + [Kubernetes](https://github.com/kubernetes/kubernetes)
 + [DockerUI](https://github.com/crosbymichael/dockerui)

 + [Sandboxing proprietary applications with Docker](http://www.jann.cc/2014/09/06/sandboxing_proprietary_applications_with_docker.html)
 + [docker-xilinx](https://github.com/mithro/docker-xilinx) | [Installing Xilinx ISE inside a docker container](http://www.jann.cc/2014/09/08/installing_xilinx_ise_inside_a_docker_container.html)

# SSH

```
$ ls -al ~/.ssh
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
  Enter file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]
  Enter passphrase (empty for no passphrase): [Type a passphrase]
  Enter same passphrase again: [Type passphrase again]
$ ssh-copy-id [-i [identity_file]] [user@]machine 

  # To overwrite authorized_keys
$ cat <your_key >~/.ssh/authorized_keys
  # To append to the end of authorized_keys
$ cat <your_key >>~/.ssh/authorized_keys
  # To change the passphrase
$ ssh-keygen -f <priv.key> -p
```
```
$ ssh [user@]machine
$ sudo nano /etc/ssh/sshd_config
```

+ [GitHub Help: Generating SSH keys](https://help.github.com/articles/generating-ssh-keys/)
+ [Wikipedia: ssh-agent](https://en.wikipedia.org/wiki/Ssh-agent)
+ [linux.die.net: ssh-copy-id](http://linux.die.net/man/1/ssh-copy-id)