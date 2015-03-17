download and install rtpengine

`yum install iptables-devel kernel-devel kernel-headers xmlrpc-c-devel`

`yum install "kernel-devel-uname-r == $(uname -r)"`

    cd /usr/local/src
    git clone https://github.com/sipwise/rtpengine.git
    cd /usr/local/src/rtpengine/daemon && make
    cp rtpengine /usr/local/bin/
    cd /usr/local/src/rtpengine/kernel-module && make && insmod xt_RTPENGINE.ko
    cd /usr/local/src/rtpengine/iptables-extension && make && cp libxt_RTPENGINE.so /lib64/xtables/

start rtpengine stand alone wtih the following command

    /usr/local/bin/rtpengine --interface xxx.xxx.xxx.xxx --listen-ng xxx.xxx.xxx.xxx:60000 -f -m 50000 -M 55000 -E -L 7

systemd setup for rtpengine

    cd /usr/local/src
    git clone https://github.com/etamme/federated-sip.git
    cd federated-sip/scripts
    cp rtpengine.sysconfig /etc/sysconfig/rtpengine
    cp rtpengine.service /etc/systemd/system/