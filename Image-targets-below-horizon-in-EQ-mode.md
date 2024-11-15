To image targets below horizon in EQ mode, version 2.2.1 onwards made it brain dead simple:

- Just enable the **is_EQ_mode** flag in config.toml file to **true**

This will instruct seestar_alp to deal with all the internal logic for you to image anywhere your Seestar can see.

**Warning:** _This works by changing settings within the Seestar as part of the Startup Sequence command.  It is important that when you want to shutdown the Seestar this is also done through seestar_alp commands.  If you shutdown just by pushing the button on the Seestar then the arm might try to move beyond the normal closed position._

