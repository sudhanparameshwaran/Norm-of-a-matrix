# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
	1. start the program and get the matrix as input.   
    2. calculate the maximum obsolute column sum to find the 1-norm
	3. calculate the maximum singular value to find the 2-norm
	4. calculate the maximum obsolute row sum to find the infinity-norm and display all results in two decimal
	places
## Program:
```Python
# Register No: 26019297
# Developed By: Sudhan P
# 1-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"

import numpy as np
mat = np.array (eval(input()))
ans = np.linalg.norm(mat,1)
Norm_of_matrix = "{:.2f}".format(ans)
print(Norm_of_matrix)



# 2-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"

import numpy as np
mat = np.array(eval(input()))
ans = np.linalg.norm(mat, 2)
print(round(ans, 2))





# Infinity Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"

import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,np.inf)
print("{:.2f}".format(ans))




```
## Output:
### 1-Norm of a Matrix
<br><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e4494ade-5101-46a7-90b2-6ffdb6f0a974" />

<br>
<br>

### 2-Norm of a Matrix
<br><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aa39bf61-3b67-4857-bfd7-c4a5dc4b2e90" />

<br>
<br>

### Infinity Norm of a Matrix
<br><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9ea321c9-798f-4ab6-86c8-62e14cdd5667" />


<br>
<br>

## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
