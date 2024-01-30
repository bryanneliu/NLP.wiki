# Install Zeppelin Notebook locally
1. Download Zeppelin - Downloading binary package from https://zeppelin.apache.org/docs/0.6.0/install/install.html and https://zeppelin.apache.org/download.html
2. Extract Zeppelin
lbryanne@88665a371696 zeppelin % tar -xvf ~/Downloads/zeppelin-0.10.1-bin-all.tgz
lbryanne@88665a371696 zeppelin % tar -xvf ~/Downloads/zeppelin-0.10.1-bin-netinst.tgz
3. Navigate to Zeppelin Directory
cd zeppelin-0.10.1-bin-all
4. Start Zeppelin
bin/zeppelin-daemon.sh start
5. Access Zeppelin Web Interface
Open your web browser and go to http://localhost:8080
6. Stop Zeppelin
bin/zeppelin-daemon.sh stop