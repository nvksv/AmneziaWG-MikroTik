ARG ALPINE_VERSION=3.24
ARG GOLANG_VERSION=1.27rc2
#Change ARCHITECTURE argument to "arm64" or "arm" or "amd64"
ARG ARCHITECTURE=arm

#--------------------------------Builder--------------------------------

FROM golang:${GOLANG_VERSION}-alpine${ALPINE_VERSION} AS builder

RUN << EOM
	apk update && apk add --no-cache git make bash build-base linux-headers
	git clone https://github.com/amnezia-vpn/amneziawg-go.git
	git clone https://github.com/amnezia-vpn/amneziawg-tools.git
	cd /go/amneziawg-go && \
		GOOS=linux GOARCH=${ARCHITECTURE} make
	cd /go/amneziawg-tools/src && \
		GOOS=linux GOARCH=${ARCHITECTURE} make
EOM

#--------------------------------Image--------------------------------

FROM alpine:${ALPINE_VERSION}
RUN << EOM
	set -ex;
	
	apk update
	apk add --no-cache bash openrc iptables ip6tables iptables-legacy iproute2 openresolv vlan
    
    modprobe 8021q
	echo "8021q" >> /etc/modules

    mkdir -p /etc/amnezia/amneziawg/
EOM

COPY --from=builder /go/amneziawg-go/amneziawg-go /usr/bin/amneziawg-go
COPY --from=builder /go/amneziawg-tools/src/wg /usr/bin/awg
COPY --from=builder /go/amneziawg-tools/src/wg-quick/linux.bash /usr/bin/awg-quick
COPY wireguard-fs /

RUN << EOM
    sed -i 's/^\(tty\d\:\:\)/#\1/' /etc/inittab
    sed -i \
        -e 's/^#\?rc_env_allow=.*/rc_env_allow="\*"/' \
        -e 's/^#\?rc_sys=.*/rc_sys="docker"/' \
        /etc/rc.conf
    sed -i \
        -e 's/VSERVER/DOCKER/' \
        -e 's/checkpath -d "$RC_SVCDIR"/mkdir "$RC_SVCDIR"/' \
        /usr/libexec/rc/sh/init.sh
    rm \
        /etc/init.d/hwdrivers \
        /etc/init.d/machine-id
	sed -i 's/cmd sysctl -q \(.*\?\)=\(.*\)/[[ "$(sysctl -n \1)" != "\2" ]] \&\& \0/' /usr/bin/awg-quick

	rm /usr/sbin/iptables && ln -s /usr/sbin/iptables-legacy /usr/sbin/iptables 
	rm /usr/sbin/ip6tables && ln -s /usr/sbin/ip6tables-legacy /usr/sbin/ip6tables

	rc-update add wg-quick default

	echo -e " \n\
    net.ipv4.ip_forward = 1 \n\
	net.ipv6.conf.default.forwarding=1 \n\
	net.ipv6.conf.all.forwarding = 1 \n\ 
    " | sed -e 's/^\s\+//g' | tee -a /etc/sysctl.conf
	
	sed -i 's/^tty/#tty/' /etc/inittab
EOM

ENTRYPOINT ["/sbin/init"]

#https://hub.docker.com/_/golang
#https://hub.docker.com/_/alpine
#https://github.com/tailscale/tailscale/issues/10540