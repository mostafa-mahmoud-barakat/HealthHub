# Appointment workflow

The appointment service is the proposed owner of appointment scheduling and lifecycle. Patient and organization services remain authoritative for their own patient, provider, and facility data. The appointment service should coordinate through explicit contracts rather than accessing those services' databases.

Notifications and asynchronous coordination are possible future integrations. Booking states, availability rules, conflict handling, and APIs are not defined or implemented here.
