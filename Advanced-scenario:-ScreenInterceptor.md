tbd

### Example: Injecting `IHandle` into the VM class

In order to simplify devs' lives, you can let `ScreenInterceptor` inject an interface, whose calls are intercepted:

```
using Caliburn.Micro;
using Caliburn.Micro.Contrib.Controller;
using JetBrains.Annotations;

public abstract class MainViewModel : Screen
{
  /* ... */

  public sealed class Close {}
}

public sealed class MainController : ControllerBase<MainViewModel>,
                                     Intercept<MainViewModel>.IHandle<MainViewModel.Close> // this is optional, just ensures a valid signature
{
  /* ... */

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