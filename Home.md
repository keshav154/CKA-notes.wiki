For logging and error-reporting we are using DataDog, Prometheus and Sentry. These tools are integrated with slack channels-
1. #sentry-django
2. #sentry-django-testing
3. #sentry-vue
4. #logging
5. #webcrawling
6. #server-monitoring

#sentry-django channel contains django related issues that occurred in production and pre-prod clinics.(bond, slhv, fcc, diamond,test)

#sentry-django-testing channel contains django related issue that occurred in the color-environments (redant, bluebabboon).

#sentry-vue channel contains issues raised from vue (frontend) side in production.

#logging channel contains the alerts configured in datadog. These alerts are:
  1. Errors in BI App.
  2. Docker containers memory exceeds the threshold.
  3. Production servers stop reporting logs
  4. MDT Server integrtion failing

#webcrawling channel contains the filtered celery-worker logs 

#server-monitoring channel contains the production servers, integrations monitoring and production URLs monitoring alerts.

**Process to report when a integration feed is down:**

**Biotronic** - 

When the Biotronic feed is having any issues then there are errors in different channels 

Environment: <clinic-name>
Wrong credentials :rotating_light: - Clinic: <clinic-name> - Vendor: Biotronic (BIO)

The above error comes up in #integrations channel and it means the Biotronic password for that particular clinic has expired.

Environment: <clinic-name>
ERR: Access to https://api.biotronik-homemonitoring.com/rest/api/exports/ failed with error: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))

Environment: <clinic-name>
ERR: Access to https://api.biotronik-homemonitoring.com/rest/api/exports/ failed with error: HTTPSConnectionPool(host='api.biotronik-homemonitoring.com', port=443): Read timed out. (read timeout=30)

The above errors comes up in #webcrawling channel and it means that the Biotronic feed is down currently and we should notify in #integrations channel for this.

ERR: Access to https://api.biotronik-homemonitoring.com/rest/api/exports/ failed with error: HTTPSConnectionPool(host='api.biotronik-homemonitoring.com', port=443): Max retries exceeded with url: /rest/api/exports/ (Caused by SSLError(SSLError(1, '[SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] sslv3 alert handshake failure (_ssl.c:841)'),)) in clinic <clinic-name>

The above error comes up in #webcrawling channel and it means that the SSL certificate generated from Biotronic portal for integration has expired. We should renew the certificate from Biotronic portal 

**Medtronic**





