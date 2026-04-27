FROM registry.access.redhat.com/ubi9/python-311:latest

# Set working directory
WORKDIR /opt/app-root/src

# Copy only the source code
COPY src/ ./src/

# No Spark or Java install needed. 
# Just ensure the permissions are correct for OpenShift's random UID policy.
USER root
RUN chown -R 1001:0 /opt/app-root && chmod -R g+rw /opt/app-root

USER 1001

# Execute the script directly with Python
CMD ["python", "src/main.py"]