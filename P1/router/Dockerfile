# Dockerfile for a Network Router Simulation.

# This Dockerfile is designed to create a more complex container image
# that can run actual routing protocols, like BGP, OFPF, and IS-IS.

# We will simulate our network router in this container.

FROM frrouting/frr:latest

RUN apk add bash iproute2

# Tell FRRouting to enable the daemons we want to run.
RUN sed -i 's/bgpd=no/bgpd=yes/' /etc/frr/daemons && \
    sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons && \
    sed -i 's/isisd=no/isisd=yes/' /etc/frr/daemons && \
    sed -i 's/zebra=no/zebra=yes/' /etc/frr/daemons
