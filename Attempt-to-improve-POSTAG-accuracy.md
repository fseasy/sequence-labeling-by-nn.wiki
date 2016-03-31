As the experiment shows , we got about 96% accuracy which is less than 97% of LTP POSTAGER in the same dataset . Something need to be done for improving the accuracy , or this repository may be doesn't make sense .

Following @OnePlus , a series of action will be done .

1. More epoch and more frequently validation [done]

    30 epoch has been demonstrated and validate at every 50K samples . 
    
    After the start of several epoches , As the increasing of training epoch , training accuracy increase slowly at level 98% , and end with 98.87% at the last epoch . But validation result seems not always keep slight improving . It get the best result **96.33%** between epoch 13 and 14 . After that , it slowly decreasing and keep around 96.1% . We saved the best model , and get 96.33% at test .

    **As the result , it seems that it is the limit of our model or corpus processing , instead of times of training iterating .**

2. Statistic incorrect tags' info[TODO]

3. corpus processing or feature engineering[TODO]

4. Check current Model[TODO]
    
    \-noise processing

    \+dropout    

5. update model(+CRF)[TODO] 



