I began the fork of this project after working through install issues from the various clones I had come across. If you've been trying an install and receiving the following after installation, the GoLang update in the /scripts/install_honeymap.sh should fix the issue and worked successfully in my install.

This addresses the following:
honeymap                         FATAL     can't find command '/opt/honeymap/server/server'

The original file looked like this:
# Install a decent version of golang
if [ "$(uname -m)" == "x86_64" ] ;
then
    GO_PACKAGE="go1.12.1.linux-amd64.tar.gz"
else
    GO_PACKAGE="go1.12.1.linux-386.tar.gz"
fi

I've updated to this:
# Install a decent version of golang
if [ "$(uname -m)" == "x86_64" ] ;
then
    GO_PACKAGE="go1.17.3.linux-amd64.tar.gz"
else
    GO_PACKAGE="go1.17.3.linux-386.tar.gz"
fi