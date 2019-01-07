[Home](Home)

## notes

### Config of the Ubuntu Hyper-V VM on Windows

- Created 'manually' not using the Quick option, so can configure hard drive size

- memory:
    - 10 Gb so docker containers in Ubuntu don't cause VM to freeze up
    - dynamic memory OFF as tends to grow too much

- CPU:
    - set 4 virtual processors (I think total on my laptop was 8 physical cores)

- Hard drive:
    - 20 Gb in size

### Article about using the docker on the HOST machine

(I could not get this to connect)

Article about using (NOT running) docker inside a VM hosted on Windows:

https://medium.com/@sebagomez/installing-the-docker-client-on-ubuntus-windows-subsystem-for-linux-612b392a44c4

Also has another way of installing docker, that could avoid issue with hard-coding `docker-compose` version ?

