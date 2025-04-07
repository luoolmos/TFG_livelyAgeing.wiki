The system implements a structured data storage architecture across five primary databases (Garmin, Garmin_activities, Garmin_monitoring, Garmin_summary, and Summary) containing 28 tables with three distinct insertion methodologies:

1) **Fixed Periodic Insertion** :
- Tables including daily_summary (Garmin), sleep (Garmin), weeks_summary (Garmin_summary/Summary), and years_summary (Garmin_summary/Summary) generate daily, weekly, or annual records regardless of user activity
- Maintains temporal continuity but may contain empty records during inactive periods (e.g., daily_summary on 2025-04-06)

2) **Activity-Dependent Insertion**:
- Tables such as device_info (Garmin), resting_hr (Garmin), stress (Garmin), monitoring_hr (Garmin_monitoring), and days_summary (Garmin_summary) only record data when new information exists
- Creates temporal gaps during device inactivity (e.g., resting_hr shows no data since 2025-03-13)

3) **Event-Triggered Insertion**:
- Activity-based tables (activities and activity_records in Garmin_activities) capture discrete exercise events
- Physiological monitoring tables (monitoring_hr and monitoring_rr in Garmin_monitoring) record minute-by-minute data during active use

Critical system vulnerabilities identified:
1) Data loss during Bluetooth disconnection, because of full storage
2) The memory saturation was between 2025-03-22 and 2025-03-29 disrupted monitoring_hr, monitoring_rr and intensity_hr recordings
3) Pre-connection clock desynchronization compromised timestamp accuracy when the bluetooh was off

The architecture prioritizes real-time physiological metrics (HR, RR, stress) while maintaining periodic summaries, but exhibits significant operational constraints. Bluetooth-dependent synchronization and local storage limitations create dataset gaps. Activity-dependent tables (u) accurately reflect usage patterns, while fixed-insertion tables (f) ensure temporal structure but may contain null records.
