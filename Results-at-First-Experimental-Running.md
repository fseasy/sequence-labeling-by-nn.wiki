Last day , we've finish the main structure for postagger based on CNN library . And then , we have try to run it on the total postaging data . 

Results are following :

**Dataset**

|      dataset     |   sentence number | word-tags pair number |
|------------------|-------------------|-----------------------|
|   Training       | 337,422           | 7,720,621             |
|   Developing     | 8,000             |  -                    |

**Model Info**

|   KEY                         |  VALUE       | notes |
|-------------------------------|--------------|--------------------------|
|word dict size                 | 176,047      | build from training data |
|word embedding dimension       | 50           | randomize initialization |
|BI-LSTM hidden Layer dimension | 100          | -                        |
|BI-LSTM stacked layers number  |  1           | -                        |
|Tag hidden dimension           | 32           | -                        |
|Tag output dimension(tag number)| <del>29</del> 29\*  | build from training data |

\* BUG . An UNK has been add to TAG dict . it shouldn't .

**Runing Status**

| Training Epoch | Training Acc | validation Acc |             Speed      |   Memory cost  |
|----------------|---------------|----------------|-----------------------|----------------|
|       1        |   94.01%      |     -          |   avg 126s / 10k samples |    -        |
|       2        |   96.74%      |     43.02%     |   avg 144s / 10k samples |    -        |
|       3        |   97.26%      |     -          |   avg 142s / 10k samples |    -        |
|       4        |   97.60%      |     42.43%     |   avg 140s / 10k samples |   0.984GB   |


Some bug is found(epoch time statistics) , and information should be more complete .(print developing data tag numbers) 

###BUG

An big bug founded in program : using `rectify` as the activation function in training while using `tanh` at predict(devel) . 

The carelessness makes the fault , so as the bad `copy code for similar logic` behavious . Absolutely , it is needed to build another function for predict instead of adding an flag at training function , in my opinion .

what's more , tag dict shoudn't add the UNK .

###Next

From the results , the model may have been overfiting . but we should first complete the model .

1. Fix current bug found 

2. complete current training program

    1. add `train` , `test` commands

    2. save the best model(best ACC on developing dataset) instead of the last model

3. using pre-trained word embedding

4. Train and statistic developing result