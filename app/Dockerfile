# Image de base : celle scannee au TP3, referencee par son empreinte
FROM docker.io/library/nginx@sha256:83cc137be6094da4a311e2882a048eb15d463ff06250f4c05dd611d27468bdce

# Correction : mise a jour des 4 paquets vulnerables (BusyBox et zlib)
RUN apk upgrade --no-cache busybox busybox-binsh ssl_client zlib
