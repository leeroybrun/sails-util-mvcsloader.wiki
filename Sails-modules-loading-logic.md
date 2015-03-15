## Modules loading

The module loading logic is located in the [`moduleloader` hook](https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js).

### Controllers

The loading logic is located in the `moduleloader` and [`controllers`](https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js) hooks.

When the `controllers` hook is loaded, it :

1. remove all the controllers from the "sails.middlewares" (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L56-L60)
2. call the moduleloader to load controllers from the filesystem (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L63)
    1. use sails-build-dictionary to load controllers from default folder (using optional, returns {} is folder is not accessible or empty) (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L241)
    2. pass the controllers to bindToSails function (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L247)
        1. loop through each modules (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L493)
        2. set module.sails to the sails app object (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L495)
        3. bind all the module methods to sails (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L497)
        4. pass the modules to the next callback (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L499)
3. add the loaded controllers objects to `sails.controllers` (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L67)
4. it loop through each `sails.controllers` (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L70)
    1. if controllerId already exists, override it (set to `{}`) (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L72-L75)
    2. loop through each controller's actions to register them (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L90)
        1. make actionId lowercase (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L94)
        2. action set to false ? disable (remove) it (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L98-L101)
        3. bypass actions that are strings or booleans (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L108-L110)
        4. register action (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/controllers/index.js#L113-L116)

### Models

The loading logic is located in the `moduleloader` and [`orm`](https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/index.js) hooks.

1. load app models and adapters from filesystem with [`load-user-modules`](https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/load-user-modules.js)
    1. use moduleloader hook to loadModels (https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/load-user-modules.js#L23)
        1. load models from fs (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L279-L284)
        2. load supplement files from fs (.attributes.json) (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L287-L292)
        3. bind supplements to sails (???) (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L292)
        4. merge models and supplements (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L294)
    2. merge loaded models into sails.models (https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/load-user-modules.js#L25)
    3. use moduleloader hook to loadAdapters (https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/load-user-modules.js#L37)
        1. load adapters from fs (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L260-L264)
        3. bind adapters to sails (https://github.com/balderdashy/sails/blob/3f465e3855a944e8adcf4996ddcc02d56454441b/lib/hooks/moduleloader/index.js#L265)
    4. merge loaded adapters into sails.adapters (https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/load-user-modules.js#L39)
2. load any adapter for connections with "forceLoadAdapter" (???) (https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/index.js#L90-L98)
3. normalize models definitions and merge with defaults (https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/index.js#L100-L102)
4. check migration params (https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/index.js#L109-L180)
5. initialize orm (https://github.com/balderdashy/sails/blob/0d2c2751f120d56135abdb90f465fb9782277011/lib/hooks/orm/index.js#L198-L204)

### Services