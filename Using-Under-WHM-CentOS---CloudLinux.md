This guide will help you setup and use this tool under WHM CentOS / CloudLinux servers.

If you're here, by now you know running multi-socks out-of-the-box under a WHM server won't work. You'll get a bunch of errors and won't be usable.

This issue was caused by the old version of Python included on CentOS / CloudLinux. The best way to solve this is to install a different version of Python side-by-side with the system older version (so you won't break yum or anything) and then run multi-scoks on a virtual env.

You can follow this introductions in order to get it working...

# Install a compatible Python
`````
sudo yum groupinstall -y development
sudo yum install -y zlib-dev openssl-devel sqlite-devel bzip2-devel    
wget https://www.python.org/ftp/python/2.7.6/Python-2.7.6.tgz
tar xzf Python-2.7.6.tgz
cd Python-2.7.6
./configure --prefix=/usr/local
sudo make
sudo make alt install
`````
This will install a secondary Python at /usr/local. Your system Python will sill be the older version. You can invoke the old version using `python` or the newer one using `python2.7` directly into your console.

You can check if everything is fine by issuing:
`````
user@server [~]# python -V
Python 2.6.6
user@server [~]# python2.7 -V
Python 2.7.6
user@server [~]# 
`````
As you can see, the two versions are installed and working without conflicting with each other!

# Install PIP
`````
wget https://bootstrap.pypa.io/get-pip.py
python get-pip.py --no-index --find-links=/local/copies # Maybe ignore this line... keep going if error.
python get-pip.py --user
pip install virtualenv
`````

# Setup virtual env

A virtualenv works like a sandbox where you can run a specific version of Python with its own plugins. Its basically a folder. So, create a folder for your project like `~/projectFolder` and `cd` to it.

`````
mkdir ~/projectFolder
cd ~/projectFolder
virtualenv -p /usr/local/bin/python2.7 ~/projectFolder
`````
# Activate the virtualenv
`````
source ~/projectFolder/bin/activate
`````
Now your console should have the project name at the begging.

# Install Twistd and multi-socks
````` 
pip install Twisted
wget https://github.com/aivarsk/multi-socks/archive/master.zip
unzip master.zip
cp multi-socks-master/* . -R
python setup.py install
`````

Now you can run multi-socks: `twistd multi-socks -a x.x.x.x:yy -w ip.txt`.
Once you're finished, you should exit the virtual env by issuing:

`````
deactivate
`````

**Please Note**: Every time you need to launch multi-socks, you really need to activate the virtual env by issuing:
`````
cd /projectFolder
source ~/projectFolder/bin/activate
`````
Only this way you'll be sure to be running the right version of Python.

**Warning**: Never ever consider replacing the system version of Python on CentOS or CloudLinux with the new version, this will break yum and a bunch of other system tools. Follow the steps I provided on how to install a different version and have them both.