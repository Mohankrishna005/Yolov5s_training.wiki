#  STEPS FOR MODEL TRAINING
 
## DATA SPLITING

## STEP-1 
```

nano split.py
```
AFTER CHANGEING PATHS RUN THIS 
```
  python3 split.py
```
## STEP-2
```
   docker ps
```
## STEP-3
```
    docker start training_container2  
```
## STEP-4
```
    docker exec -it training_container2 bash 
```
## STEP-5
```
    cd 
    cd yolov5_training/yolov5/
    conda activate yolo
```
## STEP-6
 
**COPY THE FILE TO TRAINING CONTAINER FROM HOST**
```
     docker cp <file_name> training_container2:/root/ 
```
AFTER COPYING FILES TO TRAINING CONTAINER  

GO TO TRAINING CONTAINER PATH 

## STEP-7
```
     cd data/
```
 CREATE YOUR NANO FILE 
```
     nano <file_name>.yaml
```
EDIT THE NANO FILE ACCORDING TO THE CLASSES
```
  train: /root/train_data/images/train/  # train images (relative to 'path') 
  val: /root/train_data/images/val/  # val images (relative to 'path') 

  # Classes
  nc: 9 # number of classes
  names: ['face', 'mask-1', 'mask-2', 'mask-3', 'eyewear', 'person', 'helmet', 'weapons', 'mas1']  # class names
```
AFTER EDITING THE NANO FILE GO BACK TO YOLOV5
```
  cd ..
```
## STEP-8

FOR IMG 320
```
  python3 train.py --img 320 --data data/<FILE_NAME>.yaml --batch 32 --epochs 1200 --cfg models/yolov5s.yaml --weights yolov5s.pt --hyp data/hyps/hyp.scratch-low.yaml --device 0
```
FOR 640 IMG USE THIS 
```
python3 train.py --img 640 --data data/<FILE_NAME>.yaml --batch 32 --epochs 1200 --cfg models/yolov5s.yaml --weights yolov5s.pt --hyp data/hyps/hyp.scratch-low.yaml --device 0
```
FOR PREVIOUS MODEL AND NEW DATA
```
python3 train.py --img 640 --data data/mukandsumi.yaml --batch 32 --epochs 200 --cfg models/yolov5m.yaml --hyp data/hyps/hyp.scratch-med.yaml --weights runs/train/exp41/weights/last.pt --device 0
```

AFTER COMPLETING THE TRAINING THE FILE IS SAVED LIKE THIS 

  **_runs/train/exp14_**

## STEP-9

FOR CHECKING RESULTS
```
    cd runs/train/exp14
```

 AFTER THIS WE NEED TO GO TO WEIGHTS FILE

```
    cd weights/
```
## STEP-10

COPY THE last.pt FILE IN THE HOST 
```
   docker cp training_container2:root/yolov5_training/yolov5/runs/train/exp9/weights/last.pt .
```

# MODEL CONVERSION USING LAST.PT

## STEP-1

IN HOST  
```
   docker ps
```
 ## STEP-2 
```
docker exec -it openvino_container bash 
```
## STEP-3 

GO INSIDE THE OPENVINO_CONTAINER 
```
   cd

   cd /opt/intel/openvino_2021.4.752/deployment_tools/model_optimizer/ 

   ls
```
## STEP-4 

OPEN A NEW TERMINAL AND COPY THE LAST.PT TO OPENVINO_CONTAINER
```
    docker cp last.pt openvino_container:/opt/intel/openvino_2021.4.752/deployment_tools/model_optimizer/.
```
GO BACK TO THE PREVIOUS OPENVINO_CONTAINER

## STEP-5

CONVERT  last.pt tp last.pb
```
   python3 /home/yolov5/export.py --img 320 --weights last.pt --include pb
```
## STEP-6
NOW last.pb TO  OPENVINO (.bin , .xml, .mapping) 
```
   python3 mo_tf.py --input_model last.pb --output_dir . 
```

## STEP-7

GO TO HOST OR NEW TERMINAL TO SAVE THE RESULT
```
     docker cp  openvino_container:/opt/intel/openvino_2021.4.752/deployment_tools/model_optimizer/last.bin .

     docker cp  openvino_container:/opt/intel/openvino_2021.4.752/deployment_tools/model_optimizer/last.xml .

     docker cp  openvino_container:/opt/intel/openvino_2021.4.752/deployment_tools/model_optimizer/last.mapping .
```