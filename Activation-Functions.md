Activation functions are a key part of neurons in neural networks, as they apply operations to the dot product of the input vector and the weight vector. The main functions include: ReLu, Sigmoid function, and Tanh,. I will talk through each of the functions to explain how they work and why they are used. The gradients of these functions are also used to calculate loss in back propagation so I will reference the equation for the derivative

- ### Sigmoid function

The sigmoid function is used to compress the dot product into a value between 0 and 1. It is one of the most commonly used activation functions due to  it having a soft gradient near zero, allowing for a range of medium values. It is calculated using the equation ${ \sigma(x) = \frac{1}{1+ e^{-x}} }$. The shape of the function is shown below:

 
![image](https://github.com/user-attachments/assets/c35d161f-d36e-464b-b5e5-55fe7c9a96c0)

The derivative is needed to calculate loss, which is calculated by ${ \sigma '(x) = \sigma (x) \times (1- \sigma (x)) }$
- ### ReLu function

ReLu function compresses numbers between zero to infinity, by re-assigning values less than zero, to zero. It is the simplest of the activation functions and therefore is quicker to execute as there is no complex mathematical functions needed. It the function is as shown below.
`if(x<0){
                return 0.0;
            }
            else{
                return x;
            }`

- ### Tanh function

The hyperbolic tan function utilises exponentials to get a similar shape to the sigmoid function, but instead has a range of (-1, 1). It has a steeper gradient near zero, meaning that more values are closer to the extremities of the range. This makes it good for classification models as it reduces the number of datapoints which are inconclusive. It is formed from the equation ${ f(x)=  \frac{e^x - e^{-x}}{e^x + e^{-x}} }$. The shape of the curve is

![image](https://github.com/user-attachments/assets/c0eeec0d-a837-408c-8275-f55541c52616)


