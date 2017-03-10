This guide will focus on installing genieacs-sim on a typical desktop system, as is Ubuntu 16.04 Desktop version. In the future we will write guides to install it on Debian, Raspbian, CentOS...

We will install all in the current user's home directory

# Installing Node.js

In [package.json](https://github.com/zaidka/genieacs-sim/blob/master/package.json) is specified to install Node.js version 6.9.2 or higher. Let's install it:

    cd ~
    sudo apt install curl -y #In case curl is not installed
    curl -sL https://deb.nodesource.com/setup_6.x -o nodesource_setup.sh
    sudo bash nodesource_setup.sh
    sudo apt install nodejs -y

To solve some problems with node-gyp, let's install it first:

    sudo npm install -g node-gyp
    cd node_modules/libxmljs
    node-gyp rebuild

# Installing genieacs-sim

    cd ~
    git clone https://github.com/zaidka/genieacs-sim.git
    cd genieacs-sim
    npm install

