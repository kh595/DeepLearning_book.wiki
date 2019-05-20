비교
* machine learning
  * linear
  * convex
     * global minimum
     * converge
* deep learning
  * non linear
  * non convex
    * local minimum
    * (stochastic) gradient descent
    * no converge guarantee

maximum log-likelihood
* = minimize the mean squared error
   * 다만
      * linear model 에서 성립
      * 우리의 모델이 predict the mean of gaussian 일 때 성립
   * gradient descent 사용시 성능 나쁨
      * graient 가 saturate
 * cross-entropy
    * between 
       * the training data
       * and the model's predictions as the cost function
    * = negative log likelihood

MLE 를 하려면
  * sigmoid / softmax 를 사용