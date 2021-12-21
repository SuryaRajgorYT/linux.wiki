# -----------------**Add SWAP IN UBUNTU**-------------------------

``sudo swapon --show``   : to show current swap if available if not show then add swap bitch 

``sudo fallocate -l 10G /swapfile``      

: add SWAP memory in GB

if your machine tatti and not work above, then try this

```bash
   sudo dd if=/dev/zero of=/swapfile bs=1024 count=4M
   ```   
 : (1K * 4M = 4 GiB)

``sudo chmod 600 /swapfile``   : She Needs Permission

``sudo mkswap /swapfile``      : if she got permission from papa, then she made area for your dick

``sudo swapon /swapfile``      : then Ghapaghap IS ACTIVE

``sudo nano /etc/fstab``        : Edit Her Mind and make her yours permanent 

``/swapfile swap swap defaults 0 0``     : put this(sperm) inside her


``sudo swapon --show``          :  Now check again using prega News (She is pregnant or not)


IF YES THEN RESULT IS

``NAME      TYPE SIZE USED PRIO        
/swapfile file  20G   0B   -2``