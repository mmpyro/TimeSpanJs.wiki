## Import into nodejs

```javascript
var TimeSpan = require('path_to_timespan.js');
```

## Factory Methods
* fromMilliseconds
* fromSeconds
* fromMinutes
* fromHours
* fromDays

###Usage
```javascript
var timeSpan = TimeSpan.fromMinutes(30);
timeSpan.totalMinutes() //30
```

```javascript
var timeSpan = TimeSpan.fromSeconds(1);
function timedCount() {
    i -= 1;
    postMessage(i);
    setTimeout("timedCount()",timeSpan.totalMilliseconds());
}
```

##Date difference
```javascript
var now = new Date();
var future = new Date(now);

future.setMinutes(future.getMinutes()+150);
var diff = new TimeSpan(future-now);

diff.totalHours() //2
diff.totalMinutes() //150
diff.totalSeconds() //9000

diff.getHours() //2
diff.getMinutes() //30
diff.getSeconds() //0
```