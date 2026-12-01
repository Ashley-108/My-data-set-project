# Ashley-Personal-Data-Set-Project

## Motivation
I have always been interested in the skincare and beauty industry, so I was curious to explore whether there is a relationship between foundation prices and customer ratings across different price tiers. I wanted to investigate if high-end products receive higher ratings than the drugstore or mid-range products, specifically for "foundations". I was also interested in investigating whether hyaluronic acid is correlated with the price or rating of a foundation. This led me to search for a beauty product dataset on Kaggle, where I found the Sephora Dataset and "Luxxify: Ulta Makeup Reviews".


## Data Processing
In order to carry out the analysis below, I found two datasets on Kaggle and I selected certain columns that were relevant and excluded columns that were unnecessary. Since the two datasets had a few of the same columns I wanted to combine them to include only the price, rating, ingredients, and category columns to combine it into one data frame. Although they both contained similar information of columns, they had different names, so I renamed the columns to make the column name consistent for both datasets. fit information from both datasets. Once the data frame was combined, I filtered the category column to include only "foundation" products in the data frame. I removed rows that were incomplete and had missing information. I then used the combined data frame to create three different price tiers: drugstore, mid-range, and high-end. The next step I took was to create a new variable called has_hyal, which identifies whether a product contains hyaluronic acid. This allowed me to compare products with and without that ingredient to see whether or not it could influence the price and ratings. 

## Exploratory Analysis and Visualizations

From the first image we are able to see that more expensive foundations don't necessarily receive higher ratings. There are some products from the drugstore and mid-range tiers that can rival the ratings from the high-end tier. Also, we can see that both the drugstore and mid-range tiers have a positive slope, which shows that as price increase the ratings also increase. However, the high-end tier seems to be relatively consistent but has a slight negative slope, which could indicate that as the foundation increases in price the ratings are starting to drop. 
![caption](https://github.com/Ashley-108/My-data-set-project/blob/main/pdp5.png)


figure:
![caption](https://github.com/Ashley-108/My-data-set-project/blob/main/pdp6.png)


here is my figure:

![caption](https://github.com/Ashley-108/My-data-set-project/blob/main/pdp1.png)

Figure:
![caption](https://github.com/Ashley-108/My-data-set-project/blob/main/pdp3.png)



