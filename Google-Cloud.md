https://console.cloud.google.com/compute/instances?onCreate=true&hl=nl&inv=1&invt=AblL8g&project=project-predpreygrass


First: SET THE RIGHT NUMBER OF CPUs AND ENVRIONMENTS IN TRAINER.PY!

On the VM Instances page, click the Create Instance button to start configuring a new virtual machine.

[do not yet click "create" yet]

Below the Machine Configuration section, you will find the Boot Disk section.

Scroll Down to the "Boot Disk" Section:

Below the Machine Configuration section, you will find the Boot Disk section.
Configure Boot Disk:

Click Change to customize the disk settings:

Operating System:

Choose the OS (e.g., Ubuntu 22.04 LTS).

Boot Disk Type:

Choose between Standard Persistent Disk (cheaper, slower) or SSD Persistent Disk (faster, more expensive).

Disk Size:

Set the disk size to 20 GB or more if your repository or dataset requires additional space.

After configuring the disk, click Select to save your changes.

Complete the VM Setup:

Finish setting up the other VM options (e.g., machine type, firewall rules) and click Create to launch the instance.


press SSH
```bash
sudo apt update && sudo apt upgrade -y

sudo apt install -y git python3 python3-pip

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

bash Miniconda3-latest-Linux-x86_64.sh

conda create -n predpreygrass python=3.11

conda activate predpreygrass
```

```bash
git clone https://github.com/doesburg11/PredPreyGrass.git
cd PredPreyGrass

pip install -e .

pip install supersuit==3.9.3 

pip install tensorboard==2.18.0 

pip install stable-baselines3[extra]==2.4.0

conda install -y -c conda-forge gcc=12.1.0

```

python predpreygrass/single_objective/eval/evaluate_random_policy.py

python predpreygrass/single_objective/train/train_ppo_parallel_wrapped_aec_env.py

ssh <username>@<external-ip>

petervandoesburg11@34.141.247.47

gcloud compute ssh instance-predpreygrass-32-cores --zone europe-west4-a

gcloud compute scp --recurse instance-predpreygrass-32-cores:/home/petervandoesburg11/PredPreyGrass ~/

**Download output locally**

``` bash
gcloud compute scp --recurse predpreygrass-vm:/home/yourusername/PredPreyGrass ~/Downloads
```

