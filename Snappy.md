
# Enlaces

* https://developer.ubuntu.com/en/snappy/

# Snappy en KVM

Lanzar la máquina virtual:

    kvm -m 512 -redir :8090::80 -redir :8022::22 ubuntu-15.04-snappy-amd64-generic.img