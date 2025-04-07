### Requirements:
* Hardware - Redpitaya 122-16
* Software packages - console software 

This page intends to be a: 
* one-stop shop, 
* step-by-step recipe with screenshots of outputs 

### Connect Redpitaya to your computer

Connect the Redpitaya board to your computer using the LAN cable (red color). After 30 seconds, open your internet browser and type in the address provided on your Redpitaya

The browser should look like the below; select the "System" button: 
![image](https://github.com/mri4all/console/assets/30870273/97c87ed3-9b74-4cb3-97f0-c2506c1f8381)

Choose the network manager:
![image](https://github.com/mri4all/console/assets/30870273/c02724e8-2dbe-400d-8954-0e9fee418c4f)

You should now be able to get the IP address for your Redpitaya:
![image](https://github.com/mri4all/console/assets/30870273/4136c0bd-27de-4175-b1ca-aaeaa511ed40)

You are now ready to install the MaRCoS on RedPitaya

### MaRCoS setup
* For quickstart, please see [this](https://github.com/orgs/mri4all/discussions/3) discussion
* For another detailed wiki, please visit MaRCoS [here](https://github.com/vnegnev/marcos_extras/wiki)

Clone the MRI4ALL console repository and go to the subfolder:
```
console/external/marcos_extras
```

After every power-up of the Red Pitaya, execute the following steps (replacing the shown IP address with the IP of your RP board): <br/>
**Step 1:** From client computer - from marcos_extras: 
`./copy_bitstream.sh 169.254.188.86 rp-122`
The root password is "root" (this has to be entered multiple time)
Make sure marcos_client/local_config.py is also updated with your IP address for the Redpitaya
Sample output:
<img width="612" alt="image" src="https://github.com/mri4all/console/assets/30870273/ee1cb729-a616-4b8c-b860-54d362beef8a">

if it doesn't work, try `./marcos_setup.sh 169.254.188.86 rp-122`

**Step 2:** Access the RedPitaya using a terminal/command window, replace your IP from Redpitaya setup and type below
`ssh root@169.254.188.86`
Again, use the root password from above

Once you are connected to the Redpitaya, type: 
`~/marcos_server`

The server should start, and your screen should show:
<img width="612" alt="image" src="https://github.com/mri4all/console/assets/30870273/5103f2ff-f1e8-4a39-bad7-01c2614275af">

## Requesting the IP4 address from command-line

`curl http://rp-f09a0f.local/get_eth0_status`
