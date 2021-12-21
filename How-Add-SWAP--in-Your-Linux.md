# -----------------****Add SWAP IN UBUNTU****-------------------------

1) to show current swap if available if not show then add swap bitch 
```bash
sudo swapon --show
```

2)Add SWAP memory in GB
```bash
sudo fallocate -l 10G /swapfile
```      



if your machine tatti and not work above, then try this

```bash
   sudo dd if=/dev/zero of=/swapfile bs=1024 count=4M
   ```   
 (1K * 4M = 4 GiB)

Now You Proposed A Girl Now Time For **Ghapaghap**

3) She Needs Permission
```bash
sudo chmod 600 /swapfile
```  

``sudo mkswap /swapfile``      : if she got permission from papa, then she made area for your dick

``sudo swapon /swapfile``      : then Ghapaghap IS ACTIVE

``sudo nano /etc/fstab``        : Edit Her Mind and make her yours permanent 

``/swapfile swap swap defaults 0 0``     : put this(sperm) inside her


``sudo swapon --show``          :  Now check again using prega News (She is pregnant or not)


IF YES THEN RESULT IS

``NAME      TYPE SIZE USED PRIO        
/swapfile file  20G   0B   -2``