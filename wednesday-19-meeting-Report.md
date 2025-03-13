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

"With Health Connect, sync your favorite health & fitness apps to Fitbit. See all your activity data in the 'You' tab of the Fitbit app.

Surface data from other apps including Steps, Energy burned, Floors climbed, Exercise and Distance in the ‘Today’ tab of the Fitbit app by verifyinging its on in your settings."


[Data](https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect?utm_source=chatgpt.com) that can be synchronized between Samsung Health and Health Connect.
> All steps 
> Blood glucose
> Blood oxygen
> Blood pressure 
> Exercise, session
> Exercise, calories
> Exercise, distance
> Exercise, heart rate
> Exercise, power
> Exercise, speed
> Exercise, VO2max
> Heart rate
> Nutrition
> Sleep sessionSleep stage
> Weight
> Weight, body fat 
> Weight, basial metabolic rate
> Weight, height

The Samsung Health’s activity tracker data are not synchronized with Health Connect.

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
- Internet connectivity (Wi-Fi or mobile data) is necessary to synchronize data between the Garmin device and the Garmin Connect app. [Garmin Support](https://support.garmin.com/es-ES/?faq=HbqxxbiBGA3mDhlLX4GUw8&utm_source=chatgpt.com)
- GPS on Garmin devices functions independently and does not require mobile data to record activities. Workouts using GPS can be recorded without Wi-Fi or cellular service. [Reddit](https://www.reddit.com/r/Garmin/comments/10ra1at/do_i_need_mobile_data_for_gps/?tl=es-es&utm_source=chatgpt.com)


### **Available Data**

Using Health Sync only the steps, activities, sleep and weight could be shared with the FitBit app.