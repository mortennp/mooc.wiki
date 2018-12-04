* For float data types use linspace instead of arange because of limited float precision.
* In contrast to other “vector languages” the multiply operator * is element-wise.
* For matrix product use @ or matmul (or dot).
* Operators like += and *= work in-place
* Use axis parameter in min, max, sum, cumsum etc.
* a[0:6:2] = -1000 is same as a[:6:2] = -1000
* Use np.vectorize to define own broadcasting functions
* Use np.fromfunction to initialize an array from a function taking indices as args
* a[ : :-1] # reversed a
* For mdim arrays there is one index pr axis, separated by comma:  b[1:3, : ]
* If trailing index is omitted entire slice is assumed a[-1] eq a[-1, :]
* Dots/ellipsis is “as many colons as necessary to produce a valid indexing tuple for the array in question”: x[4,...,5,:] eq x[4,:,:,5,:]
* Default iterator is over rows, and  “in a.flat” is over all elements
* To create a flattened array use a.ravel().
* Transpose done by a.T.
* Stacking with vstack and hstack, column_stack, rowstack.
* In general, for arrays of with more than two dimensions, hstack stacks along their second axes, vstack stacks along their first axes, and concatenate allows for an optional arguments giving the number of the axis along which the concatenation should happen.
* hsplit, vsplit, and array_split
* Simple assignment is by reference: a = b implies True == a is b
* Array params in function calls are by reference too
* Views are different object ids, but looking at, and changing the same data.
* Broadcasting rules:
  * Broadcasting allows universal functions to deal in a meaningful way with inputs that do not have exactly the same shape.
  * The first rule of broadcasting is that if all input arrays do not have the same number of dimensions, a “1” will be repeatedly prepended to the shapes of the smaller arrays until all the arrays have the same number of dimensions.
  * The second rule of broadcasting ensures that arrays with a size of 1 along a particular dimension act as if they had the size of the array with the largest shape along that dimension. The value of the array element is assumed to be the same along that dimension for the “broadcast” array
* Fancy indexing of arrays with arrays of integers or arrays of Booleans can produce output the same shape as the index array.
* When indexing with Booleans shape of index must be same as array that is indexed