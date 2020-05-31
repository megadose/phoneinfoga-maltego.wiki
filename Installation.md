## 💡 Prerequisite
[Python 3](https://www.python.org/downloads/)

# First step 
In ubuntu/debian ```apt-get install psmisc```

Red hat/fedore ```yum install psmisc```

# Second step [install phoneinfoga](https://sundowndev.github.io/PhoneInfoga/install/)
```# Download the archive
curl -L "https://github.com/sundowndev/phoneinfoga/releases/download/v2.0.8/phoneinfoga_$(uname -s)_$(uname -m).tar.gz" -o phoneinfoga.tar.gz

# Extract the binary
tar xfv phoneinfoga.tar.gz

# Run the software
./phoneinfoga --help

# You can install it globally
mv ./phoneinfoga /usr/bin/phoneinfoga
```
# Third step
``` git clone https://github.com/megadose/phoneinfoga-maltego.git```

# Fourd and final step config the transforms
![](https://raw.githubusercontent.com/megadose/phoneinfoga-maltego/master/installation-image/1.png)
### Click New Local Transforms
![](https://raw.githubusercontent.com/megadose/phoneinfoga-maltego/master/installation-image/2.png)
### Click To Next
![](https://raw.githubusercontent.com/megadose/phoneinfoga-maltego/master/installation-image/3.png)
### Click To Finish
## Enjoy
![](https://github.com/megadose/phoneinfoga-maltego/raw/master/demo.gif)

