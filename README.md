# Ashley-Personal-data-set-project

## Motivation
I have always been interested in the skincare and beauty industry, so I was curious to explore whether there is a relationship between product prices and customer ratings across different price tiers. I wanted to investigate if high-end products receive higher ratings than the drugstore or mid-range products. I was also interested in investigating if a certain ingredient influence the price or rating of a product. This led me to search for a beauty product dataset on Kaggle, where I found the Sephora Dataset.


## Data Processing
In order to carry out the analysis below, I found two datasets on Kaggle and I selected certain columns that I would need and ignored columns that were unnecessary. Since the two datasets had a few of the same columns I wanted to combine them to show only the Price, Rating, Ingredients, and category and combine it into one data frame. Though they had the same information of each column, they had different names, so I had to rename the column to fit information from both datasets. Once the data frame was combined I removed the rows that were incomplete and had missing information. I then used the combined data frame to create 3 different price tiers: drugstore, mid-range, and high-end. The next step I took was to create a new variable, called has_hyal, which is identifying which products have hyaluronic acid and which don't. This allowed me to compare products with and without that ingredient to see whether or not it could influence the ratings. 

Figure:

![caption](https://github.com/Ashley-108/My-data-set-project/blob/main/pdp2.png)


here is my figure:

![caption](https://github.com/Ashley-108/My-data-set-project/blob/main/pdp1.png)



