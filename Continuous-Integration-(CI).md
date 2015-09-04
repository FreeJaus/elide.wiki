<p align="center">
<a href="https://jenkins-ci.org/"><img src="https://jenkins-ci.org/sites/default/files/jenkins_logo.png" width="350"/></a>
</p>

 + Verification (COM, Debug)
 + GHDL/ModelSim/Isim
 + VPS
 + Farm
 + User privileges (SSH)
 + Monitorization and analysis
 + Forms

+ [Docker](https://www.docker.com/)
+ [Gitlab](https://github.com/gitlabhq/gitlabhq) & [Gitlab CI](https://about.gitlab.com/gitlab-ci/) & [GitLab-Jenkins integration](http://doc.gitlab.com/ee/integration/jenkins.html)
+ [Running GUI Apps with Docker](http://fabiorehm.com/blog/2014/09/11/running-gui-apps-with-docker/)

```
$ ls -al ~/.ssh
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
  Enter file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]
  Enter passphrase (empty for no passphrase): [Type a passphrase]
  Enter same passphrase again: [Type passphrase again]
$ ssh-copy-id [-i [identity_file]] [user@]machine 
```
```
$ ssh [user@]machine
$ sudo nano /etc/ssh/ssh_config
```

+ [GitHub Help: Generating SSH keys](https://help.github.com/articles/generating-ssh-keys/)
+ [Wikipedia: ssh-agent](https://en.wikipedia.org/wiki/Ssh-agent)
+ [linux.die.net: ssh-copy-id](http://linux.die.net/man/1/ssh-copy-id)