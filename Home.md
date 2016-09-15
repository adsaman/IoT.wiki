
# Sistemas embebidos

* https://www.yoctoproject.org/
* http://www.openembedded.org/wiki/Main_Page
* https://buildroot.org/
* ~~http://www.emdebian.org/~~ (As of July 2014, updates to the Emdebian distributions ceased. There will be no further updates and no further stable releases.)



# Sistemas en RAM

* http://cmrg.fifthhorseman.net/wiki/debirf

Arrancar iso con kvm:

    kvm -m 512 -serial stdio -net nic -net user -cdrom debirf-minimal_stable_3.16.0-4-amd64.iso