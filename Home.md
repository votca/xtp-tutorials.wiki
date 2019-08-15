Welcome to the xtp-tutorials wiki!

Install docker:

`docker pull votca/votca:development`

Start docker

`docker run --volume="$HOME/.Xauthority:/home/votca/.Xauthority:rw" --net=host --env="DISPLAY" -it votca/votca:development /bin/bash`

In docker

`source /usr/bin/VOTCARC.bash`

`sudo apt install jmol`


