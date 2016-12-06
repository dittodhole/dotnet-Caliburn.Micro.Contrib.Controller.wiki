## Example: Adapt the creation of the `View Model`

One key benefit of the introduction of a controller is that you can control the concrete screen that is created, and how it is going to be shaped.

The root of these variations is located in the signature of `IControllerManager.ShowWindowAsync` and `IControllerManager.ShowDialogAsync`:

```
Task<TController> ShowWindowAsync<TControll>(**object options**, object context, IDictionary<string, string> settings);
Task<TController> ShowDialogAsync<TControll>(**object options**, object context, IDictionary<string, string> settings);
```

The parameters `context` and `settings` are known from the underlying [`Caliburn.Micro`](//github.com/Caliburn-Micro/Caliburn.Micro/) implementation, but `options` is the parameter you can base your decisions on.

With overriding `GetScreenType` one can simply control the creation (and displaying) of screens according to `options`:

```
using Caliburn.Micro;
using Caliburn.Micro.Contrib.Controller;
using Jetbrains.Annotations;

public sealed class MainController : ControllerBase<MainViewModel>
{
  [NotNull]
  public override Type GetScreenType([CanBeNull] object options)
  {
    return base.GetScreenType(options);
  }
}
```

Just be aware that the returned `Type`-instance shall not be an interface, and has to implement `IScreen`.

If you simply want to inject some properties, but leave the creation of the screen intact, override `CreateScreen`:

```
using Caliburn.Micro;
using Caliburn.Micro.Contrib.Controller;
using Jetbrains.Annotations;

public sealed class MainController : ControllerBase<MainViewModel>
{
  [NotNull]
  public override IScreen CreateScreen([CanBeNull] object options)
  {
    var screen = (MainViewModel) base.CreateScreen(options);

    var creationOptions = options as CreationOptions;
    if (creationOptions != null)
    {
      screen.Name = creationOptions.Name;
    }

    return screen;
  }

  public sealed class CreationOptions
  {
    [CanBeNull]
    public string Name { get; set; }
  }
}

// Usage:
// var creationOptions = new MainController.CreationOptions
//                       {
//                         Name = "Joe Doe"
//                       };
// var controllerManager = IoC.Get<IControllerManager>();
// controllerManager.ShowWindowAsync<MainController>(creationOptions);
```

## Example: Interact with a specific `Controller routine`

You can declare interest in a specific `Controller routine` in your `Controller`'s constructor:

```
using Caliburn.Micro.Contrib.Controller;
using JetBrains.Annotations;

public sealed class MainController : ControllerBase<MainViewModel>
{
  public MainController([NotNull] DefaultDisplayNameRoutine defaultDisplayNameRoutine)
  {
    this.DefaultDisplayNameRoutine = this.RegisterRoutine(defaultDisplayNameRoutine);
  }

  [NotNull]
  private DefaultDisplayNameRoutine DefaultDisplayNameRoutine { get; }
}
```

> Instead of calling the `base`-ctor with the `Controller routine` in question, set the instance to a local member and call `this.RegisterRoutine(controllerRoutine)`.

## Example: Mix in the `View Model`

Injecting additional behavior into the `View Model` can be useful for multiple reasons, such as writing a `Controller routine` that should automagically extend the `View Model` (see [`BlockingRoutine` for an actual example](//github.com/dittodhole/dotnet-Caliburn.Micro.Contrib.Controller/blob/master/src/Caliburn.Micro.Contrib.Controller.Extras/ControllerRoutine/BlockingRoutine.cs)).

Mixins can be defined on a `Controller routine`:

```
using System.Reflection.Emit;
using Caliburn.Micro.Contrib.Controller;
using JetBrains.Annotations;

public class SomeControllerRoutine : ControllerRoutineBase,
                                     IScreenMixin<SomeControllerRoutine.Mixin>,
                                     IScreenMixin<SomeControllerRoutine.IMixin>,
                                     IScreenAttributesMixin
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

  [Pure]
  [NotNull]
  [ItemNotNull]
  public CustomAttributeBuilder[] GetCustomAttributeBuilders()
  {
    /* ... */
  }
}
```

> **Caution:** Please be aware, that you have to implement additional `NotifyOfPropertyChange`-calls in your `Controller routine`, as [DynamicProxy](http://www.castleproject.org/projects/dynamicproxy/) cannot intercept events at this very moment.  
> **Caution:** You can define additional attributes to be injected on the class'-level but not on member-level. Read more about [CustomAttributeBuilder](//msdn.microsoft.com/en-us/library/system.reflection.emit.customattributebuilder).

## Example: Injecting `IHandle` into the `View Model`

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
                                     Intercept<MainViewModel>.IHandle<MainViewModel.Close>,
                                     IScreenMixin<IHandle<MainViewModel.Close>>
{
  [UsedImplicitly]
  [ScreenMethodLink(SkipInvocation = true)]
  public void Handle([NotNull] MainViewModel mainViewModel,
                     [NotNull] MainViewModel.Close message)
  {
    mainViewModel.TryClose();
  }
}
```

Now any controller (... actually, ...) can publish a `MainViewModel.Close`-instance on `IEventAggregator`, as every screen is auto subscribed to `IEventAggregator` in `ScreenInterceptor.CreateProxiedScreen`.