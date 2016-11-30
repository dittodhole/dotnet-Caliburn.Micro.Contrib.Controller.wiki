One key benefit of the introduction of a controller is that you can control the concrete screen that is created, and how it is going to be shaped.

The root of these variations is located in the signature of `Controller.ShowWindowAsync` and `Controller.ShowDialogAsync`:

```
Task<TController> ShowWindowAsync<TControll>(**object options**, object context, IDictionary<string, string> settings);
Task<TController> ShowDialogAsync<TControll>(**object options**, object context, IDictionary<string, string> settings);
```

The parameters `context` and `settings` are known from the underlying [`Caliburn.Micro`](https://github.com/Caliburn-Micro/Caliburn.Micro/) implemenetation, but `options` is the parameter you can base your decisions on.

With overriding `GetScreenType` one can simply control the creation (and displaying) of screens according to `options`:

```
using Caliburn.Micro;
using Caliburn.Micro.Contrib.Controller;
using Jetbrains.Annotations;

public sealed class MainController : ControllerBase<MainViewModel>
{
  /* ... */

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
  /* ... */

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
// Caliburn.Micro.Contrib.Controller.Controller.ShowWindowAsync<MainController>(creationOptions);
```