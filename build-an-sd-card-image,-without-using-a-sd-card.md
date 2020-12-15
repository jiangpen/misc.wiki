# Using loopback device
1) create a 2G image file and fill in data as 0xff

```cat /dev/zero | tr "\000" "\377"| dd count=2025848832 iflag=count_bytes of=image.img```

2) passing -P  that can now use tools like fdisk to partition the 'disk' mapped via /dev/loopX

```sudo losetup -fP image.img```

3) run `losetup --list` to see which loopback device it used.
4) run fdisk and copying on /dev/loop5, here create some partition by using fdisk
```
Device       Boot   Start     End Sectors  Size Id Type
/dev/loop5p1         2048   67583   65536   32M 81 Minix / old Linux
/dev/loop5p2        67584   83967   16384    8M 53 OnTrack DM6 Aux3
/dev/loop5p3        83968 2131967 2048000 1000M 83 Linux
/dev/loop5p4      2131968 3956735 1824768  891M  5 Extended
/dev/loop5p5      2134016 3362815 1228800  600M 83 Linux
/dev/loop5p6      3364864 3956735  591872  289M 83 Linux

```
5) Now the image.img file has all info in, and can easy to distribute for 2G sdcard. To verify, do `dd if=image.img of=/dev/sdc bs=1M`
to a sdcard to see if the data has been programmed successfully.

# Build sd card image from docker 
```
sudo docker run -v /dev:/dev --privileged --hostname="Docker$(hostname)" -t -d --mount src="$(pwd)/$DHOME",target=/home,type=bind --name $BMN ubuntu:xenial 
cat <<EOF |sudo docker exec --interactive $BMN bash -e
apt-get update > /dev/null
apt-get -q install --yes sudo  > /dev/null
useradd -m -s /bin/sh pjiang
echo pjiang:password | chpasswd
usermod -aG sudo pjiang
adduser pjiang sudo
echo "$USER ALL=(ALL) NOPASSWD: ALL" | sudo EDITOR='tee -a' visudo
echo "pjiang ALL=(ALL) NOPASSWD: ALL" | sudo EDITOR='tee -a' visudo
EOF
cat <<EOF |sudo docker exec -w /home/pjiang --interactive $BMN bash -e
sudo su - pjiang
cd /home/pjiang/
set -e
#clone code from git, must be a script, for example test.sh
test.sh 
EOF
```
# The test.sh
```
    cat /dev/zero | tr "\000" "\377"| dd count=2025848832 iflag=count_bytes of=2gb.img
    mloop=$(sudo losetup -fP --show 2gb.img)
    #run fdisk here to partition as normal sdcard, and dd data to image
    bzip2 -9c 2gb.img  > "$bzname"
    sudo losetup -d "$mloop"
```