##  STEP-1

```
docker exec-it cluster_container bash
```
Activate the cluster environment, inside the container

```
conda activate cluster
```
## STEP-2 

```
python3 ~/Dataset/Dataset-creation/scripts/clustering.py .
```
## STEP-3

```
nano ~/Dataset/Dataset-creation/scripts/script.conf 
```
<img width="1000" alt="clu" src="https://github.com/user-attachments/assets/eb92c928-fc2b-4c17-a802-3798b409aef8" />

## STEP-4

```
python3 ~/Dataset/Dataset-creation/scripts/random_image.py
```