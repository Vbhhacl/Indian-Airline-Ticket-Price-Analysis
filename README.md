# Indian Airlines Ticket Price Analysis

## Objective
As an aviation enthusiast, I always look forward to flying whenever I plan to travel. Since the Covid-19 pandemic ended, the aviation market began to recover slowly from rock-bottom ticket prices. However, with the war in Ukraine and the rise in ATF prices, ticket prices have reached new highs. 

I decided to conduct an exploratory data analysis (EDA) on ticket prices to better understand the factors affecting them in India. I aim to answer questions regarding the number of flights available, ticket availability across different classes, price ranges, and more.

## About the Dataset
**Source:** [Kaggle](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)  
**Method:** Data gathered from "Easemytrip" website.  
**Scope:** Flights between India's top 6 metro areas.  
**Volume:** 300,261 datapoints with 11 features.  
**Timeline:** 50 days of data (February 11 to March 31, 2022).

### Dataset Features:
* **Airline:** The name of the airline firm (6 unique airlines).
* **Flight:** The specific flight code of the aircraft.
* **Source City:** City where the flight departs from (6 distinctive cities).
* **Departure Time:** Categorical feature indicating the time of day the flight leaves (bins: Morning, Evening, etc.).
* **Stops:** Categorical feature indicating the number of stops (zero, one, or two+).
* **Arrival Time:** Categorical feature indicating the time of day the flight lands.
* **Destination City:** The city where the flight lands (6 distinctive cities).
* **Class:** Categorical feature indicating the seat class (Economy or Business).
* **Duration:** A continuous feature showing the total number of hours needed to travel between cities.
* **Days Left:** Derived feature calculated by subtracting the trip date from the booking date.
* **Price:** The target variable containing the ticket cost.

## Technologies Used
* **Python:** Primary language for data analysis.
* **Pandas:** For data manipulation and aggregation.
* **Matplotlib & Seaborn:** For static data visualization and trend plotting.
* **Power BI:** For creating the interactive dashboard.
* **Jupyter Notebook:** Environment for executing the analysis.

## Power BI Visualization Dashboard
An interactive dashboard was created to quickly visualize ticket prices between different cities, airlines, and classes along with flight duration.
<img width="1918" height="1032" alt="indian airline tickets prices dashbord" src="https://github.com/user-attachments/assets/7003ef5b-1db1-4247-a9d3-3439f2d87592" />


## Key Findings & Conclusions
1.  **Cheapest Airlines:** 'Air Asia' offers the cheapest tickets for **Economy** class, while 'Air India' is the cheapest for **Business** class.
2.  **Optimal Booking Time:** Booking tickets **3-7 weeks** before travel is cheaper. Prices rise rapidly within the 2-20 days window before the flight. Buying just 1 day prior can sometimes be cheaper than the 2-20 day window, but generally not as cheap as booking 3 weeks in advance.
3.  **Duration vs. Price:** Ticket prices grow linearly with flight duration, peaking at around **20 hours**. For flights longer than 20 hours, prices tend to fall (likely due to layover inefficiencies).
4.  **Best Time to Fly:** Flights departing **late at night** and arriving early morning or late at night are the cheapest.
5.  **Impact of Stops:** Flight prices increase as the number of stops increases.
6.  **City Trends:** **Delhi** offers the cheapest outbound flights, while **Hyderabad** is the most expensive city to fly to.

---
*Created by Vaibhavi Halloli*
