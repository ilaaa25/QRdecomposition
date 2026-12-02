# Algorithm for QR Decomposition
## Aim:
To implement QR decomposition algorithm using the Gram-Schmidt method.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
1.	Intialize the matrix Q and u
2.	The vector u and e is given by

    ![eqn1](./ex4.jpg)

    ![eqn2](./ex6.jpg)

    ![eqn3](./ex3.jpg)

3.	Obtain the Q matrix   
    ![eqn4](./ex1.jpg)
4.	Construct the upper triangular matrix R
    ![eqn5](./ex2.jpg)



## Program:
### Gram-Schmidt Method
```


'''
Program to QR decomposition using the Gram-Schmit method
Developed by: ILAMARAN M
RegisterNumber:26018720
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
def QR_Decomposition(A):
        A = A.astype(float)
        m,n=A.shape
        Q=np.zeros((n,n))
        R=np.zeros((n,n))
        for j in range(n):
                 v=A[:,j].copy()
                 for i in range(j):
                       R[i,j]=np.dot(Q[:,i],A[:,j])
                       v=v-R[i,j]*Q[:,i]
                 R[j,j]=np.linalg.norm(v)
                 Q[:,j]=v/R[j,j]
        print(f"The Q Matrix is\n {Q}")
        print(f"The R Matrix is\n {R}")
a = np.array(eval(input()))
QR_Decomposition(a)




```

## Output
```
The Q Matrix is
 [[ 0.70710678  0.40824829 -0.57735027]
 [ 0.70710678 -0.40824829  0.57735027]
 [ 0.          0.81649658  0.57735027]]
The R Matrix is
 [[1.41421356 0.70710678 0.70710678]
 [0.         1.22474487 0.40824829]
 [0.         0.         1.15470054]]
```

## Result
Thus the QR decomposition algorithm using the Gram-Schmidt process is written and verified the result.
