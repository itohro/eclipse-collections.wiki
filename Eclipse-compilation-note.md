#Work log
* update each project dependency => right click on project => Properties => Java Build Path

* pom files complain about "Plugin execution not covered by lifecycle configuration"
 => Install m2e developer tool

* Compilation issues

ImmutableTrueFalseSet.collect() doesn't have the compilation issue, which is interesting. There is some difference between with(T element) vs with(T... elemeents). 

? -> SingletonMap -> it was due to incorrect import of object procedure instead of primitive
```
public void forEachWithIndex(ObjectIntProcedure<? super V> objectIntProcedure)
```
No plugin descriptor found at META-INF/maven/plugin.xml

* `primitiveHashBag.stg`
```
@Override
public int size()
{
```

Requirement? Install Scala IDE.
