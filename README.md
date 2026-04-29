# Current-International-Time
from datetime import datetime
import pytz
a=pytz.timezone("asia/kolkata")
b=datetime.now(a)
print(b)
for i in pytz.all_timezones:
    print(i)
    
