tbd

### Example: Injecting `IHandle` into the VM class

In order to simplify devs' lives, you can let `ScreenInterceptor` inject an interface, whose calls are intercepted:

```
using Caliburn.Micro;
using Caliburn.Micro.Contrib.Controller;
using JetBrains.Annotations;

public abstract class MainViewModel : Screen
{
  public sealed class Close {}
}

public sealed class MainController : ControllerBase<MainViewModel>,
                                     Intercept<MainViewModel>.IHandle<MainViewModel.Close> // this is optional, just ensures a valid signature
{
  [UsedImplicitly]
  [ScreenMethodLink(SkipInvocation = true, InjectInterfaceDefinition = typeof(IHandle<MainViewModel.Close>))]
  public void Handle([NotNull] MainViewModel mainViewModel,
                     [NotNull] MainViewModel.Close message)
  {
    mainViewModel.TryClose();
  }
}
```

Now any controller (... actually, ...) can publish a `MainViewModel.Close`-instance on `IEventAggregator`, as every screen is auto subscribed to `IEventAggregator` in `ScreenInterceptor.CreateProxiedScreen`.


### Example: Mix in the VM class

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