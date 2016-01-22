LINTools script requires quite a few dependencies and installing them all can take a long time and be fairly cumbersome. To circumvent this problem, we have provided you with a Dockerfile - file that contains allows you to have exactly the same virtual machine developers are using! This means that there will be no interlibrary dependancy problems, or mysterious missing libraries - the instructions have been tested and are working.

1 Install [Docker](https://www.docker.com). Docker will create a container containing filesystem with all required software already installed, as well as the latest distribution of LINTools. 

2 Once you have tested that your Docker installation is functional, you can build a container. For that you will need that Dockerfile we mentioned previously! A Dockerfile is essentially a text file containing instructions for installation, so you can obtain the Dockerfile in two ways:
* cloning the lintools repository
* copying the text from Dockerfile on GitHub

    `cd mydockerbuild
    touch Dockerfile
    open -e Dockerfile`
The building happens in the directory where the Dockerfile is saved. With the docker-machine running:


    `docker build -t lintools .`
