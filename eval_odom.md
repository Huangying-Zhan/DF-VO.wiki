### Evaluation metric
`eval_odom.py` is the evaluation tool used for evaluating KITTI odometry result.
We include several common metrics in evaluating visual odometry, including
* sub-sequence translation drift percentage
* sub-sequence rotation error 
* absolute trajectory error
* relative pose error (translation)
* relative pose error (rotation)

### Usage
To use the tool, there are some possible options.
The basic usage is 
```
# RESULT_PATH contains the camera pose text file, 
# which should be named as 00.txt, 01.txt, ...

python eval_odom.py --result RESULT_PATH
```

The full usage is
```
python eval_odom.py --result RESULT_PATH --align ALIGNMENT_OPTION --seqs X X X
# X is the sequence number
```

### Alignment
Following prior works, certain degrees of alignment can be done in this evaluation script. Pass one of the following argument `--align XXX` to the script, where `XXX` can be,
* scale
* scale_7dof
* 6dof
* 7dof

#### scale
Find a scaling factor that best align the predictions to the ground truth (GT) poses

#### scale_7dof
Find a 6+1 DoF transformation, including translation, rotation, and scaling, that best align the predictions to the GT poses.
After that, only the scaling factor is used to align the predictions to the GT for evaluation.

#### 6dof
Find a 6 DoF transformation, including translation and rotation that best align the predictions to GT poses.

#### 7dof
Find a 6+1 DoF transformation, including translation, rotation, and scaling, that best align the predictions to the GT poses.

#### Which alignment is used?
We mainly use `7dof` alignment for evaluation since the systems are monocular system.
However, for depth models (that metric depths are predicted) trained from stereo sequences, we use `6dof` alignment instead.