Adding new optical instrument support is simple, since the reduction steps are similar.

Edit `class InstrumentObject(object):` in `ReduceData.py` to add support for a new Instrument.

Mainly the steps you have to do there are the following.

* Update `StandardiseHeader` method to standardise any header or add any missing header required for reduction.
* Update `IdentifyFrame` method to define how it can identify what each frame is.
* Add your instrument and the methods needed to run to reduce in `InstrumentDictionaries`
* Update `GetListofStepsToRun` to define the step numbers to run for your instrument.


