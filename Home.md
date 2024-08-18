Welcome to the Local-LLM wiki!  
This page is intended for those who want additional technical information related to the main instructions of this project.  

**Linux**  
1. Enabling swap on  
```
sudo dd if=/dev/zero of=/swapfile bs=1MB count=8192  
sudo chmod 600 /swapfile  
sudo mkswap /swapfile  
sudo swapon /swapfile  
swapon --show  
```

**Python**
1. Installing pip for specific python version  
```
curl https://bootstrap.pypa.io/pip/3.7/get-pip.py -o ~/get-pip.py  
python3 ~/get-pip.py  
```