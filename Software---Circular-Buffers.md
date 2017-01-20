In the Mooov controller a number of buffers are used, the most important one being the motionBuffer. All buffers are implemented with the same scheme using a:  
* head : what is the oldest item in the buffer  
* level : how many items are in the buffer  
* length : how many items can the buffer hold 

![Circular buffers diagram](https://github.com/Strooom/Mooov/blob/master/Documentation/images/Circular%20Buffers.png)

I prefer this mechanism over a 'head' and 'tail' pointer, as I find the math more logical and simple.