Injecting additional behavior into the `View Model` can be useful for multiple reasons, such as writing a `Controller routine` that should automagically extend the `View Model` (see Example).

Mixins can be defined on a `Controller routine`:

```
public class SomeControllerRoutine : ControllerRoutineBase,
                                     IMixinControllerRoutine<SomeControllerRoutine.Mixin>
{
  public interface IMixin
  {
    string SomeProperty { get; set; }
    void SomeMethod();
  }

  public class Mixin : IMixin
  {
    public string SomeProperty { get; set; }
    public void SomeMethod() { /* ... */ }
  }
}
```

> **Caution:** Please be aware, that you have to implement additional `NotifyOfPropertyChange`-calls in your `Controller routine`, as [DynamicProxy](http://www.castleproject.org/projects/dynamicproxy/) cannot intercept events at this very moment.