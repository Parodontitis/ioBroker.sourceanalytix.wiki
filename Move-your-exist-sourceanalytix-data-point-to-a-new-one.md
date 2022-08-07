# Important:
This way works only for move a exist SourceAnalytix data-point to a new one if the measurement counter dos't changed.

## Example:
Your actually SourceAnalytix power measurement data-point in IoBroker is: **sourceanalytix.0.sonoff__0__Power__SENSOR__ENERGY__Total**. But you need to use a new device: **mqtt.0.my_power.counter.Total**. 

## Method:
1. (optional) Create a new alias of **mqtt.0.my_power.counter.Total** as source for SourceAnalytix. This will make moving easier in the future. **alias.0.SourceAnalytix.Powercounter.Total**
2. Activate SourceAnalytix for your new device with the new alias **alias.0.SourceAnalytix.MyPowerCounter.Total**. SourceAnalytix will create a completely tree-structure under the SourceAnalytix instance.
3. Stop SourceAnalytix instance.
4. Create a script with following code:

```javascript
var aliste, i;
var quelle="sourceanalytix.0.sonoff__0__Power__SENSOR__ENERGY__Total"; // your old Sourceanalytix data path
var ziel="sourceanalytix.0.alias__0__SourceAnalytix__MyPowerCounter__Total"; // your new Sourceanalytix data path

aliste = [];
var i_list = Array.prototype.slice.apply($("channel[state.id="+quelle+"*]"));
for (var i_index in i_list) {
  i = i_list[i_index];
  log(i.replace(quelle, ziel) + " = " + getState(i).val);
  //setState(i.replace(quelle, ziel), getState(i).val);
}
```
Now you have possibility to check the output in the JS-console. If this is correct, remove the two slashes (//) from the second-last line of the javascript code to copy all values from the old SourceAnalytix sub-tree to the new.

```javascript
  setState(i.replace(quelle, ziel), getState(i).val);

```
5. Please check the new values before your starts the SourceAnalytix analytics.

Now, you can found all changes on the **mqtt.0.my_power.counter.Total** in the  **sourceanalytix.0.alias__0__SourceAnalytix__MyPowerCounter__Total** sub-tree.
