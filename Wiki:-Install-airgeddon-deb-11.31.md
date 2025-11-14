
```
sudo cat /etc/os-release
sudo cp /etc/apt/sources.list /etc/apt/sources.list.backup
echo "# Kali Linux 2022.4 archived repository\ndeb [trusted=yes] http://old.kali.org/kali 2022.4 main contrib non-free\ndeb-src [trusted=yes] http://old.kali.org/kali 2022.4 main contrib non-free" | sudo tee /etc/apt/sources.list
sudo apt update
sudo apt upgrade -y
sudo wget https://old.kali.org/kali/pool/main/a/airgeddon/airgeddon_11.31-0kali1_amd64.deb
sudo dpkg -i airgeddon_11.31-0kali1_amd64.deb
```


```
sudo nano /etc/apt/sources.list

# Kali Linux 2022.4 archived repository
deb [trusted=yes] http://old.kali.org/kali 2022.4 main contrib non-free
deb-src [trusted=yes] http://old.kali.org/kali 2022.4 main contrib non-free
```


```
sudo wget https://old.kali.org/kali/pool/main/a/airgeddon/airgeddon_11.31-0kali1_amd64.deb
sudo dpkg -i airgeddon_11.31-0kali1_amd64.deb
sudo airgeddon 
```