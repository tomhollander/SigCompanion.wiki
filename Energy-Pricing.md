Sig Companion is able to show realtime energy prices and estimate your daily energy costs. Both features rely on you accurately 
setting your Tariff Plan in the MySigen app. The feature should work with single-rate, time-of-use and dynamic energy plans.

To enable energy price information, switch on the toggle in the Settings page.

## Real-time energy prices

Sig Companion shows the most recent prices based on your configured energy tariffs. In addition there are badges next to each
price showing whether they are high or low. You can influence when each appears by setting the "Low if below" and "Very High from"
values in the app settings.

<img width="1704" height="120" alt="image" src="https://github.com/user-attachments/assets/acd4e2b7-c439-4b34-bc3e-c7b2bad01924" />

The behaviour is as follows (same logic for each of the "buy" and "sell" prices):
 - When the current price is between the two numbers you enter, the price will be shown as "Medium" if it's in the lower 50% or "High" if it's in the top 50%
 - When the current price is above the "Very high From", it shows as "Very High" if it's within the midpoint of the two figures you entered beyond the threshold, and "Extremely High" if beyond that
 - When the price is above zero but below the "Low if below" price, it shows as "Very Low" if it's in the lower 50% of that range and "Low" if it's in the top 50%
 - When the price is below zero, it shows as "Negative"

## Daily cost estimates

The app shows estimates for the total cost of your energy, all day yesterday, and so far today. These are estimates and they might not match your actual bills for several reasons:
1. The tariff rate card must be correct
2. Sigenergy applies daily supply charges at the end of each day, so it will be factored into your Yesterday cost but not the incomplete Today cost
3. Any other costs such as demand charges might not be known to Sigenergy
4. The app uses energy usage as monitored by your Sigenergy system, not by your power meter. Energy losses or devices wired beyond Sigenergy's visibility might impact what the app can see. 