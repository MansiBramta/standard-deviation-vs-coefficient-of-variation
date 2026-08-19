# When Bigger Variation Doesn't Mean More Variability #
## Understanding the difference between absolute and relative dispersion through Standard Deviation and Coefficient of Variation. ##



Till now, we have gone through Central Tendencies and then Dispersion. When **Mean**, **Median**, and **Mode** were enough to explain so much about the data, why did we need **Range**, **Variance**, **Standard Deviation**, and **IQR**? To know more, right?

The current stage always feels enough until you know about *what it tells us → what it doesn't tell us → what additional measure helps us answer that question*.

In the search for more, we are here with a new topic of discussion **Coefficient of Variation**.

No, we are not getting off from our earlier topic, *Dispersion*. Rather, I would say we are going to see it from a different perspective — a perspective that you will definitely appreciate once you learn it.

My intention is nowhere to make this purely mathematical or statistical, but more like a daily conversational thing that will come more naturally. So, I would request every reader to hold on to it, and I promise we will learn it together like never before.

So, I want you to look at the line plots first. I will explain later what they are for. Here, I only want us to observe the pattern.

![monthly saving of A and B for year 2022](Monthly_saving_data_for_A_and_B.png)

Yes, they look kind of similar, but as we look at the means and the scale of the values, we can see the difference in the data. So, let us look at our data now.


![monthly saving of A and B for year 2022](data_set2.png)


As we already know:

**Mean of A = 516.67**

**Mean of B = 1000**

Nothing new, right? We already know how to calculate it.

So, let us see **Standard Deviation** *(Dispersion from the Mean in the same units.)*

![Standard Deviation of A](A.png)
![Standard Deviation of B](B.png)


We can see clearly that the SD of B is higher than A, which means B's values have greater absolute spread around their mean than A's values.

Now, we will learn something new **Coefficient of Variation**.

From above, if I ask you what question **Standard Deviation** is asking, and you have to explain it to a non-statistics person, what would you say?

Yes,

*How much are these numbers moving around the average value?*

And if I tell you about **Coefficient of Variation**, it would be,

*How much are these numbers moving as compared to their usual size?*

At first, it might sound confusing, but we can try to simplify this even more.

The formula to find the Coefficient of Variation is: *(SD/MEAN) * 100*

Let us break down this formula.

*SD* → What is the typical spread?

But is this a lot as compared to the data itself? That's why we divide it by the Mean.

But why *Mean* and not *Median* or anything else?

The answer lies in the formulation itself. *SD* is calculated from the deviations of observations from the mean. Therefore, *CV* uses the mean as its reference point. When we want to express that spread relative to the overall level of the data, we use the same reference point, the **Mean**.

We multiply it by 100 to make it more intuitive and express it as a percentage.

We can do *(SD/MEDIAN) * 100* but that is not the standard definition of CV because SD and the mean are mathematically linked, SD measures deviations from the mean, so CV uses the mean as its reference point.

So, let us find out the CV for our data.

![Coeffecient of varience for A and B](Cv.png)

*CV of A > CV of B*

But we just saw that *SD of A < SD of B*.

Here's what exactly is happening:

CV is telling us about the spread, but compared to the usual size of the data.

*B* has more variation in absolute terms, but *A* has more variation relative to its average.

And this is the whole explanation.

I tried to make this as simple as possible because, going forward into Machine Learning algorithms and Data Science, we should be clear about what these statistical measures actually mean rather than simply applying formulas.

And now that we know how much the data varies, there is still one question left, **what does that variation actually look like? Is the data evenly distributed around the mean, or is it pulled more towards one side?** Are the values concentrated around the centre, or do they have heavier or lighter tails? This is where our next topic, **Skewness** and **Kurtosis**, comes in. We will move one step beyond simply asking “How much is the data spread?” and start asking “How is the data distributed?” Because sometimes, the amount of variation alone isn't enough to understand the complete story hidden inside our data.


