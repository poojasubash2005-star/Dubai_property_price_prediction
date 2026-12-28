# Dubai_property_price_prediction
# Dubai Property Price Prediction

An AI model that guesses the asking price of a Dubai home from its area, bedrooms and size.

## Data
UAE Real Estate 2024 dataset by Kanchana1990 on Kaggle (ODC-By licence):
https://www.kaggle.com/datasets/kanchana1990/uae-real-estate-2024-dataset

After cleaning, I used 3,617 Dubai homes.

## Method
1. Removed homes outside Dubai, land plots and repeat adverts
2. Trained a Random Forest on 80% of the homes
3. Tested it on the other 20%, which it had never seen

## Results
- Typical (median) error: 14.8%
- Average miss is 71% smaller than guessing the average price every time

## Limits
- These are asking prices from August 2024, not final sale prices
- The model is less accurate for luxury homes
