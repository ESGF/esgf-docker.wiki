The design and development of the ESGF/Docker services should conform (whenever possible) to the following guidelines.


# Image Hierarchy

ESGF images are built in a hierarchy structure where common libraries, tools and functionality are factored in a parent image, from which more specific images are derived. This design has several benefits:
* All images run the same version of the core OS, libraries and engines such as Centos, Java, Python, SSL, Tomcat, etc.
* It's easy to propagate updates of any of these components to all images.
* Common building instructions are not repeated, in different form, in different Dockerfiles.

The current version of the ESGF image hierarchy is shown in the figure below.

# Image Content

For maximum flexibility, and conforming to the "micro-services" architecture, each ESGF image should contain only one service, interacting with the other ESGF services through publicly exposed endpoints. In some cases though a set of services must be co-located as they cannot function without each other, in which case they should be built into the same image (see for example the esgf-data-node image).

# Image Versioning



# Directory structure

# Supervisor