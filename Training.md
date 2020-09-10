# Dataset

The ArtNet dataset is wedged into the format provided by VOC2007 and the swapped into the easy-faster-rcnn.pytorch process.

# easy-faster-rcnn.pytorch

Training is done using the training scripts from easy-faster-rcnn.pytorch. A good starting point is:
```
python train.py -s=voc2007 -b=resnet101 --batch_size=2 --learning_rate=0.002 --step_lr_sizes="[25000, 35000]" --num_steps_to_snapshot=2000 --num_steps_to_finish=10000
```