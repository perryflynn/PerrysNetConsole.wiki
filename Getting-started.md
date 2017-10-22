This wiki is under construction. Not all components are listed here. See the Demo project!

## Components

### Loadindicator

![loadindicator](https://asset.anysrc.net/github/perryflynn/PerrysNetConsole/loadindicator.gif)

```cs
LoadIndicator indicator = new LoadIndicator() { Message = "Load the awesomeness" };
indicator.Start();
// Do you tasks here
indicator.Stop();
```

### Progressbar

![progressbar](https://asset.anysrc.net/github/perryflynn/PerrysNetConsole/progressbar.gif)

```cs
using (Progress simpr = new Progress())
{
    simpr.Start();
    // Do your tasks here
    simpr.Percentage = 42;
    // Do more tasks here
}
// Progressbar will cleared from screen after using block ends
```

### Progressbar with messages

![progressbar with messages](https://asset.anysrc.net/github/perryflynn/PerrysNetConsole/progressbarmsg.gif)

```cs
using (Progress simpr = new Progress())
{
    simpr.Start();
    // Do your tasks here
    simpr.Message(Message.LEVEL.ERROR, "Some important stuff happended...");
    simpr.Percentage = 42;
    // Do more tasks here
    simpr.IsWaiting = true; // Unknown animation
}
```

This wiki is under construction. Not all components are listed here. See the Demo project!