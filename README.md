# Ashley-Personal-Data-Set-Project

## Motivation
I have always been interested in the skincare and beauty industry, so I was curious to explore whether there is a relationship between foundation prices and customer ratings across different price tiers. I wanted to investigate if high-end products receive higher ratings than the drugstore or mid-range products, specifically for "foundations". I was also interested in investigating whether hyaluronic acid is correlated with the price or rating of a foundation. This led me to search for a beauty product dataset on Kaggle, where I found the Sephora Dataset and "Luxxify: Ulta Makeup Reviews".


## Data Processing
In order to carry out the analysis below, I found two datasets on Kaggle and I selected certain columns that were relevant and excluded columns that were unnecessary. Since the two datasets had a few of the same columns I wanted to combine them to include only the price, rating, ingredients, and category columns to combine it into one data frame. Although they both contained similar information of columns, they had different names, so I renamed the columns to make the column name consistent for both datasets. fit information from both datasets. Once the data frame was combined, I filtered the category column to include only "foundation" products in the data frame. I removed rows that were incomplete and had missing information. I then used the combined data frame to create three different price tiers: drugstore, mid-range, and high-end. The next step I took was to create a new variable called has_hyal, which identifies whether a product contains hyaluronic acid. This allowed me to compare products with and without that ingredient to see whether or not it could influence the price and ratings. 


## Exploratory Analysis and Visualizations

From the scatterplot, we can see that more expensive foundations don't necessarily receive higher ratings. Some products from the drugstore and mid-range tiers have ratings comparable to those of the high-end foundations. Also, we can see that both the drugstore and mid-range tiers have a slight positive slope, which suggests that ratings tend to increase as price increases. However, the high-end tier seems to be relatively consistent but has a slight negative relationship between price and rating, which suggests spending more on a foundation does not mean it will be higher rated product. This scatterplot shows that price does not have a strong relationship with ratings, since the products have comparable ratings in all three price tiers.

![caption]( https://github.com/Ashley-108/My-data-set-project/blob/main/pdp9.png)


From the boxplot we can see that Drugstore and mid-range price tiers have very close comparable ratings to each other, sticking to a median of about 4.1-4.2 while the high-end price tier has a higher median of approximately 4.4. There are also interesting outliers in this boxplot across the three price tiers. The outliers in the high-end tier can be unusually low, even lower than the median of drug store and mid-range tiers, while an outlier for the mid-range tier could be unusually higher, closer to 5.0 rating. This suggests that even though high-end foundations tend to have higher ratings, a higher price does not necessarily guarentee better ratings.

![caption](https://github.com/Ashley-108/My-data-set-project/blob/main/pdp6.png)


I created a scatterplot with a linear regression lines going through to compare foundation prices and ratings with and without hyaluronic acid.  From the scatter plot we can see that foundation with or without hyaluronic acid have a similar pattern. Hyaluronic acid was found in all price tiers and both groups had about the same slight positive relationship. In the bar graph, we can see better that foundation without hyaluronic acid has a slightly higher average ratings, but it is very small, which could suggest that it does not make a meaningful difference on the ratings. 

<table>
  <tr>
    <td>
      <img src="pdp8.png" width="400">
    </td>
    <td>
     <img src="pdp3.png" width="400">
  </tr>
</tr>
</table>
    
  





