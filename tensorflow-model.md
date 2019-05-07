# tensorflow model Summarize
* saveV1 ckpt
* * 保存ckpt单文件，仅保存训练过程中的weight/biases/or...
* * 使用show_ckpt.py进行查看
‘’‘python
# import the inspect_checkpoint library
from tensorflow.python.tools import inspect_checkpoint as chkp
import sys
# print all tensors in checkpoint file
chkp.print_tensors_in_checkpoint_file(sys.argv[1], tensor_name='', all_tensors=True)
* saveV2 ckpt
* * 
* pb
