#####Sections
- [module](https://github.com/3y3/notes/wiki/manifest.json#module-section)
- [agents](https://github.com/3y3/notes/wiki/manifest.json#agents-section)
- [protocol](https://github.com/3y3/notes/wiki/manifest.json#protocol-section)

Each manifest section is optional and can be defined directly in `manifest.json` or in separated requirable files. 

Example:
```json
{
  "module": "module.js",
  "agents": "agents.json",
  "protocol": {
    "domains": []
  }
}
```

###`module` section
This section serves for overriding Node Inspector front-end. In other words this is good place to make some changes in DevTools interface.
#####Fields:
<table>
  <thead><th>Field</th><th>Description</th></thead>
  <tbody>
    <tr>
      <td><b>name</b></td><td><i>
        <b>This field is a part of DevTools modules system.</b><br>
        Name and namespace of module. Unique for each plugin. Would be overriden by latest plugin with same name.<br>
        Node Inspector creates a router for express, like `plugins/<plugin-name>`.<br>
      </i></td>
    </tr>
    <tr>
      <td><b>type</b></td><td><i>
        <b>This field is a part of DevTools modules system.</b><br>
        Type of plugin loading. Can be <code>autostart</code>, <code>worker</code> or empty.<br>
        With autostart your plugin will be loaded on page startup.<br/>
      </i></td>
    </tr>
    <tr>
      <td><b>path</b></td><td><i>
        Path to front-end files root directory. By default is equal to plugin root.
      </i></td>
    </tr>
    <tr>
      <td><b>dependencies</b></td><td><i>
        <b>This field is a part of DevTools modules system.</b><br>
        List of modules which should be loaded before plugin initialization.
      </i></td>
    </tr>
    <tr>
      <td><b>scripts</b></td><td><i>
        <b>This field is a part of DevTools modules system.</b><br>
        List of file names (relative to <code>path</code> option) which should be loaded during plugin initialization.
      </i></td>
    </tr>
  </tbody>
</table>

#####Example:
```json
{
  "module": {
    "name": "network-plugin",
    "type": "autostart",
    "path": "./front-end",
    "dependencies": [
        "network"
    ],
    "scripts": [
        "NetworkPanel.js"
    ]
  }
}
```

###`agents` section
This section serves for extending Node Inspector agents. 
<br>Each agent would be loaded in Node Inspector and will handle commands from frontend. It also can inject scripts in debugged application.
<br><br>Section content is a list of file names (relative to plugin root) which should be loaded in Node Inspector on startup.

#####Example:
```json
  "agents": [
    "NetworkAgent.js"
  ]
```

```
  "protocol": {
    "domains": [
      {
        "domain": "Network",
        "types": [],
        "commands": [
            {
                "name": "_clearCapturedData",
                "description": "Removes all saved requests data"
            },
            {
                "name": "_setCapturingEnabled",
                "parameters": [
                    { "name": "enabled", "type": "boolean", "description": "True, if capturing enabled" }
                ],
                "description": "Disables capturing of http requests"
            }
        ],
        "events": []
      }
    ]
  }
}
```