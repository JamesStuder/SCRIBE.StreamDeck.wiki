To change what is placed at the cursor when you release the button do the following:

1) Open the XML file.  Default location: C:\Program Files (x86)\SCRIBE StreamDeck\Data\SCRIBE.Functions.xml
2) Location the function you want to change.
3) Update the "value" of that function.
4) Save changes.

_Example:_
* You want the IF statement to paste "IF(,,,)". Instead of "IF(condition, TrueValue, FalseValue)".
* Location `<function name="IF" value="IF(condition, TrueValue, FalseValue)"/>` in `<Logical>` section of the xml.  Replace the `IF(condition, TrueValue, FalseValue)` with `IF(,,,)`.
* Your function should now look like: `<function name="IF" value="IF(,,,)"/>`