it is also called as 'moving average' or 'rolling average'

In statistics, a moving average (rolling average or running average) is a calculation to analyze data points by creating series of averages of different subsets of the full data set. It is also called a moving mean (MM)[1] or rolling mean and is a type of finite impulse response filter. Variations include: simple, and cumulative, or weighted forms (described below).

### Simple moving average
In financial applications a simple moving average (SMA) is the unweighted mean of the previous n data. However, in science and engineering the mean is normally taken from an equal number of data on either side of a central value. This ensures that variations in the mean are aligned with the variations in the data rather than being shifted in time. An example of a simple equally weighted running mean for a n-day sample of closing price is the mean of the previous n days' closing prices.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/d6a4be8da388bfd94fc368c98db6e8064ecd2746)

### Exponential moving average
An exponential moving average (EMA), also known as an exponentially weighted moving average (EWMA),[5] is a type of infinite impulse response filter that applies weighting factors which decrease exponentially. The weighting for each older datum decreases exponentially, never reaching zero. The graph at right shows an example of the weight decrease.

The EMA for a series Y may be calculated recursively:
![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/ba/Exponential_moving_average_weights_N%3D15.png/220px-Exponential_moving_average_weights_N%3D15.png)

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/54ece5e7437b18e4955d3e8894426eb819f9eda6)

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/7f9c3fc77e5b4b861ec17ed940aec7b5633ae0b0)