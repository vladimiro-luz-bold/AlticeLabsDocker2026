FROM alpine:3.9.3
LABEL maintainer="Altice"

#Setting a default value to Argument WELCOME_USER
ARG WELCOME_USER=Altice
RUN echo "Welcome $WELCOME_USER, to Altice Labs!" > message.txt
CMD ["cat", "message.txt"]

