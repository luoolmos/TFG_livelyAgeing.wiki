# **Samsung & Garmin API Integration Report**

## **Samsung**

### **API Investigation**

Upon researching Samsung's API, I discovered that it is not an API in the traditional sense but rather an SDK. This requires developing an Android application to act as a bridge between the wearable device and the database server.

However, considering data sharing between different apps, I explored whether Fitbit's API could be leveraged if data exchange was feasible.

### **Proposed Solution**

The optimal solution is to use Samsung Health as an intermediary, following this data flow:

**Samsung Health** → **Health Connect** → **Fitbit App** → **Fitbit Web API** → **Custom Server**

### **Limitations**

- Not all data from Samsung Health is synchronized with Fitbit.
- Users must properly configure synchronization settings.
- Samsung Health requires an inserted **SIM card** for initial regional verification. Post-verification, it can be used without a SIM but still requires an internet connection.
- Samsung Health is not available for iOS devices.
- Samsung Galaxy Watch 4 is incompatible with iOS devices.

### **Available Data**

| **[FitBit API](https://dev.fitbit.com/build/reference/web-api/)**                           | **Samsung** | **Garmin** |
|------------------------------------------|------------|------------|
| Active Zone Minutes Time Series          |            |            |
| Activity and Activity Time Series        |            |            |
| Body and Body Time Series                |            |            |
| Breathing Rate                           |            |            |
| Cardio Fitness Score (VO2 Max)           |            |            |
| Devices                                  |            |            |
| Electrocardiogram                        |            |            |
| Friends                                  |            |            |
| Heart Rate Time Series                   |            |            |
| Heart Rate Variability                   |            |            |
| Intraday                                 |            |            |
| Irregular Rhythm Notifications           |            |            |
| Nutrition and Nutrition Time Series      |            |            |
| Sleep                                    |            |            |
| SpO2                                     |            |            |
| Subscription                             |            |            |
| Temperature                              |            |            |
| User                                     |            |            |


---

## **Garmin**

### **API Investigation**

I contacted Garmin's support team for clarification regarding our specific case but have yet to receive a response. Meanwhile, I explored alternative solutions aligned with the Samsung approach.

### **Proposed Solution**

The suggested data flow for Garmin is as follows:

**Garmin** → **Health Sync** → **Fitbit App** → **Fitbit Web API** → **Custom Server**

### **Limitations**

- **Health Sync** is a third-party application and requires a one-time payment of €3.99 after 8 days of use.
- Users must properly configure synchronization settings.
- Health Sync can transfer the following data from Garmin to Fitbit:
  - Steps
  - Activities
  - Weight
  - Sleep
  - Heart Rate
- A SIM card is **not required** for using the Garmin Connect app.
- Internet connectivity (Wi-Fi or mobile data) is necessary to synchronize data between the Garmin device and the Garmin Connect app. [[Garmin Support](https://support.garmin.com/es-ES/?faq=HbqxxbiBGA3mDhlLX4GUw8&utm_source=chatgpt.com)](https://support.garmin.com/es-ES/?faq=HbqxxbiBGA3mDhlLX4GUw8&utm_source=chatgpt.com)
- GPS on Garmin devices functions independently and does not require mobile data to record activities. Workouts using GPS can be recorded without Wi-Fi or cellular service. [[Reddit](https://www.reddit.com/r/Garmin/comments/10ra1at/do_i_need_mobile_data_for_gps/?tl=es-es&utm_source=chatgpt.com)](https://www.reddit.com/r/Garmin/comments/10ra1at/do_i_need_mobile_data_for_gps/?tl=es-es&utm_source=chatgpt.com)

---

This report summarizes the current findings and proposed data integration methods for Samsung and Garmin devices. Further confirmation on specific data points and responses from Garmin support will enhance the accuracy of this report.