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
function timedCount() {
    i -= 1;
    postMessage(i);
    setTimeout("timedCount()",TimeSpan.fromSeconds(1));
}
```