#Define this image to inherit from the "ubuntu" base image
#https://hub.docker.com/_/ubuntu
#https://docs.docker.com/engine/reference/builder/#from
FROM ubuntu

# Copy source code in the ./code directory into /opt/gowebapp
#https://docs.docker.com/engine/reference/builder/#copy
COPY ./code /opt/gowebapp

# Copy the application config in the ./config directory into /opt/gowebapp/config
COPY ./config /opt/gowebapp/config

# Expose the webserver on port 80 and change working directory to /opt/gowebapp
EXPOSE 80
WORKDIR /opt/gowebapp

#Define an entrypoint for this image which executes the gowebapp application when the container starts
#https://docs.docker.com/engine/reference/builder/#entrypoint
ENTRYPOINT ["/opt/gowebapp/gowebapp"]
