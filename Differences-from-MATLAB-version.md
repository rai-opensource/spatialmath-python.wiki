# Differences from MATLAB

When a sequence of matrices is returned:

* for MATLAB the i'th element in the sequence is `A(:,:,i)`
* for Python the i'th element in the sequence is `A[i,:,:]`