Experiments' result in detail on Postagger is recorded as following \:

####Dataset

|      dataset     |   sentence number | word-tags pair number |
|------------------|-------------------|-----------------------|
|   Training       | 337,422           | 7,720,621             |
|   Developing     | 8,000             |  -                    |
|   Test           | -                 |                 -     |

###Model Structure Info

|   KEY                         |  VALUE       | notes |
|-------------------------------|--------------|--------------------------|
|word dict size                 | 176,047      | build from training data |
|word embedding dimension       | 50           | *various* on different experiment |
|BI-LSTM hidden Layer dimension | 100          | -                        |
|BI-LSTM stacked layers number  |  1           | -                        |
|Tag hidden dimension           | 32           | -                        |
|Tag output dimension(tag number)| 28          | build from training data |

###Experiments

####word embedding with **Randomized** Initialization

| Training Epoch | Training Acc | validation Acc | Speed(seconds / 10k samples)|   Memory cost  |
|----------------|---------------|----------------|----------------------------|----------------|
|       1        |   94.07%      |     94.75%     |   120.71\*                   |    -        |
|       2        |   96.78%      |     95.44%     |   119.58                   |    -        |
|       3        |   97.32%      |     95.62%     |   117.39                   |    -        |
|       4        |   97.62%      |     95.96%     |   115.05                   |    -        |
|       5        |   97.82%      |     96.04%     |   116.06                   |    -        |
|       6        |   97.95%      |     96.02%     |   113.92                   |    -        |
|       7        |   98.06%      |     **96.12%** |   114.01                   |    -        |

\* Runing on Node01

####word embedding loading from *gigawords*

**Hit Rate**

| gigawords embedding number | model word dict size  | hit rate(load successfully) |
|----------------------------|-----------------------|-----------------------------|
|   335,696(0.34 M)          |  176,047(0.18M)       | 95,359/176,047(54.17%)

**Result**

| Training Epoch | Training Acc | validation Acc | Speed(seconds / 10k samples)|   Memory cost  |
|----------------|---------------|----------------|----------------------------|----------------|
|       1        |   93.97%      |     93.60%     |   94.01\*                  |    -        |
|       2        |   95.65%      |     94.45%     |   98.13                    |    -        |
|       3        |   96.23%      |     94.67%     |   111.09                   |    -        |
|       4        |   95.56%      |     95.04%     |   102.25                   |    -        |
|       5        |   96.80%      |     95.20%     |   102.04                   |    -        |
|       6        |   96.95%      |     95.16%     |   101.56                   |    -        |
|       7        |   97.07%      |     **95.28%** |   100.76                   |    -        |

\* runing on Node05

**Analysis**

The accuracy is totally lower than model with randomized initialization . 

May be , only half word embedding hit rate cause the strange result . The conflict came into being with  combination of pre-trained word embedding and randomized initialization .

#### word embedding load from *Sogou-news-corpus*

**Hit Rate**

| gigawords embedding number | model word dict size  | hit rate(load successfully) |
|----------------------------|-----------------------|-----------------------------|
|   1,354,247(1.35 M)        |  176,047(0.18M)       | 119,245/176,047(67.73%)

**Result**

| Training Epoch | Training Acc | validation Acc | Speed(seconds / 10k samples)|   Memory cost  |
|----------------|---------------|----------------|----------------------------|----------------|
|       1        |   93.70%      |     93.02%     |   177.61\*                  |    -        |
|       2        |   95.14%      |     93.81%     |   202.71                    |    -        |
|       3        |   95.68%      |     94.17%     |   213.92                   |    -        |
|       4        |   96.03%      |     94.41%     |   215.28                   |    -        |
|       5        |   -      |     -%     |   -                   |    -        |
|       6        |   -%      |     -%     |  -                   |    -        |
|       7        |   -%      |     - |   -                   |    -        |

\* runing on Node06

**Analysis**

It is so lowly on Node06 , so as the bad accuracy ....


####summarizing

| word embedding initialization method | hit rate | train acc\* | best devel acc | test acc | speed(s/10k) |
|--------------------------------------|----------|-------------|----------------|----------|--------------|
| random                               |  -       |  98.06%     |   **96.12%**   | -        | 114.01(CPU@node01)|
| gigawords                            |  54.17%  |  97.07%     |   95.28%       | -        | 100.76(CPU@node05) |
| sogou-news                           |  67.73   |       -     |     -          | -        | -             |

\* The `train acc` is the result of the epoch where validation get the best result . So as the `test_acc` , `speed`


