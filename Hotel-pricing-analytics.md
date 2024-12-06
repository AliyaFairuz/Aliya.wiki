The main topic/problem for this project: Cancellation is one of the root causes of foregone profit and efficient management in the hotel industry in general. Taking a deeper dive into the statistics behind hotel cancellations, the likelihood of customers cancelling their hotel reservations is at 20% globally. The cancellations broken down by the platform are Online bookings: 38% (Third-party booking platforms like Booking.com, Expedia), Offline bookings: 10% (In-person, phone call, or affiliated storefront), Official website: 14%.

This project aims to leverage data-driven insights to enhance operational efficiency and improve guest experience by accurately forecasting cancellations. The predictive model will implement supervised learning methods upon historical booking data and customer behavior patterns to visualize and provide potential cancellations to management.  

The model will also offer greater flexibility for hotels in terms of managing room availability as hotels can proactively list those rooms for booking before the cancellations are confirmed, increasing the likelihood of securing new reservations. In the event of overbooking, hotels can accommodate guests by offering complimentary room upgrades or changes, ensuring customer satisfaction while optimizing room occupancy.   

Performance metrics: We prioritized accuracy and precision scores as the performance metrics for the model because they directly reflect the model’s effectiveness in predicting cancellations, which is the main objective of this project.  

Dataset: 

The dataset for this project consists of 118,901 rows and 25 columns, encompassing various features related to hotel bookings. These include customer characteristics, booking specifics, and variables that influence cancellations. Some key features include the lead time of bookings, room type reserved, deposit type, and special requests. Categorical variables, such as the type of hotel, meal plan, market segment, and customer type, are also represented. The target variable, is_canceled, indicates whether a booking was canceled or not. This dataset allows for a comprehensive analysis to predict booking cancellations and support decision-making in hotel operations. 

Model implementation:

Random Forest Model 

To set up the Random Forest model, we first performed feature importance analysis on all the features. Based on this, we identified and removed six features with an importance score of 0, as they did not contribute to predicting hotel cancellations. Removing these features helps simplify the model, reduces the risk of overfitting and improves efficiency. The remaining features, such as lead_time and adr, demonstrate high importance, meaning they play a significant role in predicting hotel cancellation.

We trained a Random Forest classifier with the 5000 estimators (n_estimators=5000). The results are the following:

Mean Squared Error (MSE) | 0.0175 | 0.0978
Root Mean Squared Error (RMSE) | 0.1324 | 0.3127
Mean Absolute Error (MAE) | 0.0787 | 0.1993
R^2 | 0.9250 | 0.5812