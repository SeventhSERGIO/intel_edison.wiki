### **Download mosquitto from mosquitto.org**
`wget https://mosquitto.org/files/source/mosquitto-1.3.5.tar.gz`
### **Extract the archive**
`tar xzf mosquitto-1.3.5.tar.gz`
***
`cd mosquitto-1.3.5`
### **Build**
`make WITH_SRV=no`
### **Create user mosquitto**
`adduser mosquitto`
### **Test**
`cd test/broker`
***
`make test`
***
`cd ../../`
### **Install**
`cp client/mosquitto_pub /usr/bin`
***
`cp client/mosquitto_sub /usr/bin`
***
`cp lib/libmosquitto.so.1 /usr/lib`
***
`cp src/mosquitto /usr/bin`
### **Mosquitto broker**
`mosquitto -p 1993`
***
`mosquitto_sub -h 192.168.1.89 -p 1993 -t test`
***
`mosquitto_pub -h 192.168.1.89 -p 1993 -t test -m "Hello Communications Learners!"`

`sudo kill mosquitto`