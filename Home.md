Welcome to the Sunshine-Version-2 wiki!

**improvements:**
- Weather DetailView based on: `http://api.openweathermap.org/data/2.5/forecast?q=Darmstadt,de&mode=xml ` (top: country, name, sun-rise/set) in addition to currently used `http://api.openweathermap.org/data/2.5/forecast/daily?q=Darmstadt,de&mode=xml&units=metric&cnt=7`

2. ListView per day for 7days (min, max, rain, precipitation-sum)
2. ListView per 3h for first 5 days (time-range: Mo-So, 9-12, min, max, precipitation: 3mm, rain-symbol, humidity 97%)
2. DetailView per 3h: native json

- Debug MenuItem: view_intent with complete url to browser