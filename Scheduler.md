The scheduler accepts new scheduled calls/SMS via a JSON object:
```
var = {
      'message': 'lorem',
      'telnumber': '123',
      'reminder_times': [
          '0 7 * * *',
          '30 12 * * *',
          '45 8 * * *',
          ]
      }
```