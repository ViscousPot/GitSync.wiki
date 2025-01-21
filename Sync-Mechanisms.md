## Quick Tile

- Follow your OS-specific directions to add a quick tile
- Select the quick tile labeled `GitSync`
- Clicking the quick tile will trigger a sync (in the same way as the in-app sync button)

## Auto Sync 

> [!tip]
> Syncs when an app is opened or closed

- Enable the auto sync feature
    - This will prompt you to enable the `Git Sync Accessibility Service`
    - This service is used to watch for the selected app being opened and closed (ignoring keyboards)
    - No data is collected or stored
- Select an application to watch
- Turn on/off sync on application opened or closed

![Application observer panel](https://github.com/user-attachments/assets/0943be2b-7e12-48f3-b362-366c8715b778)


## Custom Intent (advanced)

- You can trigger a sync using a custom intent (e.g. from Tasker or other automation apps)
- Intent details
    - Target: `Service`
    - Package: `com.viscouspot.gitsync`
    - Class: `com.viscouspot.gitsync.GitSyncService`
    - Action: `INTENT_SYNC`