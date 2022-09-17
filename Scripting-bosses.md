# EliteMobs Scripting system

The following page covers how to script Custom Bosses. This is an advanced feature and requires some in-depth knowledge of EliteMobs.

## Adding an EliteScript

To start adding an EliteScript to a boss, add the following entry to the boss file:

```yml
eliteScript:
```

**Note: The following is extremely case and space sensitive! Make sure your spaces, line breaks and overall formatting matches the examples!**

Now that you have your script start declared, you can add your specific script. For this example, we're going to create a script called `BasicMessage`:

```yml
eliteScript:
  BasicMessage:
```

EliteScripts have 4 different keys: `Events`, `Conditions`, `Actions` and `Cooldowns`. `Events` and `Actions` are mandatory.

### Events

EliteScripts are event-based. This means that they are launched when a specific event is triggered. The following are the currently valid events:
| Event | Details |
|--------------|:-----:|
| 1 | 2 |
| 1 | 2 |
| 1 | 2 |
| 1 | 2 |
| 1 | 2 |