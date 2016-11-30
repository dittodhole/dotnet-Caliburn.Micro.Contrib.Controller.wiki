Getting the first steps right is a lot easier, after understanding [MVVMC (MMVC w/ Controller)](//github.com/dittodhole/dotnet-Caliburn.Micro.Contrib.Controller/wiki/MVVMC), and the API reflecting this architecture.

### Disclaimer

> The following example is wildly exaggerated - but this should show all the basic concepts in one example. 

## View models (aka Screens)

As there is currently no deeper integration with any DI-Framework (Autofac is planned), VM classes should be defined as `abstract` (`sealed` **not!!**), with a public, parameterless constructor to easily integrate with the vanilla framework:

```
using Caliburn.Micro;
using PropertyChanged; // https://github.com/Fody/PropertyChanged

[ImplementPropertyChanged]
public abstract class MainViewModel : <(I)Screen>
{
  public string Name { get; set; }
  public string Result { get; set; }
} 
```

> This down-side also has its benefits: No dependencies by the view model, which makes testing this layer *nearly* obsolete. *(Who's going to test a state anyway?)*

Additionally, you should **not** register your VM class in the vanilla container (`Caliburn.Micro.IoC`, or `Caliburn.Micro.SimpleContainer` and its extensions available on `Caliburn.Micro.BootstrapperBase`)!

You can now define `abstract` or `virtual` methods for a convention-based invocation:

```
using Caliburn.Micro;
using PropertyChanged;

[ImplementPropertyChanged]
public abstract class MainViewModel : <(I)Screen>
{
  public string Name { get; set; }
  public string Result { get; set; }

  public abstract void SayHello();
} 
```

Thanks to some [clever trick](//github.com/dittodhole/dotnet-Caliburn.Micro.Contrib.Controller/wiki/Advanced-scenario:-ScreenInterceptor#example-injecting-ihandle-into-the-vm-class) you don't have to implement `IHandle<T>`, `IHandleWithCoroutine<T>`, or `IHandleWitTask<T>` to intercept published messages in your controller.

## Controller

![](https://media.giphy.com/media/d2Z7NqwF3yImFNHW/giphy.gif)

Controllers are now your central unit - Let's define one:

```
using Caliburn.Micro;
using Caliburn.Micro.Contrib.Controller;
using JetBrains.Annotations;

public sealed class MainController : ControllerBase<MainViewModel>
{
  /// <remarks>Should be used to prepare <paramref name="screen" /></remarks>
  protected override void OnInitialize([NotNull] MainViewModel screen)
  {
    base.OnInitialize(screen);
  }

  /// <remarks>Should be used to attach events</remarks>
  protected override void OnActivate([NotNull] MainViewModel screen)
  {
    base.OnActivate(screen);
  }

  /// <remarks>Should be used to detach events</remarks>
  protected override void OnDeactivate([NotNull] MainViewModel screen,
                                       bool close)
  {
    base.OnDeactivate(screen,
                      close);
  }

  /// <remarks>Should be used for funky UI stuff (like initial validation, initial focus, ... stuff ... :beers:)</remarks>
  protected override void OnViewReady([NotNull] MainViewModel screen,
                                      [NotNull] object view)
  {
    base.OnViewReady(screen,
                     view);
  }

  protected override void OnClose([NotNull] MainViewModel screen,
                                  bool? dialogResult = null)
  {
    base.OnClose(screen,
                 dialogResult);
  }
}
```

Now, let's intercept `void MainViewModel.SayHello()`:

```
using Caliburn.Micro;
using Caliburn.Micro.Contrib.Controller;
using JetBrains.Annotations;

public sealed class MainController : ControllerBase<MainViewModel>
{
  [UsedImplicitly]
  [ScreenMethodLink(MethodName = nameof(MainViewModel.SayHello), Skipvocation = true)]
  public void SayHello([NotNull] MainViewModel screen)
  {
    screen.Result = $"Hello {screen.Name}";
  }
}
```

In this scenario, a simple interception won't suffice, so we are skipping the invocation on the view model with `, Skipvocation = true`. You can transparently ensure the invocation on the view model with `, Skipvocation = false` (default).

The above code is essentially the same as leaving `MethodName = nameof(MainViewModel.SayHello)` out, as the annotated method's name is the fallback value for inserting the proxy between view model and controller.

## Controller routines

> Composition over intheritance

![](http://3.bp.blogspot.com/-yQb2PmC63VY/VJmCl4aBI5I/AAAAAAAACPg/tZY6u4XSbtU/s1600/Why%2Bfavor%2Bcomposition%2Bover%2BInheritance%2Bin%2BJava.png)

This approach gives you the possibility to write reusable and small units of code, which can be tested separately, to define common behavior for screens:

```
using Caliburn.Micro.Contrib.Controller.ControllerRoutine;

public sealed class DefaultDisplayNameRoutine : ControllerRoutineBase
{
  /// <remarks>Should be used to prepare <paramref name="screen" /></remarks>
  public override void OnInitialize([NotNull] IScreen screen)
  {
    base.OnInitialize(screen);
  }

  /// <remarks>Should be used to attach events</remarks>
  public override void OnActivate([NotNull] IScreen screen)
  {
    base.OnActivate(screen);
  }

  /// <remarks>Should be used to detach events</remarks>
  public override void OnDeactivate(IScreen screen,
                                    bool close)
  {
    base.OnDeactivate(screen,
                      close);
  }

  /// <remarks>Should be used for funky UI stuff (like initial validation, initial focus, ... stuff ... :beers:)</remarks>
  public override void OnViewReady(IScreen screen,
                                   object view)
  {
    base.OnViewReady(screen,
                     view);
  }

  public override void OnClose(IScreen screen,
                               bool? dialogResult = null)
  {
    base.OnClose(screen,
                 dialogResult);
  }
}
```

Now let's define some amazing logic for setting a default for `Caliburn.Micro.IScreen.DisplayName`:

```
using Caliburn.Micro.Contrib.Controller.ControllerRoutine;

public sealed class DefaultDisplayNameRoutine : ControllerRoutineBase
{
  /// <remarks>Should be used for funky UI stuff (like initial validation, initial focus, ... stuff ... :beers:)</remarks>
  public override void OnViewReady(IScreen screen,
                                   object view)
  {
    base.OnViewReady(screen,
                     view);
    
    screen.DisplayName = "Amazing default DisplayName";
  }
}
```

And now let's define this as a constructor dependency of `MainController`:

```
using Caliburn.Micro.Contrib.Controller;
using JetBrains.Annotations;

public sealed class MainController : ControllerBase<MainViewModel>
{
  public MainController([NotNull] DefaultDisplayNameRoutine defaultDisplayNameRoutine)
    : base (defaultDisplayNameRoutine)

  /* ... */
}
```

## Enter the controller

![](https://media.giphy.com/media/KreVik6m7FSWQ/giphy.gif)

Instead of making use of `Caliburn.Micro.BootstrapperBase.DisplayRootViewFor`, we now interact with `Caliburn.Micro.Contrib.Controller.Controller.ShowWindowAsync` or `Caliburn.Micro.Contrib.Controller.Controller.ShowDialogAsync`:

```
using System;
using System.Collections.Generic;
using System.Windows;
using Caliburn.Micro;
using Caliburn.Micro.Contrib.Controller;
using JetBrains.Annotations;

public sealed class Boostrapper : BootstrapperBase
{
  public Boostrapper()
  {
    this.Initialize();
  }

  [NotNull]
  private SimpleContainer Container { get; } = new SimpleContainer();

  protected override void Configure()
  {
    this.Container.Singleton<IWindowManager, WindowManager>();
    this.Container.Singleton<IEventAggregator, EventAggregator>();
    this.Container.Singleton<DefaultDisplayNameRoutine>();
    this.Container.PerRequest<MainController>();
  }

  protected override void OnStartup(object sender,
                                    StartupEventArgs e)
  {
    Controller.ShowWindowAsync<MainController>(); // should be also called in other controllers, aka screen flow logic :beers:
  }

  // TODO protected override object GetInstance
  // TODO protected override IEnumerable<object> GetAllInstances
  // TODO protected override void BuildUp
}
```